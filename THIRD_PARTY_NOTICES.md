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

MenoRadio Android otherwise uses Android platform APIs directly and does not
link third-party Gradle runtime libraries.

MenoRadio is an independent, unofficial client. It is not affiliated with or
endorsed by NetEase Cloud Music, LyricEase, or the open-source projects listed
above. NetEase Cloud Music names, service data, and artwork belong to their
respective owners.
