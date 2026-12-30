OC-JXL cam
==========

Signed release APKs for Google Play. Branch: OC-JXL-cam.
These APKs are not a build of the Open Camera source in this repository.
See opencamera_source.txt.

Current: v1.02
--------------

  OC-JXL-cam-v1.02.apk
  Tag: v1.02

  Label:        JXL Camera
  Package:      com.aistudio.jxlcamera.krmvxq
  versionName:  1.02
  versionCode:  3
  minSdk:       24
  targetSdk:    37
  Cert SHA-256: 80:FE:B4:B9:47:15:D0:E8:ED:C9:BC:85:B2:BF:42:FE:40:4B:C1:4F:6B:60:37:A1:AA:B6:2D:80:44:67:E5:5D

Same upload certificate as v1 and v1.01, so Play can accept this as an update
of package com.aistudio.jxlcamera.krmvxq. Changes in v1.02:
- Removed quick-format selector bar from the camera viewfinder (format choice
  lives in Settings).
- Verified native YUV_420_888 capture with Camera2 EXIF synthesis.
- Added color formats (sRGB, Display P3, DCI-P3, BT.2020, Grayscale; RGB/RGBA/F16
  and YUV 4:4:4 / 4:2:2 / 4:2:0) and Open Camera color effects.
- Fixed autofocus (continuous AF on bind, tap-to-focus future state, manual focus).
- Restored Open Camera settings & separate Camera Adjusters sheet:
  - Camera Adjusters (HUD Tune button): Photo Mode (Standard/DRO/HDR/NR/Expo
    Bracketing), Self-Timer & Burst, ISO/Shutter/EV, AE/AWB Lock, Scene Mode,
    Color Effect, White Balance, and Focus Mode.
  - Settings (HUD Gear button): Image/Video Format, Quality, JXL Effort, Color
    Spaces & Pixel/Chroma Formats, RAW/DNG, Photo Resolution, Front Mirror,
    Record Audio, YUV Capture, Direct Transcode, EXIF, Strip GPS, and Grid.

Previous: v1.01
---------------

  OC-JXL-cam-v1.01.apk
  Tag: v1.01
  Label:        JXL Camera
  versionName:  1.01
  versionCode:  2
  Same package and certificate.

Permissions: CAMERA, RECORD_AUDIO, and READ/WRITE_EXTERNAL_STORAGE only up
to Android 9 (maxSdkVersion 28).

Previous: v1
----------

  OC-JXL-cam-v1.apk
  Tag: v1
  Label: OC-JXL cam
  versionName 1.0 / versionCode 1
  Same package and certificate.

Licences that have to stay with the binaries are in LICENSES/ and are also
stored inside each APK at assets/licenses/ (NOTICE.txt, Apache-2.0.txt,
BSD-3-Clause.txt, BSD-2-Clause.txt, MIT.txt). LICENSES/NOTICE.txt matches
the v1.01 APK. The v1 APK still contains its own 1.0 notice.

The upload keystore and its password are not in this repository. Play App
Signing needs that same upload key for later updates. A privacy-policy URL is
still required in Play Console; none is added here.
