# Third-party components

## apple-music-rust

- Upstream: <https://github.com/cheditx/apple-music-rust>
- Pinned commit: `5528b8746350bed31843595d70d91765cb5eb1b0`
- Upstream version: 0.2.5
- Upstream licence: MIT OR Apache-2.0 for original code

This helper links the `am-auth`, `am-applemusic`, `am-audio` and `am-core`
crates from that repository. The upstream `am-auth` crate contains device
protocol code derived from hiro under AGPL-3.0-only, so this helper and its
binaries are distributed under AGPL-3.0-only.

The exact upstream source is the repository above at the pinned commit. The
helper's `Cargo.toml` and `Cargo.lock` repeat the commit and lock every
transitive dependency. Licence texts are included in this repository and in
each GitHub release.
