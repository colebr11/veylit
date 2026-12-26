# Building this fork locally

I used an Apple silicon Mac running macOS 27.0.1 with Xcode 27.3 and Swift 6.4.4. The app targets macOS 14 and later. The commands below build a universal app with an ad hoc signature for local use. They use the full Xcode toolchain and the pinned MediaRemote source.

Run these blocks in the same zsh session from the repository root. Each build gets its own directory so you can keep a working copy around.

## Prepare the source and output directory

```zsh
git submodule update --init -- third_party/mediaremote-adapter
export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"
mkdir -p build
out="$(mktemp -d "$PWD/build/local.XXXXXX")"
app="$out/Veylit.app"
resources="$app/Contents/Resources"
adapter="$PWD/third_party/mediaremote-adapter"
mkdir -p "$resources" "$app/Contents/MacOS"
```

## Build the media helper

With CMake 3.15 or later, use the adapter's own build configuration.

```zsh
cmake -S "$adapter" -B "$out/adapter" -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_DEPLOYMENT_TARGET=14.0
cmake --build "$out/adapter" --config Release
```

I used Clang directly on my Mac. If you have Xcode without CMake, use this block in place of the two CMake commands. It follows the adapter's [CMake target definitions](../third_party/mediaremote-adapter/CMakeLists.txt).

```zsh
(
  cd "$adapter"
  fw="$out/adapter/MediaRemoteAdapter.framework"
  ver="$fw/Versions/A"
  mkdir -p "$ver/Headers" "$ver/Resources"
  cp include/MediaRemoteAdapter.h "$ver/Headers/"
  ln -s A "$fw/Versions/Current"
  for part in Headers Resources MediaRemoteAdapter; do
    ln -s "Versions/Current/$part" "$fw/$part"
  done
  cat > "$ver/Resources/Info.plist" <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<plist version="1.0"><dict>
<key>CFBundleIdentifier</key><string>com.vandenbe.MediaRemoteAdapter</string>
<key>CFBundleName</key><string>MediaRemoteAdapter</string>
<key>CFBundleExecutable</key><string>MediaRemoteAdapter</string>
<key>CFBundlePackageType</key><string>FMWK</string>
<key>CFBundleVersion</key><string>0.1.0</string>
<key>CFBundleShortVersionString</key><string>0.1</string>
</dict></plist>
PLIST
  flags=(-arch arm64 -arch x86_64 -isysroot "$SDKROOT" -mmacosx-version-min=14.0 -fobjc-arc -O3 -DNDEBUG -framework Foundation)
  clang "${flags[@]}" -dynamiclib -fvisibility=default -Iinclude -Isrc \
    src/adapter/*.m src/private/MediaRemote.m src/utility/*.m \
    -framework AppKit -framework UniformTypeIdentifiers \
    -install_name "@rpath/MediaRemoteAdapter.framework/Versions/A/MediaRemoteAdapter" \
    -o "$ver/MediaRemoteAdapter"
  clang "${flags[@]}" -Isrc/test src/test/main.m src/test/NowPlayingTest.m \
    -framework MediaPlayer -o "$out/adapter/MediaRemoteAdapterTestClient"
)
```

## Assemble the app

```zsh
cp assets/Info.plist "$app/Contents/"
cp "$adapter/bin/mediaremote-adapter.pl" "$resources/"
cp -R "$out/adapter/MediaRemoteAdapter.framework" "$resources/"
cp "$out/adapter/MediaRemoteAdapterTestClient" "$resources/"
cp LICENSE "$resources/"
cp "$adapter/LICENSE" "$resources/MediaRemoteAdapter-LICENSE"
cp third_party/skylight-reference/LICENSE "$resources/SkyLightWindow-LICENSE"

iconset="$out/AppIcon.iconset"
mkdir "$iconset"
for size in 16 32 128 256 512; do
  for scale in 1 2; do
    suffix=""
    if [[ $scale == 2 ]]; then suffix="@2x"; fi
    pixels=$((size * scale))
    sips -z "$pixels" "$pixels" assets/AppIcon.png \
      --out "$iconset/icon_${size}x${size}${suffix}.png" >/dev/null
  done
done
iconutil -c icns "$iconset" -o "$resources/AppIcon.icns"

swift_flags=(-sdk "$SDKROOT" -module-cache-path "$out/ModuleCache" -swift-version 5 -module-name Veylit)
for arch in arm64 x86_64; do
  swiftc "${swift_flags[@]}" -O -target "$arch-apple-macosx14.0" \
    -o "$out/Veylit-$arch" src/*.swift
  strip -STx "$out/Veylit-$arch"
done
lipo -create "$out/Veylit-arm64" "$out/Veylit-x86_64" -output "$app/Contents/MacOS/Veylit"
```

## Generate Shortcuts metadata and verify the bundle

Xcode 27.3 requires a source list, Swift constant values and the Xcode build number. The older invocation in `scripts/build.sh` uses a different interface. That release script also clears the project's `build/` directory and can submit a disk image for notarization when configured.

```zsh
print -r -- '["AppIntent","AppShortcutsProvider","AppIntentPackage","AppEntity","AppEnum","EntityQuery","DynamicOptionsProvider"]' > "$out/protocols.json"
printf '%s\n' "$PWD"/src/*.swift > "$out/sources.list"
printf '%s\n' "$out/Veylit.swiftconstvalues" > "$out/const.list"
swiftc "${swift_flags[@]}" -typecheck -whole-module-optimization -target arm64-apple-macosx14.0 \
  -const-gather-protocols-list "$out/protocols.json" \
  -emit-const-values-path "$out/Veylit.swiftconstvalues" src/*.swift
xcrun --sdk macosx appintentsmetadataprocessor --module-name Veylit \
  --platform-family macOS --deployment-target 14.0 --target-triple arm64-apple-macosx14.0 \
  --sdk-root "$SDKROOT" --toolchain-dir "$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain" \
  --xcode-version "$(xcodebuild -version | awk '/Build version/ {print $3}')" \
  --source-file-list "$out/sources.list" --swift-const-vals-list "$out/const.list" \
  --output "$resources"

for target in "$resources/MediaRemoteAdapter.framework" "$resources/MediaRemoteAdapterTestClient" "$app"; do
  codesign --force --sign - --timestamp=none "$target"
done
plutil -lint "$app/Contents/Info.plist"
lipo -archs "$app/Contents/MacOS/Veylit"
codesign --verify --deep --strict --verbose=2 "$app"
print -r -- "$app"
```

The app uses the upstream bundle identifier `app.veylit.mac` and URL scheme `veylit://`. Quit any other copy before opening this one. Copies can share preferences and application data. Rebuilding with an ad hoc signature can cause macOS to ask for permissions again.

## Run a focused test

From the same session, choose one suite at a time. This example runs the clipboard and notes checks in a separate executable. The test uses a named pasteboard and a temporary notes folder.

```zsh
sources=(src/*.swift)
cp tests/NotesTests.swift "$out/main.swift"
swiftc "${swift_flags[@]}" -target "$(uname -m)-apple-macosx14.0" \
  ${sources:#src/main.swift} "$out/main.swift" -o "$out/NotesTests"
"$out/NotesTests"
```

For the timer and playback tests, substitute `ActivitiesTests` for `NotesTests`. The full suite in [scripts/test.sh](../scripts/test.sh) includes local network simulations, Bonjour discovery, large temporary transfers and a screen capture test. The separate [audio integration test](../scripts/test-audio.sh) changes the output volume and mute state during the test.
