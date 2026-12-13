# Flutter OHOS 1.0.4 Release/AOT startup crash repro

This is the default Flutter Counter app generated with `flutter create --platforms=ohos`. It has no business code and no third-party runtime dependencies.

## Environment

- Flutter: `3.41.9+ohos-1.0.4`
- Flutter commit: `4496580ac8668b23e2dfbd0b732c889f818e6e05`
- Upstream engine hash: `9161402dc0e134b3fb5adee5046b6e84b1a5e1c1`
- `engine.ohos`: `c9424ec92c5939cb1875a2ccabb02d5c7566d92f`
- `engine.ohos.har`: `8ef880ddd09736747c699ba52f194e3258b8d808`
- Device: `nova 12 Ultra` (`ADA-AL00U`)
- HarmonyOS: `7.0.0.111(SP16C00E111R1P2)`, API 26
- Host: macOS arm64, DevEco Studio SDK `26.0.0.105`, Node.js 22

## Steps to reproduce

1. Create the project with the affected SDK:

   ```sh
   flutter create --platforms=ohos --org=com.example --project-name=jiwu_minimal --no-pub jiwu_minimal
   cd jiwu_minimal
   ```

2. Open `ohos/` with DevEco Studio and enable automatic debug signing:

   `File -> Project Structure -> Signing Configs -> Automatically generate signature`

3. Build and install the Release HAP:

   ```sh
   flutter pub get
   flutter build hap --release
   hdc install ohos/entry/build/default/outputs/default/entry-default-signed.hap
   hdc shell aa start -a EntryAbility -b com.example.jiwu_minimal
   ```

## Expected

The Flutter Counter page is displayed.

## Actual

The process starts and then crashes with `SIGSEGV` in `libapp.so` within about one second. The crash also happens after `flutter clean`, and `flutter build app --release` produces the same `libapp.so` as `flutter build hap --release`.

See `crash_stack.txt` for the native stack.

## A/B result

- `3.41.10-ohos-1.0.0`: Release starts normally. `gen_snapshot` and `libflutter.so` use `no-compressed-pointers`.
- `3.41.10-ohos-1.0.1` and `3.41.9+ohos-1.0.4`: Release crashes on startup. Both use `compressed-pointers`.

The configuration change was introduced by MR `!1342` (`ohos开启指针压缩`). Issue `#3311` describes a separate cache-invalidation crash, but a clean build with `1.0.4` still crashes in this repro.
