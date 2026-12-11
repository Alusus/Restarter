# Restarter

[[عربي]](README.ar.md)

Restarts an Alusus program from scratch when its files change. Each restart loads the program in a new process, so no
state is kept between restarts, and the previous version keeps running until the new one has loaded.

The front process and the app can exchange messages over a channel, e.g. for a program that serves requests that
arrive at the front process, like the Alusus language server. Restarter moves the messages without looking inside
them.

## Requirements

* Alusus 1.0.0 or later.
* Linux, the only supported platform for now. Restarter relies on `fork`, `/proc`, inotify and `PR_SET_PDEATHSIG`, and
  `start` exits with an error on other systems.
* The program has to run with `alusus --opt jitCompileThread=0`, since the JIT's compile thread doesn't survive
  `fork`. If it isn't, `start` restarts the program with that option, which runs the statements before `start`
  again.

## Adding to the Project

```
import "Apm";
Apm.importPackage("Alusus/Restarter@0.1");
```

## Example

A script that runs `app.alusus` and restarts it when a source file in the folder changes:

```
import "Apm";
Apm.importPackage("Alusus/Restarter@0.1");

func start {
    def options: Restarter.Options;
    options.projectDir = ".";
    Restarter.start(options);
}

start();
import "app.alusus";
```

`Restarter.start` doesn't return in the process that calls it, which becomes the front process. For each load, it
forks a new process in which `start` returns, so the program continues from there: it imports the app, or does
anything else that should run on every restart.

The app calls `Restarter.ready()` once it's loaded, just before it starts serving:

```
import "Apm";
Apm.importPackage("Alusus/Restarter@0.1");

// Definitions, imports, and anything that doesn't need exclusive access.
...

Restarter.ready();

// Open ports, start threads, take locks, then serve.
...
```

When the app runs on its own (`alusus app.alusus`), `ready()` does nothing.

The full example is in [Examples/restart_app](Examples/restart_app), and in Arabic in
[Examples/إعادة_تشغيل_تطبيق](Examples/إعادة_تشغيل_تطبيق). To run it, link the packages into the example's folder,
then start it from there:

```
cd Examples/restart_app
mkdir -p .apm/Alusus
ln -s "$(readlink -f ../../.apm/Alusus/Posix@0.1)" .apm/Alusus/Posix@0.1   # or wherever Posix is
ln -s "$(pwd)/../.." .apm/Alusus/Restarter@0.1
alusus start.alusus
```

## How It Works

### Processes

* The **front process** runs the script that calls `start`, which doesn't return in it. It keeps running across
  restarts, watches for changes, and holds no state of the program.
* For each load, the front process forks a **worker**, in which `start` returns, so the program continues loading
  from where it called `start`. At `ready()`, the worker becomes the **app**.

```
front process ──channel── app
              └─channel── new worker (loading, during a restart)
```

Every load starts from the front process's state, so it starts from scratch. Nothing is removed from the compiler's
state between loads, since the old processes are simply stopped.

A program that ends without calling `ready()`, even with exit code 0, is a failed load. A script that should run on
each restart calls `ready()` at its start, and is the app from there on.

### The Launcher

The launcher is the program up to the call to `start`: the file that calls it, and the files imported before it.
They're loaded once, in the front process, and every worker inherits them. Code that should be reloaded on each
restart has to come after `start`, usually in files imported after it.

* **Call `start` as a statement**, or from a function called as a statement, not from the initializer of a root
  variable (`var x: Int = start();`), since the worker continues running the statements after it.
* **Changes to the launcher:** a worker continues from the front process's copy of the launcher, so it wouldn't see a
  change to one of its files. When a launcher file in the project changes, the front process stops every process and
  runs the program again from the start, unless `reexecOnLauncherChange` is false, in which case the change is only
  logged.
* **Reading the rest of the launcher:** the compiler reads a source file as it runs its statements, so the launcher's
  files are still open when `start` is called. A forked process shares open files' positions with its parent, so
  each worker reopens them at the positions they had when `start` was called, and reads the rest on its own.
* **If the statement that calls `start` fails to build,** the compiler skips it and runs the next statements in the
  same process, e.g. imports the app without Restarter.

### Each Restart

1. A change starts a new worker, which loads the program. The old app keeps running.
2. The worker reaches `ready()`.
3. The front process stops the old app gracefully: it sends `SIGTERM`, and `SIGKILL` if the app is still running
   after `stopTimeout`. Then it lets the new app continue, `ready()` returns, and `onAppStarted` is called.

The app is offline only between the old app's exit and the new app opening its port, which is why everything that
can be loaded before `ready()` should be.

### Where to Call `ready()`

* After every definition and import, and just before the app starts serving.
* Anything that needs exclusive access goes after `ready()`: ports, database locks, migrations, timers and
  background jobs. The old app is still running before it.
* Don't start threads before `ready()`, because `fork` only keeps the calling thread.
* Open the server's port with `SO_REUSEADDR`, so it can be opened again right after the old app closes it.
* Every restart starts the app from scratch, so its state is lost.

