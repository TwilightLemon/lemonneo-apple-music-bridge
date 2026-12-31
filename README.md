# LemonNeo Apple Music bridge

Headless native companion for `LemonNeo.Plugin.AppleMusic`. It performs Apple
Account password sign-in (SRP plus two-factor verification), provisions the
device state needed by the native Store session, resolves Apple's
`enhancedHls` ALAC renditions, obtains FairPlay keys and decodes ALAC to PCM.
The decoded PCM is exposed only through a loopback HTTP WAV server with
byte-range seeking.

The helper does not start the `apple-music-rust` desktop UI. It reuses that
project's authentication, FairPlay and streaming crates, pinned to commit
`5528b8746350bed31843595d70d91765cb5eb1b0` (0.2.5).

## Repository layout

```text
Cargo.toml                       pinned upstream crates and helper dependencies
Cargo.lock                       locked source commit and crates.io versions
src/main.rs                      stdio JSON-RPC entry point
src/bridge.rs                    login, sessions, streams and WAV metadata
src/http.rs                      loopback HTTP WAV server with ranges and seeking
src/protocol.rs                  JSON request and response shapes
.github/workflows/release.yml    native builds and GitHub releases
LICENSE-*.txt                    AGPL/MIT and upstream licence texts
```

The heavy Apple protocol and decoder implementation lives in the pinned
`apple-music-rust` crates. It is fetched by Cargo as a Git dependency; it is
not copied into this repository and is not a Git submodule.

## Build

Rust 1.90 or newer is required by the upstream crates.

```powershell
cargo build --locked --release
cargo test --locked
```

The executable is named `lemonneo-apple-music-bridge` (or `.exe` on Windows).

Release builds use `panic = "abort"`, size-optimized code generation, fat LTO
and symbol stripping. For the Windows x64 0.1.1 build this reduces the helper
from about 9.55 MB (0.1.0) to about 5.42 MB. `panic = "abort"` is appropriate
because the helper is a disposable child process: a panic terminates it and the
plugin can start a fresh instance. `opt-level = "z"` can save another few
hundred kilobytes, at a larger decode-speed tradeoff.

Platform requirements:

- **Windows:** MSVC Build Tools for the target architecture.
- **macOS:** Xcode Command Line Tools.
- **Linux:** `pkg-config` and the ALSA development headers
  (`libasound2-dev` on Debian/Ubuntu). The helper does not open an audio output
  device, but `am-audio` transitively links the upstream output crate.

For a specific target:

```powershell
rustup target add x86_64-pc-windows-msvc
cargo build --locked --release --target x86_64-pc-windows-msvc
```

## Multi-platform releases

The workflow runs only when a `v*` tag is pushed. It then builds every target
on its native GitHub-hosted runner and publishes a GitHub Release. Ordinary
pushes to `main` do not start a workflow run; manual workflow dispatch is also
disabled.

| RID | GitHub runner | Rust target | Release asset |
| --- | --- | --- | --- |
| `win-x64` | `windows-latest` | `x86_64-pc-windows-msvc` | `lemonneo-apple-music-bridge-win-x64.exe` |
| `win-arm64` | `windows-11-arm` | `aarch64-pc-windows-msvc` | `lemonneo-apple-music-bridge-win-arm64.exe` |
| `osx-x64` | `macos-15-intel` | `x86_64-apple-darwin` | `lemonneo-apple-music-bridge-osx-x64` |
| `osx-arm64` | `macos-latest` | `aarch64-apple-darwin` | `lemonneo-apple-music-bridge-osx-arm64` |
| `linux-x64` | `ubuntu-24.04` | `x86_64-unknown-linux-gnu` | `lemonneo-apple-music-bridge-linux-x64` |
| `linux-arm64` | `ubuntu-24.04-arm` | `aarch64-unknown-linux-gnu` | `lemonneo-apple-music-bridge-linux-arm64` |

Each release also contains the licence files and a `SHA256SUMS` file. Hosted
runner labels change over time; remove or adjust a matrix entry if an account
or visibility setting cannot use it.

To cut a release:

```powershell
git tag v0.1.0
git push origin main v0.1.0
```

The LemonNeo plugin consumes the asset matching the application RID, verifies
its SHA-256 against LemonNeo's pinned version manifest and installs it as
`lemonneo-apple-music-bridge.exe` (or without the extension on Unix) in its
plugin output directory.

## Design

The helper communicates with the C# plugin through newline-delimited JSON on
standard input and output. It writes one `{"event":"ready","protocol":1}` line
at startup. Requests have `id`, `method` and `params`; responses have the same
`id` and either `ok` with `result` or an `error` object.

Methods: `beginLogin`, `verifyLogin`, `cancelLogin`, `sessionStatus`,
`signOut`, `openStream`, `closeStream` and `shutdown`.

`openStream` resolves and opens the Apple source before returning a loopback
URL with a random 128-bit capability token. Only that URL is handed to BASS.
The server supports `GET`, `HEAD`, single byte ranges and seeking by reopening
the decoded Apple source. It binds only to `127.0.0.1`, keeps at most a small
bounded amount of decoded data in flight and has no decoded-audio cache.

The plugin passes `--data-dir <plugin cache>/native`. The helper stores its
session, account metadata, ADI/SAP device state and FairPlay certificate there.
These files contain credentials and must be protected as user-private data.
Signing out removes the session file; the provisioned device state is kept for
the next sign-in.

## Licence

This helper is AGPL-3.0-only. See [LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md)
and the included licence texts.
