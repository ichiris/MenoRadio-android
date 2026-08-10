# Third-party notices

MenoRadio Android uses or incorporates material from the following open-source
projects.

## NeteaseCloudMusicApiEnhanced/api-enhanced

Project: [NeteaseCloudMusicApiEnhanced/api-enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced)  
License: MIT
Copyright: Copyright (c) 2013-2022 Binaryify

The dependency-free Android network layer implements the subset of NetEase
Cloud Music protocol endpoints and encryption semantics needed by MenoRadio.
Its implementation was developed with reference to the API bridge used by the
desktop MenoRadio project and the MIT-licensed `api-enhanced` project.
The full license text is distributed in the APK as
`assets/api-enhanced.LICENSE.txt`.

## qrcode

Project: [soldair/node-qrcode](https://github.com/soldair/node-qrcode)  
Version: 1.5.4  
Copyright: Copyright (c) 2012 Ryan Day  
License: MIT

The browser implementation is bundled into the application to render NetEase
Cloud Music login QR codes locally. No third-party QR image service is used.

## dijkstrajs

Project: [tcort/dijkstrajs](https://github.com/tcort/dijkstrajs)  
Version: 1.0.3  
Copyright: Copyright (c) 2008 Wyatt Baldwin  
License: MIT

`dijkstrajs` is a transitive runtime dependency of `qrcode` and is included in
the generated QR-code browser bundle.

The full license texts for `qrcode` and `dijkstrajs` are distributed in the APK
as `assets/qrcode.LICENSE.txt`.

## AndroidX Media3 / ExoPlayer

Project: [androidx/media](https://github.com/androidx/media)

Version: 1.10.1

Copyright: The Android Open Source Project

License: Apache License 2.0

MenoRadio uses the Media3 ExoPlayer, common, container, datasource, database,
decoder, and extractor modules for local-file audio decoding, rendering, and a
renderer-backed playback clock. Audio is still downloaded completely into the
application cache before Media3 opens it.

Media3 brings the following Apache License 2.0 runtime dependencies into the
APK: Guava 33.3.1-android (including `failureaccess` 1.0.2 and the empty
`listenablefuture` compatibility artifact), Kotlin standard library 2.0.20,
JetBrains annotations 13.0, AndroidX Annotation/JVM 1.6.0, AndroidX Annotation
Experimental 1.3.1, and AndroidX ExifInterface 1.3.6. Their copyrights remain
with their respective authors and contributors.

The Apache License 2.0 text covering Media3 and these Apache-licensed runtime
components is distributed in the APK as `assets/apache-2.0.LICENSE.txt`.

MenoRadio is an independent, unofficial client. It is not affiliated with or
endorsed by NetEase Cloud Music, LyricEase, or the open-source projects listed
above. NetEase Cloud Music names, service data, and artwork belong to their
respective owners.