### When to Restart

* **Watching files:** with `watch` on (the default), changes to files under the project's folder and the folders in
  `watchExtraDirs` restart the program, except in hidden folders, library folders, and `watchIgnoredDirs`. Only
  files with the extensions in `watchExtensions` count (`.alusus` and `.أسس` by default), or every file if it's
  empty. Changes within `debounce` milliseconds of each other make one restart.
* **`SIGHUP`** to the front process.
* **`Restarter.requestRestart()`**, from the front process, or from a worker or the app (which send `SIGHUP` to the
  front process).

A restart requested while a load is in progress kills that load and starts a new one.

### Failures

* **The load crashes, or exits before `ready()`:** the new worker is discarded, and `onLoadFailed` is called with
  `CRASHED`.
* **The load takes longer than `loadTimeout` seconds:** the same, with `TIMEOUT`.
* **The app exits with an error after `ready()`:** `onAppExited` is called with `EXITED`, then `onLoadFailed` with
  `APP_CRASHED`, and the next change starts a new load.

When a load fails, the running app is stopped, so a change that breaks the program shows as an app that's down, rather
than one that still runs the previous version. With `keepAppOnFailure`, it keeps running instead, e.g. for the
language server, which should keep answering from the last load that worked.

### Stopping

`SIGTERM` or `SIGINT` to the front process, or `Restarter.stop()`, stops everything gracefully: the app gets
`SIGTERM`, and is killed if it's still running after `stopTimeout`. Then the `onStopped` option is called, and the
front process exits.

The worker and the app are killed if the front process dies (`PR_SET_PDEATHSIG`).

### Preloading Libraries

After a load, the front process imports the library files that the load used, i.e. the imported source files that
aren't project files. Later workers are forked with them already loaded, so only the project's own files are
processed on each restart. Project files are the files under `projectDir`, except those under `libraryExtraDirs` and the
project's `.apm` folder.

* Changes to library files aren't picked up until the front process restarts.
* Preloaded libraries run their root statements in the front process, and every worker inherits the result. A
  library that starts threads or opens resources when it's imported breaks in forked processes. Set `preload` to
  false for such projects.

## Messages

The front process and the app can exchange data messages over the app's channel. The front process sends with
`send`, and gets the app's messages in `onData`. The app gets its channel with `getChannel()` once `ready()` returns:

```
// In the front process.
options.onAppStarted = closure (app: ref[Restarter.ManagedProcess]) {
    Restarter.send(app, String("hello"));
};
options.onData = closure (app: ref[Restarter.ManagedProcess], message: ref[String]) {
    // Messages from the app.
};

// In the app, after `ready()`.
def channel: ref[Restarter.Channel](Restarter.getChannel());
def message: String;
// Answer messages until the front process is gone.
while channel.receive(message) channel.send(String("echo ") + message);
```

Messages are text without null bytes. `send` only sends to a running app: one that returned from `ready()` and isn't
being stopped. The front process can also register its own file descriptors (e.g. a socket for clients) into its
event loop with `addFd`, and schedule calls with `setTimeout`.

### Channels

The app's channel is a pair of pipes. Every message has a header block, then its body:

```
Content-Length: <body length>
Kind: control | data
Command: <command>          (control messages only)
```

Data messages are passed to the client as they are. Control messages are Restarter's own:

| Command | Direction | Meaning |
|---|---|---|
| `appReady` | worker to front | The load reached `ready()`. The body lists the library files the load imported, one per line, for preloading. |
| `continue` | front to worker | The old app has stopped, and `ready()` can return. |

## Reference

### Options

