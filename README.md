<p align="center"><img src=".github/header.svg" alt="blood-filedrop: Files dropped on a window from the Windows Explorer" width="100%"></p>

# blood-filedrop

[![CI](https://github.com/msalexms/blood-filedrop/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-filedrop/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-filedrop?color=d3202f)](https://github.com/msalexms/blood-filedrop/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Files dropped on a window from the Windows Explorer, for [Blood](https://github.com/anomalyco/blood) programs.**

For a window made by a toolkit that doesn't tell about them, such as Blood's own `ui`: all it needs is the window's `HWND`.

## Features

- Takes any window by its `HWND` and leaves the toolkit's window procedure in place.
- The paths of files and folders, with the place of the window where they were dropped.
- No global state; a window that is destroyed frees the drop that was waiting.
- Compiles elsewhere, where it does nothing.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-filedrop/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-filedrop/tree/v0.1.0). Those two only work as a package of your workspace: Blood refuses them as a `.Git` dependency. Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep {
        name: "filedrop",
        source: .Git { url: "https://github.com/msalexms/blood-filedrop", tag: "v0.1.3" },
        allow_ffi: true,
        allow_callbacks: ["blood_filedrop_proc"],
    },
]
```

Then `blood pkg lock`. Provide `filedrop.DropSys` in `main`.

## Quick start

```blood
namespace viewer

/// Call it on each turn of the window's loop.
fn look(window: u64) needs { filedrop.DropSys, std.sys.Stdio } {
    if filedrop.take(window) is .Some(drop) {
        for path in drop.paths {
            let line = "$path at ${drop.x}, ${drop.y}\n"
            try { std.sys.Stdio.write_out(std.bytes.of_str(line))? } catch { _ => {} }
        }
    }
}

pub fn start(window: u64) -> bool needs { filedrop.DropSys } {
    filedrop.accept(window)
}
```

## Guide

`accept`, `take` and `refuse` must run on the thread that made the window. A drop is a message to the window, so a loop that waits for messages wakes up with it.

If you don't have the `HWND`, `GetActiveWindow` gives the one in front among those of your thread.

### How it works

`accept` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place, and calls `DragAcceptFiles`. When `WM_DROPFILES` comes, the procedure keeps its handle as a property of the window; `take` reads the paths from it and frees it. Nothing is global, and a window that is destroyed frees what was waiting.

## API

| API | What it does |
| --- | --- |
| `accept(window)` | Lets files be dropped on `window`. False when Windows refuses. Calling it again changes nothing |
| `take(window)` | The `Drop` that is waiting, once |
| `refuse(window)` | Goes back to how it was |
| `Drop` | `paths`, and `x`, `y` in pixels from the top left corner of the inside of the window |

## Platforms

Windows only. Elsewhere `accept` returns false and `take` finds nothing.

## Limits

- Only files and folders, not text or pictures dragged from another program.
- A second drop before `take` replaces the first.
- Windows doesn't let a program without administrator rights drop on one that has them.
- Paths that are not valid UTF-16 are left out.

## Development

```sh
blood test
```

On Windows the tests make hidden windows and drop files on them. CI runs on Linux, where only the test that needs no window does anything.

## Related

- [blood-clicks](https://github.com/msalexms/blood-clicks): right, middle and side clicks on the same kind of window.
- [blood-frameless](https://github.com/msalexms/blood-frameless): windows without the title bar of the system.
- [blood-sftp](https://github.com/msalexms/blood-sftp): to send what was dropped to a server.

## Licence

MIT, see [LICENSE](LICENSE).
