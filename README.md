# KeyCam

Live camera effects that run on your own device: green screen, AI background, beauty, face shape, makeup, stickers, 3D items and avatars. No picture leaves the device.

This page holds the downloads. The source code is not public.

| Download | For |
|---|---|
| **[KeyCamSetup.exe](https://github.com/MajTechs/keycam-sdk/releases/latest/download/KeyCamSetup.exe)** (91 MB) | The finished Windows app. It shows up as a webcam named **KeyCam** in OBS, Zoom, Teams, Discord and your browser |
| **[KeyCam-SDK-Windows.zip](https://github.com/MajTechs/keycam-sdk/releases/latest/download/KeyCam-SDK-Windows.zip)** (71 MB) | Developers: `keycam.dll` with C headers, models, 3D items and a [guide](GUIDE.md), to build the effects into your own Windows program |
| **[KeyCam-Android-test.apk](https://github.com/MajTechs/keycam-sdk/releases/latest/download/KeyCam-Android-test.apk)** (91 MB) | A test app that shows the engine on Android 8 or newer. So far tested on the emulator only, not on a real phone |

**Free to try, not to sell.** For a product you need our permission: see [LICENSE.md](LICENSE.md).

## The Windows app

1. Download and open `KeyCamSetup.exe` (Windows 10 or 11, 64-bit, with Microsoft Edge).
2. Windows may show "Windows protected your PC", because this preview is not signed yet. Check that you downloaded it from this page, then choose **More info**, **Run anyway**.
3. Open KeyCam and pick your webcam.
4. In OBS, Zoom or another app, choose **KeyCam** as the camera. Keep KeyCam open; you can minimize it.

A graphics card is recommended for AI background removal at 60 pictures per second. On slower PCs KeyCam lowers the quality or the rate by itself. To remove it: Windows Settings, Apps, KeyCam, Uninstall. What it stores: [PRIVACY.txt](PRIVACY.txt).

## The Windows SDK

A plain C API for Visual Studio 2022 or MinGW, 64-bit. Pictures go in, pictures come out, or it draws into your window.

- Green screen and AI background, or the person with alpha, over your own video
- Beauty, face shape, makeup, color tables (`.cube`), stickers, 3D hats, glasses, masks, beards, avatars, own `.glb` and `.vrm`
- Looks from the KeyCam app (`.kclook`): [LOOKFILE.md](LOOKFILE.md)
- NV12 camera pictures, turned cameras, recovery after a graphics card reset
- Face data: number, box, head turn, 52 expressions

Not in it: a camera and window layer, and hands. This is an early version, and function names may still change. Start with the [guide](GUIDE.md).

## Known limits

- Preview, tested on very little hardware so far
- Apps that use only Media Foundation (Windows Camera, some Store apps) do not see the KeyCam camera
- 4K background videos are heavy, above all while KeyCam is minimized. Use 1080p
- No Mac or iPhone version

## Problems

[Open an issue](https://github.com/MajTechs/keycam-sdk/issues/new) with what you did, what you saw, your device and its graphics chip. In the Windows app, **Settings > Help > Save a problem report** makes a small file with the error log and settings, without pictures. Issues are public, so look through the file before you attach it.

## Parts by others

KeyCam uses MODNet, Longpipe, MediaPipe, ONNX Runtime, LiteRT, ANGLE, softcam, libwebp and others. Their licenses: [NOTICES.txt](NOTICES.txt) for the Windows app; the SDK package and the Android app carry their own.