| Field | Default | Description |
|---|---|---|
| `projectDir: String` | | The project's folder. |
| `libraryExtraDirs: Array[String]` | | Folders under the project that hold library code, such as vendored libraries, absolute or relative to `projectDir`. Their files are treated like files outside the project. Doesn't change where imports are looked for. |
| `preload: Bool` | true | Whether library files are preloaded into the front process. |
| `loadOnStart: Bool` | true | Whether `start` loads the program right away. Otherwise, the first load waits for `requestRestart`. |
| `loadTimeout: Int` | 120 | Seconds a load may take, until `ready()`. |
| `stopTimeout: Int` | 5000 | Milliseconds an app has to exit after it's asked to stop. |
| `keepAppOnFailure: Bool` | false | Whether the running app keeps running when a load fails. Otherwise, it's stopped. |
| `watch: Bool` | true | Whether files are watched for changes. |
| `watchIgnoredDirs: Array[String]` | | Folders not to watch, absolute or relative to `projectDir`. |
| `watchExtraDirs: Array[String]` | | Folders to watch besides the project's, which may be outside it. |
| `watchExtensions: Array[String]` | `.alusus`, `.أسس` | The extensions of the files whose changes count. Empty for every file. |
| `debounce: Int` | 200 | Milliseconds to wait for more changes, or restart requests, before restarting. |
| `reexecOnLauncherChange: Bool` | true | Whether a change to a launcher file runs the program again from the start. See [The Launcher](#the-launcher). |
| `logName: String` | `restarter` | The prefix of log lines. |
| `onStopped: closure ()` | | The front process stopped every app, and is about to exit. |
| `onLoadStarted: closure ()` | | A load started. |
| `onLoadFailed: closure (reason: Int)` | | A load failed, or the app crashed. `reason` is a `LoadFailure` value. |
| `onAppStarted: closure (app: ref[ManagedProcess])` | | A new app was given control, once the old one stopped. |
| `onAppExited: closure (app: ref[ManagedProcess], reason: Int)` | | An app exited. `reason` is an `ExitReason` value. |
| `onData: closure (app: ref[ManagedProcess], message: ref[String])` | | The app sent a data message. |

The callbacks are called in the front process.

### Functions

In the worker:

| Function | Description |
|---|---|
| `ready()` | Called by the app when it's loaded. Waits until the old app has stopped, and returns. Does nothing outside a worker. |
| `getChannel(): ref[Channel]` | The app's channel to the front process, for data messages after `ready()` returns. |

In the front process:

| Function | Description |
|---|---|
| `start(options: ref[Options])` | Turns the process into the front process, which exits when it's stopped. Returns only in the worker of each load. |
| `stop()` | Makes `start` stop every process and return. |
| `stopApp(app: ref[ManagedProcess])` | Asks an app to stop with `SIGTERM`, and kills it if it doesn't within `stopTimeout`. |
| `send(app: ref[ManagedProcess], message: ref[String]): Bool` | Sends a data message to a running app. |
| `getCurrentApp(): SrdRef[ManagedProcess]` | The running app, or a null reference. It's still set while the app is being stopped. |
| `isLoading(): Bool` | Whether a load is in progress or scheduled. |
| `isStopping(): Bool` | Whether the front process is stopping. |
| `addFd(fd: Int, handler: closure (fd: Int))` | Calls the handler when the descriptor is readable or closed. The descriptor is closed in workers. |
| `removeFd(fd: Int)` | Stops watching a descriptor added with `addFd`. |
| `closeInWorkers(fd: Int)` | Makes workers close a descriptor of the front process. |
| `setTimeout(delay: Int, handler: closure ())` | Calls the handler from the event loop after `delay` milliseconds. |
| `setProjectDir(dir: ref[String])` | Sets the project's folder, before or after `start`. |
| `ensureForkableJit()` | Restarts the program with `--opt jitCompileThread=0` if it wasn't started with it, or exits if that fails. Called by `start`. |

Anywhere:

| Function | Description |
|---|---|
| `requestRestart()` | Schedules a restart after `debounce` milliseconds. |
| `isProjectFile(path: ref[String]): Bool` | Whether a file is part of the project rather than a library. |
| `getLibraryFiles(): Array[String]` | The imported source files that aren't project files. |
| `getTime(): Int[64]` | Milliseconds on a monotonic clock. |
| `log(message: CharsPtr)` | Prints a log line with `logName` and the process id. |

### ManagedProcess

The front process's record of a worker, which becomes an app: `pid`, `channel`, and `stopping` (whether it was asked
to stop).

### Channel

Used by the app:

| Handler | Description |
|---|---|
| `send(message: ref[String]): Bool` | Sends a data message. |
| `receive(message: ref[String]): Bool` | Waits for the next data message. Returns false once the front process is gone. |

### Constants

* `LoadFailure`: `CRASHED`, `TIMEOUT`, `APP_CRASHED`.
* `ExitReason`: `EXITED`, `STOPPED`.

## Running the Tests

[Tests/restarter_test.alusus](Tests/restarter_test.alusus) restarts an app, which answers the test's messages over its
channel. It goes through restarting, crashes before and after `ready()`, a load that takes too long, a program that
ends without calling `ready()`, a restart in the middle of a load, an app that ignores `SIGTERM`, a failure that
stops the running app (without `keepAppOnFailure`), and stopping. The workers import the app after `start` returns,
as a statement of the test's file. The app takes a "port" after `ready()`, to check that the old and new apps never
run their servers at the same time, and that the app is only offline for a short time.

Run it from the library's root folder, with the library itself linked into `.apm`:

```
mkdir -p .apm/Alusus
ln -s "$(pwd)" .apm/Alusus/Restarter@0.1
alusus Tests/restarter_test.alusus 2>&1 | grep -v '^\[test ' | diff Tests/restarter_test.alusus.output -
alusus Tests/launcher_test.alusus 2>&1 | grep -v '^\[test ' | diff Tests/launcher_test.alusus.output -
```

The `grep` removes the log lines, which hold process ids.

[Tests/launcher_test.alusus](Tests/launcher_test.alusus) checks that each worker reads the rest of the launcher on its
own: the statements after `start` are farther away than the compiler's read buffer, and each of three loads has to
reach them.

## License

Copyright (C) 2026 Sarmad Khalid Abdullah

This project is licensed under the GNU Lesser General Public License v3.0 (LGPL-3.0). See the `COPYING` and
`COPYING.LESSER` files for details.
