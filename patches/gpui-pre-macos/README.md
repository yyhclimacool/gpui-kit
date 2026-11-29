# GPUI macOS platform patch

This copy comes from the crates.io `gpui-pre-macos` 0.3.14 package, which packages Zed revision `f126950f9d3b62666f97437ae5d4ccac2272c4db`. The published archive SHA-256 is `23eeb64494000782e17b0ae0ec2c402ba7d76e5918a6af4759e60094fc8d6dcf`. [Apache-2.0 license](LICENSE-APACHE)

Aero prefers the existing shared `CVDisplayLink` for windowed rendering. A window falls back to `CAMetalDisplayLink` if Core Video fails to start and a Metal display link is available. The change is in `src/window.rs`. Rerun the release window benchmark when updating GPUI or revisiting this preference. [P1 benchmark](https://github.com/yyhclimacool/Aero/blob/main/docs/qa/performance.md)
