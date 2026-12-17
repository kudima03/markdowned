# markdowned

Render a Markdown file to a PDF that looks the way github.com renders it.

[![.NET build & test](https://github.com/kudima03/markdowned/actions/workflows/build-and-test.yml/badge.svg?branch=main)](https://github.com/kudima03/markdowned/actions/workflows/build-and-test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

`markdowned` is a Native AOT command-line tool for Windows, macOS and Linux. It turns Markdown
into HTML shaped like GitHub's, using GitHub's CSS, fonts and client-side renderers, then prints
that HTML to PDF with headless Chromium. The main goal is output as close to github.com as
possible.

## Installation

```shell
dotnet tool install -g Markdowned.Cli
```

### Native binary

Each [release](https://github.com/kudima03/markdowned/releases) carries a self-contained Native AOT
binary, so no .NET is needed. Each zip holds one file: `markdowned` (`markdowned.exe` on Windows).

| Platform | Asset |
|---|---|
| Linux x64 | `markdowned-<version>-linux-x64.zip` |
| Linux arm64 | `markdowned-<version>-linux-arm64.zip` |
| macOS arm64 (Apple silicon) | `markdowned-<version>-osx-arm64.zip` |
| Windows x64 | `markdowned-<version>-win-x64.zip` |

The asset names contain the version, so there is no fixed "latest" download URL. Look up the
latest release first, then download, unzip and run it (Linux x64 shown; use another asset name
from the table for another platform):

```shell
VERSION=$(wget -qO- https://api.github.com/repos/kudima03/markdowned/releases/latest \
  | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')
wget "https://github.com/kudima03/markdowned/releases/download/$VERSION/markdowned-$VERSION-linux-x64.zip"
unzip "markdowned-$VERSION-linux-x64.zip"
./markdowned --version
sudo mv markdowned /usr/local/bin/   # optional: put it on the PATH
```

To install a specific version, set `VERSION` to its tag, for example
`VERSION=0.1.0-preview.0.2.0`. On macOS use the `osx-arm64` asset (`curl -L -O` in place of
`wget` if `wget` is not installed). On Windows, in PowerShell:

```powershell
$Version = (Invoke-RestMethod https://api.github.com/repos/kudima03/markdowned/releases/latest).tag_name
Invoke-WebRequest "https://github.com/kudima03/markdowned/releases/download/$Version/markdowned-$Version-win-x64.zip" -OutFile markdowned.zip
Expand-Archive markdowned.zip -DestinationPath .
.\markdowned.exe --version
```

The binary needs the same browser as the tool (see the next paragraph).

The first run without `--browser` downloads a pinned `chrome-headless-shell` (about 120 MB) into
the per-user cache; `markdowned install-browser` does it ahead of time. On a minimal Linux
machine Chromium needs shared libraries, e.g. on Debian/Ubuntu:
`sudo apt install libnss3 libgbm1 libasound2t64 libatk-bridge2.0-0 libcups2 libxkbcommon0`.

## Usage

```shell
markdowned README.md                           # → README.pdf next to the input
markdowned README.md -o out.pdf --paper Letter --landscape
markdowned README.md --browser "/usr/bin/google-chrome"
cat notes.md | markdowned - -o - > notes.pdf
markdowned install-browser
```

| Option | Description |
|---|---|
| `-o`, `--output <file.pdf \| ->` | Output file; `-` is stdout. Default: next to the input |
| `--browser <path>` | Use this Chromium-based browser instead of the pinned download |
| `--paper A4\|Letter\|Legal` | Paper size (default A4) |
| `--landscape` | Landscape orientation |
| `--margin <mm>` | Page margin in millimetres (default 15) |
| `--offline` | Never download anything: no browser download, no remote images |
| `--timeout <seconds>` | Give up rendering after this long (default 60, counted once the browser runs) |
| `--quiet` | No progress on stderr |
| `--help`, `--version` | |

## Images

Local images are resolved relative to the Markdown file (or the working directory for stdin) and
only image files below that directory are served. Remote images are fetched unless `--offline`
is set. Images that cannot be loaded render as broken images, like on GitHub, and a warning goes
to stderr. Nothing else is ever fetched: every other request from the page is blocked.

## Design

`markdowned` follows the [Pure](https://github.com/kudima03/Pure) ecosystem conventions; see
[CLAUDE.md](CLAUDE.md) for the code style.

## License

[MIT](LICENSE)
