# Ghostex Intel macOS

Unofficial Intel (`x86_64`) macOS build of [maddada/Ghostex](https://github.com/maddada/Ghostex).

This tree pins Ghostex **15.0.2** at commit `94db6d57a3fde6382f57c6184cef07a190454e6b`. The GitHub Actions workflow in `.github/workflows/intel.yml` builds that commit on a `macos-26-intel` runner.

Pinned tools for 15.0.2:

- Node 24.24.0
- Bun 1.5.0
- XcodeGen 2.49.1
- Zig 0.17.1
- Rust 1.101.0
- kache 2.0.0

The release zip is `Ghostex-15.0.2-intel.zip`.

## After unzipping

The app is ad-hoc signed. It is not Developer ID signed and not notarized. Clear quarantine before opening it:

```bash
xattr -cr Ghostex.app
```

Then open `Ghostex.app`. If macOS still blocks it, use the self-sign steps below.

## Self-sign Ghostex.app

Use this when you want to replace the downloaded signature with a fresh ad-hoc signature on your own Mac. Sign nested code first, then the outer app. Do not rely on `codesign --deep`: it does not reliably sign every nested helper in the right order.

This 15.0.2 Intel bundle is ad-hoc signed without the hardened runtime, and its CEF helpers do not carry entitlements. The copy-paste script matches that. Developer ID builds of Ghostex use a separate hardened-runtime recipe with these CEF entitlements: `com.apple.security.cs.allow-jit`, `com.apple.security.cs.allow-unsigned-executable-memory`, `com.apple.security.device.audio-input`, and `com.apple.security.device.camera`. Those entitlements are for a Developer ID signature, not for this ad-hoc download.

### Inside out

1. Clear extended attributes: `xattr -cr Ghostex.app`.
2. Sign loose dylibs under `Contents`, including the grammar and diagram libraries and the libraries inside `Chromium Embedded Framework.framework`.
3. Sign the CEF framework binary, then `Chromium Embedded Framework.framework`.
4. Sign the helper apps in `Contents/Frameworks`: `Ghostex Helper.app`, `Ghostex Helper (GPU).app`, `Ghostex Helper (Plugin).app`, and `Ghostex Helper (Renderer).app`.
5. Sign the other nested bundles: `Contents/Resources/GhostexEditor.app`, `Contents/Resources/GhostexMicrophone.driver`, and the gxserver bundles `GhostexScreen.app`, `GhostexServer.app`, `GhostexSessions.app`, and `GhostexTray.app`.
6. Sign the remaining loose binaries: code-server `node`, `ghostex-mcp`, `ghostex-video-convert`, the `ghostex` and `gx` CLI tools, and the lid-sleep helper.
7. Sign `Ghostex.app` last. That seals `Contents/MacOS/Ghostex`.

### Copy-paste script

Save this as `adhoc-sign-ghostex.sh`, then run `bash adhoc-sign-ghostex.sh /path/to/Ghostex.app`.

```bash
#!/bin/bash
# Re-sign a downloaded Ghostex.app ad hoc, inside out. Do not use codesign --deep.
set -euo pipefail
APP="${1:-Ghostex.app}"
if [[ ! -d "$APP" ]]; then
  echo "Usage: $0 /path/to/Ghostex.app" >&2
  exit 2
fi

xattr -cr "$APP"

sign() {
  codesign --force --sign - "$1"
}

# Loose libraries first.
while IFS= read -r -d '' lib; do
  sign "$lib"
done < <(find "$APP/Contents" -type f -name '*.dylib' -print0)

# Chromium Embedded Framework: libraries, framework binary, then the framework bundle.
CEF="$APP/Contents/Frameworks/Chromium Embedded Framework.framework"
if [[ -d "$CEF" ]]; then
  sign "$CEF/Chromium Embedded Framework"
  sign "$CEF"
fi

# Nested helper apps, then the other nested bundles.
for bundle in \
  "$APP/Contents/Frameworks/Ghostex Helper.app" \
  "$APP/Contents/Frameworks/Ghostex Helper (GPU).app" \
  "$APP/Contents/Frameworks/Ghostex Helper (Plugin).app" \
  "$APP/Contents/Frameworks/Ghostex Helper (Renderer).app" \
  "$APP/Contents/Resources/GhostexEditor.app" \
  "$APP/Contents/Resources/GhostexMicrophone.driver" \
  "$APP/Contents/Resources/Web/gxserver/GhostexScreen.app" \
  "$APP/Contents/Resources/Web/gxserver/GhostexServer.app" \
  "$APP/Contents/Resources/Web/gxserver/GhostexSessions.app" \
  "$APP/Contents/Resources/Web/gxserver/GhostexTray.app"
do
  if [[ -e "$bundle" ]]; then
    sign "$bundle"
  fi
done

# Remaining loose Mach-O files that are not inside a bundle already signed above.
for bin in \
  "$APP/Contents/Resources/Web/code-server/lib/node" \
  "$APP/Contents/Resources/Web/gxserver/bin/ghostex-mcp" \
  "$APP/Contents/Resources/Web/gxserver/bin/ghostex-video-convert" \
  "$APP/Contents/Resources/CLI/ghostex" \
  "$APP/Contents/Resources/CLI/gx" \
  "$APP/Contents/Library/LaunchServices/com.madda.ghostex.gpui.LidSleepHelper"
do
  if [[ -f "$bin" ]]; then
    sign "$bin"
  fi
done

# Outer app last. This seals Contents/MacOS/Ghostex.
sign "$APP"

codesign --verify --deep --strict --verbose=2 "$APP"
codesign -dv "$APP"
```

Verify with:

```bash
codesign --verify --deep --strict --verbose=2 Ghostex.app
codesign -dv Ghostex.app
```

`codesign -dv` should report `Signature=adhoc`.

Ad-hoc signing only helps on the Mac that runs these commands. It does not remove Gatekeeper warnings for other people. Distributing Ghostex to other Macs needs a Developer ID certificate and notarization.
