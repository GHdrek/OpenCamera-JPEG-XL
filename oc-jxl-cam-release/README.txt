OC-JXL cam
==========

Signed release APKs for Google Play. Branch: OC-JXL-cam.
These APKs are not a build of the Open Camera source in this repository.
See opencamera_source.txt.

Current: v1.06
--------------

  OC-JXL-cam-v1.06.apk
  Tag: v1.06

  Label:        JXL Camera
  Package:      com.aistudio.jxlcamera.krmvxq
  versionName:  1.06
  versionCode:  7
  minSdk:       24
  targetSdk:    37
  Size:         46,006,115 bytes (44 MB, ~29% smaller via R8 + resource shrinking)
  Cert SHA-256: 80:FE:B4:B9:47:15:D0:E8:ED:C9:BC:85:B2:BF:42:FE:40:4B:C1:4F:6B:60:37:A1:AA:B6:2D:80:44:67:E5:5D

Same upload certificate as v1–v1.05. Changes in v1.06:
- Zero-Shutter-Lag & 10-bit HDR Improvements: Optional Zero-Shutter-Lag capture
  mode, expanded 10-bit HLG10/HDR10 probing across Camera2/EncoderProfiles, and
  a 3-step HDR surface bind fallback ladder.
- Pipeline, EXIF & Gallery Upgrades: GPS-only EXIF stripping (preserving camera
  metadata while preventing JXL jbrd GPS leaks), API 29+ WebP/PNG EXIF embedding,
  stage-by-stage Bitmap recycling, dynamic decode limits, thread-safe MediaStore
  and VideoRecorder engines, bounded capture queue backpressure fixes, lazy EXIF
  loading with read deduplication, and 1x–4x pinch/zoom preview in Gallery.
- Camera UX & Gestures: Pinch-to-zoom default mode alongside brightness/contrast,
  zoom preservation across same-lens rebinds, quick zoom presets alongside the
  multi-lens switcher, delayed tap-to-AF with double-tap flip, AE/AWB-only tap
  metering in Manual/Infinity focus, deferred video start until mic permission
  resolves, video HUD parity (AF, ISO, Color Effect, AE-L, AWB-L), and category
  routing from HUD pills.
- R8 Optimization & APK Shrink: Enabled R8 minification, resource shrinking, and
  JNI keep rules for JXL/AVIF/HEIF encoders — shrinking the signed release APK
  from 61.7 MB to 44 MB (~29% reduction).
- Stability, Lint & Thumbnail Fixes: Fixed API 33 crash guards for Android 7–12
  (EncoderProfiles.VideoProfile.getHdrFormat and InputStream.readNBytes), added
  explicit location permission check + SecurityException guard, fixed
  StringFormatInvalid and thread-unsafe SimpleDateFormat / ConstantLocale issues,
  downscaled AVIF previews to avoid OOM, enabled universal 256px shutter
  thumbnails (including cold-start), and guarded camera/mode switches during
  recording transitions.

Previous: v1.05
---------------

  OC-JXL-cam-v1.05.apk
  Tag: v1.05

  Label:        JXL Camera
  Package:      com.aistudio.jxlcamera.krmvxq
  versionName:  1.05
  versionCode:  6
  minSdk:       24
  targetSdk:    37
  Cert SHA-256: 80:FE:B4:B9:47:15:D0:E8:ED:C9:BC:85:B2:BF:42:FE:40:4B:C1:4F:6B:60:37:A1:AA:B6:2D:80:44:67:E5:5D

Same upload certificate as v1–v1.04. Changes in v1.05:
- Presets First & Custom Saved Presets: Presets is now the first tab in
  Settings; save, overwrite, delete, and apply custom shooting presets with
  live active-preset badge detection.
- Torch, Live GPS Geotagging & Photo Stamp: Dedicated Torch flash mode, live
  GPS coordinates embedded into EXIF/JXL when Location Tagging is enabled
  (respecting Strip GPS), and configurable Photo Stamp watermark (Date/Time,
  EXIF, GPS, custom text).
