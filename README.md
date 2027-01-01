# vphone-cli ios

An experiment in running a virtual iPhone on iOS. **It does not boot anything yet.**

## Status

| Part | State |
|---|---|
| iOS app (memory slider, JIT flag check, VM import) | UI only. Import records the name only. Run does nothing. |
| Emulator core (QEMU fork, TCG JIT) | Builds on macOS. iOS build in progress, not linked into the app. |
| Graphics | None. |

## Build

1. Open **Actions**, pick **vphone-cli-ios**, then **Run workflow**.
2. Download the `vphone-cli-ios` artifact and unzip it.
3. Sign and install the IPA with your own sideloading tool.

The Swift source is inside `.github/workflows/vphone-cli-ios.yml`.

## Credits

- [vphone-cli](https://github.com/Lakr233/vphone-cli) by Lakr233
- [vphone-linux](https://github.com/YahiaAngelo/vphone-linux) and [qemu-vphone](https://github.com/YahiaAngelo/qemu-vphone) by YahiaAngelo

This is an unofficial project and is not affiliated with these authors or with Apple.

No Apple firmware is included. Do not upload IPSW files or VM images to this repository.
