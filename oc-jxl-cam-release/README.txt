OC-JXL cam
==========

Signed release APKs for Google Play. Branch: OC-JXL-cam.
These APKs are not a build of the Open Camera source in this repository.
See opencamera_source.txt.

Current: v1.01
--------------

  OC-JXL-cam-v1.01.apk
  Tag: v1.01

  Label:        JXL Camera
  Package:      com.aistudio.jxlcamera.krmvxq
  versionName:  1.01
  versionCode:  2
  minSdk:       24
  targetSdk:    37
  Cert SHA-256: 80:FE:B4:B9:47:15:D0:E8:ED:C9:BC:85:B2:BF:42:FE:40:4B:C1:4F:6B:60:37:A1:AA:B6:2D:80:44:67:E5:5D

Same upload certificate as v1, so Play can accept this as an update of
package com.aistudio.jxlcamera.krmvxq. The launcher name in this build is
"JXL Camera" (the v1 launcher name was "OC-JXL cam").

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