- JXL Compatibility & Coding Controls: Share JXL as JPEG and lossless JPEG
  reconstruction (jbrd) where available, plus JXL coding mode (Auto / VarDCT /
  Modular) and decode speed tiers.
- Video Recording Upgrades: Pause/Resume recording, take photo snapshots while
  recording (with synthesized EXIF/GPS), 24 fps Cinema mode, 10-bit HLG10/HDR10
  HDR profiles (when advertised by Camera2 + HEVC), selectable audio source /
  stereo / unprocessed mic & audio bitrate (64–320 kbps), Timelapse mode
  (2x/5x/10x/30x), and Max Duration clip limits with optional Auto-Restart
  segment rollover (_part2, ...).
- Performance & GUI Responsiveness: Deferred horizon level (~16 Hz) and live
  histogram (2 Hz) reads into draw/leaf Compose scopes to eliminate
  full-viewfinder recompositions, hoisted scrim brushes, removed redundant
  histogram bitmap downscale and paused polling during burst/encoding/video
  recording, and throttled intermediate pipeline diagnostics while keeping
  initial load and queue-clear updates immediate.

Previous: v1.04

--------------

  OC-JXL-cam-v1.04.apk
  Tag: v1.04

  Label:        JXL Camera
  Package:      com.aistudio.jxlcamera.krmvxq
  versionName:  1.04
  versionCode:  5
  minSdk:       24
  targetSdk:    37
  Cert SHA-256: 80:FE:B4:B9:47:15:D0:E8:ED:C9:BC:85:B2:BF:42:FE:40:4B:C1:4F:6B:60:37:A1:AA:B6:2D:80:44:67:E5:5D

Same upload certificate as v1–v1.03, so Play can accept this as an update
of package com.aistudio.jxlcamera.krmvxq. Changes in v1.04:
- Hardware volume keys (Shutter / Zoom / System Volume) when Camera is active.
- Toggleable live luminance histogram (32-bin, off-main-thread) and horizon
  tilt level overlay (green when within ±1.5°).
- Video resolution (720p HD / 1080p FHD / 4K UHD) and frame rate (30 / 60 fps)
  probed from Camera2 capabilities, with automatic bitrate scaling.
- Physical back-lens switcher when multiple back lenses are exposed.
- Long-press shutter for quick 5-shot burst and double-tap viewfinder to flip
  camera (toggleable).
- Visual A/B split-slider comparator in Gallery with synchronized pinch-to-zoom.
- Batch convert up to 25 existing photos to JXL / active format with progress
  and space-saved summary.
- Custom save folder (DCIM / Movies) and optional filename prefix.
- Independent Shutter Sound and Haptic Feedback toggles.
- Keep Screen On and Outdoor Brightness Boost (100% viewfinder brightness) with
  a MAX BRIGHT status pill.
- New Settings → Presets tab with 5 one-tap profiles (Daylight JXL, Low Light,
  Lossless Archive, Compact Share, Cinema Video) plus JSON preset export/import.

Previous: v1.03
---------------

  OC-JXL-cam-v1.03.apk
  Tag: v1.03
  Label:        JXL Camera
  versionName:  1.03
  versionCode:  4
  Same package and certificate. Changes in v1.03:
  - Video bitrate selector (Auto, 4–50 Mbps) + live video HUD pill.
  - Import preview bottom sheet with dimensions, size, and EXIF summary.
  - Horizontal EV swipe gesture with centered EV bar HUD.
  - Electronic Stabilization (EIS) toggle + EIS OFF HUD pill.
  - Category tabs and rounded card grouping in Adjusters and Settings, one-tap
    Adjusters Reset, quick zoom presets, click-to-reset 1.0x pill, clickable
    status pills, haptic feedback, and Gallery tab naming.

Previous: v1.02
---------------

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
