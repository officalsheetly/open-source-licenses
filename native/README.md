# Native iOS libraries

Libraries that the app's packages pull in from CocoaPods (or ship prebuilt) and compile into the iOS app. The npm packages that pull them
in (React Native, Expo modules, RevenueCat, React Native Skia and others) are listed with their own licences in
[app-libraries](../app-libraries/README.md); their native code is covered there.

| Library | Pod | Licence | Used for |
| --- | --- | --- | --- |
| [Boost C++ Libraries](https://www.boost.org) | `boost` | [BSL-1.0](boost/LICENSE.txt) | React Native core |
| [double-conversion (Google)](https://github.com/google/double-conversion) | `DoubleConversion` | [BSD-3-Clause](DoubleConversion/LICENSE.txt) | React Native core |
| [fast_float](https://github.com/fastfloat/fast_float) | `fast_float` 8.0.0 | [MIT OR Apache-2.0 OR BSL-1.0](fast_float/LICENSE.txt) | React Native core |
| [{fmt}](https://github.com/fmtlib/fmt) | `fmt` 12.1.0 | [MIT](fmt/LICENSE.txt) | React Native core |
| [glog (Google Logging Library)](https://github.com/google/glog) | `glog` | [BSD-3-Clause](glog/LICENSE.txt) | React Native core |
| [Hermes JavaScript engine (Meta)](https://github.com/facebook/hermes) | `hermes-engine` | [MIT](hermes-engine/LICENSE.txt) | Runs the app's JavaScript |
| [libavif (Alliance for Open Media)](https://github.com/AOMediaCodec/libavif) | `libavif` | [BSD-2-Clause](libavif/LICENSE.txt) | AVIF images |
| [dav1d (VideoLAN)](https://code.videolan.org/videolan/dav1d) | `libdav1d` | [BSD-2-Clause](libdav1d/LICENSE.txt) | AVIF images |
| [libwebp (WebM Project)](https://chromium.googlesource.com/webm/libwebp) | `libwebp` | [BSD-3-Clause](libwebp/LICENSE.txt) | WebP images |
| [MMKV (Tencent)](https://github.com/Tencent/MMKV) | `MMKVCore` 2.4.0 | [BSD-3-Clause](MMKVCore/LICENSE.txt) | Fast local key-value storage |
| [RevenueCat purchases-hybrid-common](https://github.com/RevenueCat/purchases-hybrid-common) | `PurchasesHybridCommon` 18.33.1 | [MIT](PurchasesHybridCommon/LICENSE.txt) | In-app purchases (Sheetly Forte) |
| [RevenueCat purchases-hybrid-common (UI)](https://github.com/RevenueCat/purchases-hybrid-common) | `PurchasesHybridCommonUI` 18.33.1 | [MIT](PurchasesHybridCommonUI/LICENSE.txt) | In-app purchases (Sheetly Forte) |
| [Folly (Meta)](https://github.com/facebook/folly) | `RCT-Folly` | [Apache-2.0](RCT-Folly/LICENSE.txt) | React Native core |
| [RevenueCat purchases-ios](https://github.com/RevenueCat/purchases-ios) | `RevenueCat` | [MIT](RevenueCat/LICENSE.txt) | In-app purchases (Sheetly Forte) |
| [RevenueCat purchases-ios (RevenueCatUI)](https://github.com/RevenueCat/purchases-ios) | `RevenueCatUI` | [MIT](RevenueCatUI/LICENSE.txt) | In-app purchases (Sheetly Forte) |
| [SDWebImage](https://github.com/SDWebImage/SDWebImage) | `SDWebImage` ~> 5.21.0 | [MIT](SDWebImage/LICENSE.txt) | Image loading (expo-image) |
| [SDWebImageAVIFCoder](https://github.com/SDWebImage/SDWebImageAVIFCoder) | `SDWebImageAVIFCoder` ~> 0.11.0 | [MIT](SDWebImageAVIFCoder/LICENSE.txt) | Image loading (expo-image) |
| [SDWebImageSVGCoder](https://github.com/SDWebImage/SDWebImageSVGCoder) | `SDWebImageSVGCoder` ~> 1.7.0 | [MIT](SDWebImageSVGCoder/LICENSE.txt) | Image loading (expo-image) |
| [SDWebImageWebPCoder](https://github.com/SDWebImage/SDWebImageWebPCoder) | `SDWebImageWebPCoder` ~> 0.14.6 | [MIT](SDWebImageWebPCoder/LICENSE.txt) | Image loading (expo-image) |
| [Skia (Google), prebuilt by react-native-skia-apple-ios](https://skia.org) | `Skia` | [BSD-3-Clause](Skia/LICENSE.txt) | 2D drawing (React Native Skia) |
| [Verovio (RISM Digital Center)](https://github.com/rism-digital/verovio) | `Verovio` | [LGPL-3.0-only](Verovio/LICENSE.txt) | Music notation engraving (dynamic Verovio.xcframework) |
| [ZXingObjC](https://github.com/zxingify/zxingify-objc) | `ZXingObjC` | [Apache-2.0](ZXingObjC/LICENSE.txt) | Barcode reading built into expo-camera (Sheetly does not scan barcodes) |

Sheetly's own native code (the home-screen widget, the share extension and the engine host) is Sheetly's and is not open source.
