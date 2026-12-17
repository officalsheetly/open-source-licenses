# App libraries

Every npm package in the Sheetly app's production dependency tree: **695 packages** (62 the app depends on directly, the rest pulled in by them).
The list is a superset of what ends up on your phone: it also holds the build tools (Babel, Metro, the Expo CLI and
their helpers) that run when the app is built and never ship. Packages marked **iOS** carry native code that is compiled into the app.

Each row links to the full licence text, copied from the package as installed (its own licence, notice and
vendored-code licence files). `packages.json` has the same list as data.

Generated from the app's `package-lock.json` by `scripts/oss-licenses/generate.mjs` in the app's repository.

## By licence

| Licence | Packages |
| --- | ---: |
| MIT | 593 |
| ISC | 33 |
| BSD-2-Clause | 13 |
| BSD-3-Clause | 13 |
| BlueOak-1.0.0 | 10 |
| Apache-2.0 | 9 |
| MIT AND OFL-1.1 | 6 |
| (MIT OR CC0-1.0) | 3 |
| 0BSD | 2 |
| Unlicense | 2 |
| (BSD-2-Clause OR MIT OR Apache-2.0) | 1 |
| (BSD-3-Clause OR GPL-2.0) | 1 |
| (MIT AND Zlib) | 1 |
| (MIT OR Apache-2.0) | 1 |
| (MIT OR GPL-3.0-or-later) | 1 |
| (MIT OR WTFPL) | 1 |
| CC-BY-4.0 | 1 |
| CC0-1.0 | 1 |
| MPL-2.0 | 1 |
| Public Domain | 1 |
| Python-2.0 | 1 |

Where a package offers a choice (for example `MIT OR GPL-3.0-or-later` for JSZip), Sheetly uses it under the permissive one.

## Packages

| Package | Version | Licence | Copyright | Notes |
| --- | --- | --- | --- | --- |
| [@babel/code-frame](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__code-frame@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/compat-data](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__compat-data@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/core](https://github.com/babel/babel) | 7.29.0 | [MIT](licenses/babel__core@7.29.0.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/generator](https://github.com/babel/babel) | 7.29.8 | [MIT](licenses/babel__generator@7.29.8.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-annotate-as-pure](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-annotate-as-pure@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-compilation-targets](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-compilation-targets@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-create-class-features-plugin](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-create-class-features-plugin@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-create-regexp-features-plugin](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-create-regexp-features-plugin@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-define-polyfill-provider](https://github.com/babel/babel-polyfills) | 0.6.8 | [MIT](licenses/babel__helper-define-polyfill-provider@0.6.8.txt) | Copyright (c) 2014-present Nicolò Ribaudo and other contributors |  |
| [@babel/helper-globals](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-globals@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-member-expression-to-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-member-expression-to-functions@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-module-imports](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-module-imports@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-module-transforms](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-module-transforms@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-optimise-call-expression](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-optimise-call-expression@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-plugin-utils](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-plugin-utils@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-remap-async-to-generator](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-remap-async-to-generator@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-replace-supers](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-replace-supers@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-skip-transparent-expression-wrappers](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-skip-transparent-expression-wrappers@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-string-parser](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-string-parser@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-validator-identifier](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-validator-identifier@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-validator-option](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-validator-option@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helper-wrap-function](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__helper-wrap-function@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/helpers](https://github.com/babel/babel) | 7.29.2 | [MIT](licenses/babel__helpers@7.29.2.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors; Copyright (c) 2014-present, Facebook, Inc. (ONLY ./src/helpers/regenerator* files) |  |
| [@babel/parser](https://github.com/babel/babel) | 7.29.8 | [MIT](licenses/babel__parser@7.29.8.txt) | Copyright (C) 2012-2014 by various contributors (see AUTHORS) |  |
| [@babel/plugin-proposal-decorators](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-proposal-decorators@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-proposal-export-default-from](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-proposal-export-default-from@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-decorators](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-syntax-decorators@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-dynamic-import](https://github.com/babel/babel/tree/master/packages/babel-plugin-syntax-dynamic-import) | 7.8.3 | [MIT](licenses/babel__plugin-syntax-dynamic-import@7.8.3.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-export-default-from](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-syntax-export-default-from@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-flow](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-syntax-flow@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-jsx](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-syntax-jsx@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-nullish-coalescing-operator](https://github.com/babel/babel/tree/master/packages/babel-plugin-syntax-nullish-coalescing-operator) | 7.8.3 | [MIT](licenses/babel__plugin-syntax-nullish-coalescing-operator@7.8.3.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-optional-chaining](https://github.com/babel/babel/tree/master/packages/babel-plugin-syntax-optional-chaining) | 7.8.3 | [MIT](licenses/babel__plugin-syntax-optional-chaining@7.8.3.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-syntax-typescript](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-syntax-typescript@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-arrow-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-arrow-functions@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-async-generator-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-async-generator-functions@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-async-to-generator](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-async-to-generator@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-block-scoping](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-block-scoping@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-class-properties](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-class-properties@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-class-static-block](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-class-static-block@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-classes](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-classes@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-destructuring](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-destructuring@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-export-namespace-from](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-export-namespace-from@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-flow-strip-types](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-flow-strip-types@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-for-of](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-for-of@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-logical-assignment-operators](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-logical-assignment-operators@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-modules-commonjs](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-modules-commonjs@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-named-capturing-groups-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-named-capturing-groups-regex@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-nullish-coalescing-operator](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-nullish-coalescing-operator@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-object-rest-spread](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-object-rest-spread@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-optional-catch-binding](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-optional-catch-binding@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-optional-chaining](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-optional-chaining@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-parameters](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-parameters@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-private-methods](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-private-methods@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-private-property-in-object](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-private-property-in-object@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-display-name](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-display-name@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-jsx](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-jsx@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-jsx-development](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-jsx-development@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-jsx-self](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-jsx-self@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-jsx-source](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-jsx-source@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-react-pure-annotations](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-react-pure-annotations@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-regenerator](https://github.com/babel/babel) | 7.29.8 | [MIT](licenses/babel__plugin-transform-regenerator@7.29.8.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors; Copyright (c) 2014-present Facebook, Inc |  |
| [@babel/plugin-transform-runtime](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-runtime@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-shorthand-properties](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-shorthand-properties@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-template-literals](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-template-literals@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-typescript](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-typescript@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/plugin-transform-unicode-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__plugin-transform-unicode-regex@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/preset-typescript](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__preset-typescript@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/runtime](https://github.com/babel/babel) | 7.29.2 | [MIT](licenses/babel__runtime@7.29.2.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/template](https://github.com/babel/babel) | 7.29.7 | [MIT](licenses/babel__template@7.29.7.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/traverse](https://github.com/babel/babel) | 7.29.8 | [MIT](licenses/babel__traverse@7.29.8.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@babel/types](https://github.com/babel/babel) | 7.29.8 | [MIT](licenses/babel__types@7.29.8.txt) | Copyright (c) 2014-present Sebastian McKenzie and other contributors |  |
| [@expo-google-fonts/be-vietnam-pro](https://github.com/expo/google-fonts) | 0.4.1 | [MIT AND OFL-1.1](licenses/expo-google-fonts__be-vietnam-pro@0.4.1.txt) | Copyright (c) 2020 Expo; Copyright 2021 The Be Vietnam Pro Project Authors (https://github.com/bettergui/BeVietnamPro),; copyright statement(s) | direct |
| [@expo-google-fonts/caveat](https://github.com/expo/google-fonts) | 0.4.2 | [MIT AND OFL-1.1](licenses/expo-google-fonts__caveat@0.4.2.txt) | Copyright (c) 2020 Expo; Copyright 2014 The Caveat Project Authors (https://github.com/googlefonts/caveat); copyright statement(s) | direct |
| [@expo-google-fonts/dm-sans](https://github.com/expo/google-fonts) | 0.4.2 | [MIT AND OFL-1.1](licenses/expo-google-fonts__dm-sans@0.4.2.txt) | Copyright (c) 2020 Expo; Copyright 2014 The DM Sans Project Authors (https://github.com/googlefonts/dm-fonts); copyright statement(s) | direct |
| [@expo-google-fonts/fredoka](https://github.com/expo/google-fonts) | 0.4.1 | [MIT AND OFL-1.1](licenses/expo-google-fonts__fredoka@0.4.1.txt) | Copyright (c) 2020 Expo; Copyright 2016 The Fredoka Project Authors (https://github.com/hafontia/Fredoka-One); copyright statement(s) | direct |
| [@expo-google-fonts/nunito](https://github.com/expo/google-fonts) | 0.4.2 | [MIT AND OFL-1.1](licenses/expo-google-fonts__nunito@0.4.2.txt) | Copyright (c) 2020 Expo; Copyright 2014 The Nunito Project Authors (https://github.com/googlefonts/nunito); copyright statement(s) | direct |
| [@expo-google-fonts/playfair-display](https://github.com/expo/google-fonts) | 0.4.2 | [MIT AND OFL-1.1](licenses/expo-google-fonts__playfair-display@0.4.2.txt) | Copyright (c) 2020 Expo; Copyright 2017 The Playfair Display Project Authors (https://github.com/clauseggers/Playfair-Display), with Reserved Font Name "Playfair Display"; copyright statement(s) | direct |
| [@expo/cli](https://github.com/expo/expo) | 58.1.15 | [MIT](licenses/expo__cli@58.1.15.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo); Copyright (c) 2018 Drifty Co |  |
| [@expo/code-signing-certificates](https://github.com/expo/code-signing-certificates) | 0.0.7 | [MIT](licenses/expo__code-signing-certificates@0.0.7.txt) | Copyright (c) 2020-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/config](https://github.com/expo/expo) | 58.0.8 | [MIT](licenses/expo__config@58.0.8.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/config-plugins](https://github.com/expo/expo) | 58.0.10 | [MIT](licenses/expo__config-plugins@58.0.10.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/config-types](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo__config-types@58.0.3.txt) | Copyright (c) 2020-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/devcert](https://github.com/expo/devcert) | 1.2.2 | [MIT](licenses/expo__devcert@1.2.2.txt) | Copyright (c) 2017 Dave Wasmer; Copyright (c) 2021-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/devtools](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo__devtools@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/dom-webview](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo__dom-webview@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [@expo/env](https://github.com/expo/expo) | 2.5.3 | [MIT](licenses/expo__env@2.5.3.txt) | Copyright (c) 2023-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/fingerprint](https://github.com/expo/expo) | 0.21.6 | [MIT](licenses/expo__fingerprint@0.21.6.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/image-utils](https://github.com/expo/expo) | 0.8.17 | [MIT](licenses/expo__image-utils@0.8.17.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/image-utils](https://github.com/expo/expo) | 0.12.5 | [MIT](licenses/expo__image-utils@0.12.5.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/inline-modules](https://github.com/expo/expo) | 0.2.7 | [MIT](licenses/expo__inline-modules@0.2.7.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/json-file](https://github.com/expo/expo) | 11.2.1 | [MIT](licenses/expo__json-file@11.2.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/local-build-cache-provider](https://github.com/expo/expo) | 58.0.8 | [MIT](licenses/expo__local-build-cache-provider@58.0.8.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/log-box](https://github.com/expo/expo) | 58.0.13 | [MIT](licenses/expo__log-box@58.0.13.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [@expo/log-box-utils](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo__log-box-utils@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/metro](https://github.com/expo/expo-metro) | 58.0.0 | [MIT](licenses/expo__metro@58.0.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates; Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/metro-config](https://github.com/expo/expo) | 58.0.17 | [MIT](licenses/expo__metro-config@58.0.17.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/metro-file-map](https://github.com/expo/expo) | 58.0.5 | [MIT](licenses/expo__metro-file-map@58.0.5.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/osascript](https://github.com/expo/expo) | 2.8.1 | [MIT](licenses/expo__osascript@2.8.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/package-manager](https://github.com/expo/expo) | 1.14.2 | [MIT](licenses/expo__package-manager@1.14.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/platforms](https://github.com/expo/expo) | 58.0.1 | [MIT](licenses/expo__platforms@58.0.1.txt) | Copyright (c) 2023-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/plist](https://github.com/expo/expo) | 0.10.1 | [MIT](licenses/expo__plist@0.10.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/prebuild-config](https://github.com/expo/expo) | 58.0.16 | [MIT](licenses/expo__prebuild-config@58.0.16.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/require-utils](https://github.com/expo/expo) | 55.0.8 | [MIT](licenses/expo__require-utils@55.0.8.txt) | Copyright (c) 2025-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/require-utils](https://github.com/expo/expo) | 58.0.4 | [MIT](licenses/expo__require-utils@58.0.4.txt) | Copyright (c) 2025-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/router-server](https://github.com/expo/expo) | 58.0.17 | [MIT](licenses/expo__router-server@58.0.17.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/schema-utils](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo__schema-utils@58.0.3.txt) | Copyright (c) 2025-present 650 Industries, Inc. (aka Expo) |  |
| @expo/sdk-runtime-versions | 1.0.1 | [MIT](licenses/expo__sdk-runtime-versions@1.0.1.txt) | Copyright (c) 2025-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/spawn-async](https://github.com/expo/spawn-async) | 1.8.0 | [MIT](licenses/expo__spawn-async@1.8.0.txt) | Copyright (c) 2015 650 Industries |  |
| [@expo/sudo-prompt](https://github.com/expo/sudo-prompt) | 9.3.2 | [MIT](licenses/expo__sudo-prompt@9.3.2.txt) | Copyright (c) 2015 Joran Dirk Greef |  |
| @expo/ws-tunnel | 2.0.1 | [MIT](licenses/expo__ws-tunnel@2.0.1.txt) | Copyright (c) 2025-present 650 Industries, Inc. (aka Expo) |  |
| [@expo/xcpretty](https://github.com/expo/expo) | 4.4.7 | [MIT](licenses/expo__xcpretty@4.4.7.txt) | Copyright (c) 2013-2016 Marin Usalj; Copyright (c) 2021-present 650 Industries, Inc. (aka Expo) |  |
| [@hot-updater/cli-tools](https://github.com/gronxb/hot-updater) | 0.36.13 | [MIT](licenses/hot-updater__cli-tools@0.36.13.txt) | Copyright (c) 2023 Sungyu Kang |  |
| [@hot-updater/core](https://github.com/gronxb/hot-updater) | 0.36.13 | [MIT](licenses/hot-updater__core@0.36.13.txt) | Copyright (c) 2023 Sungyu Kang |  |
| [@hot-updater/js](https://github.com/gronxb/hot-updater) | 0.36.13 | [MIT](licenses/hot-updater__js@0.36.13.txt) | Copyright (c) 2023 Sungyu Kang |  |
| [@hot-updater/plugin-core](https://github.com/gronxb/hot-updater) | 0.36.13 | [MIT](licenses/hot-updater__plugin-core@0.36.13.txt) | Copyright (c) 2023 Sungyu Kang |  |
| [@hot-updater/react-native](https://github.com/gronxb/hot-updater) | 0.36.13 | [MIT](licenses/hot-updater__react-native@0.36.13.txt) | Copyright (c) 2023 Sungyu Kang | direct, iOS |
| [@isaacs/fs-minipass](https://github.com/npm/fs-minipass) | 4.0.1 | [ISC](licenses/isaacs__fs-minipass@4.0.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [@isaacs/ttlcache](https://github.com/isaacs/ttlcache) | 1.4.1 | [ISC](licenses/isaacs__ttlcache@1.4.1.txt) | Copyright (c) 2022-2023 - Isaac Z. Schlueter and Contributors |  |
| [@jest/schemas](https://github.com/jestjs/jest) | 29.6.3 | [MIT](licenses/jest__schemas@29.6.3.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@jest/types](https://github.com/jestjs/jest) | 29.6.3 | [MIT](licenses/jest__types@29.6.3.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@jridgewell/gen-mapping](https://github.com/jridgewell/sourcemaps) | 0.3.13 | [MIT](licenses/jridgewell__gen-mapping@0.3.13.txt) | Copyright 2024 Justin Ridgewell <justin@ridgewell.name> |  |
| [@jridgewell/remapping](https://github.com/jridgewell/sourcemaps) | 2.3.5 | [MIT](licenses/jridgewell__remapping@2.3.5.txt) | Copyright 2024 Justin Ridgewell <justin@ridgewell.name> |  |
| [@jridgewell/resolve-uri](https://github.com/jridgewell/resolve-uri) | 3.1.2 | [MIT](licenses/jridgewell__resolve-uri@3.1.2.txt) | Copyright 2019 Justin Ridgewell <jridgewell@google.com> |  |
| [@jridgewell/source-map](https://github.com/jridgewell/sourcemaps) | 0.3.11 | [MIT](licenses/jridgewell__source-map@0.3.11.txt) | Copyright 2024 Justin Ridgewell <justin@ridgewell.name> |  |
| [@jridgewell/sourcemap-codec](https://github.com/jridgewell/sourcemaps) | 1.5.5 | [MIT](licenses/jridgewell__sourcemap-codec@1.5.5.txt) | Copyright 2024 Justin Ridgewell <justin@ridgewell.name> |  |
| [@jridgewell/trace-mapping](https://github.com/jridgewell/sourcemaps) | 0.3.31 | [MIT](licenses/jridgewell__trace-mapping@0.3.31.txt) | Copyright 2024 Justin Ridgewell <justin@ridgewell.name> |  |
| [@nodable/entities](https://github.com/nodable/val-parsers) | 2.1.0 | [MIT](licenses/nodable__entities@2.1.0.txt) | Amit Gupta (https://solothought.com) |  |
| [@oxc-project/types](https://github.com/oxc-project/oxc) | 0.141.0 | [MIT](licenses/oxc-project__types@0.141.0.txt) | Copyright (c) 2024-present VoidZero Inc. & Contributors; Copyright (c) 2023 Boshen |  |
| [@oxc-project/types](https://github.com/oxc-project/oxc) | 0.154.0 | [MIT](licenses/oxc-project__types@0.154.0.txt) | Copyright (c) 2024-present VoidZero Inc. & Contributors; Copyright (c) 2023 Boshen |  |
| [@quansync/fs](https://github.com/quansync-dev/fs) | 1.1.0 | [MIT](licenses/quansync__fs@1.1.0.txt) | Copyright © 2025-PRESENT Kevin Deng (https://github.com/sxzz) |  |
| [@react-native-async-storage/async-storage](https://github.com/react-native-async-storage/async-storage) | 2.2.0 | [MIT](licenses/react-native-async-storage__async-storage@2.2.0.txt) | Copyright (c) 2015-present, Facebook, Inc | direct, iOS |
| [@react-native/asset-utils](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__asset-utils@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/babel-plugin-codegen](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__babel-plugin-codegen@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/babel-preset](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__babel-preset@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/codegen](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__codegen@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/community-cli-plugin](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__community-cli-plugin@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/debugger-frontend](https://github.com/react/react-native) | 0.88.0 | [BSD-3-Clause](licenses/react-native__debugger-frontend@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates; Copyright 2014 The Chromium Authors. All rights reserved |  |
| [@react-native/debugger-shell](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__debugger-shell@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/dev-middleware](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__dev-middleware@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/gradle-plugin](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__gradle-plugin@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/js-polyfills](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__js-polyfills@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/metro-babel-transformer](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__metro-babel-transformer@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/metro-config](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__metro-config@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/normalize-colors](https://github.com/facebook/react-native) | 0.74.89 | [MIT](licenses/react-native__normalize-colors@0.74.89.txt) | Meta Platforms, Inc. and affiliates |  |
| [@react-native/normalize-colors](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__normalize-colors@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@react-native/virtualized-lists](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native__virtualized-lists@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [@revenuecat/purchases-js](https://github.com/RevenueCat/purchases-js) | 1.54.0 | [MIT](licenses/revenuecat__purchases-js@1.54.0.txt) | Copyright (c) 2023 RevenueCat |  |
| [@revenuecat/purchases-js-hybrid-mappings](https://github.com/RevenueCat/purchases-hybrid-common) | 18.33.1 | [MIT](licenses/revenuecat__purchases-js-hybrid-mappings@18.33.1.txt) | RevenueCat, Inc. |  |
| [@revenuecat/purchases-typescript-internal](https://github.com/RevenueCat/purchases-hybrid-common) | 18.33.1 | [MIT](licenses/revenuecat__purchases-typescript-internal@18.33.1.txt) | RevenueCat, Inc. |  |
| [@shopify/react-native-skia](https://github.com/Shopify/react-native-skia) | 2.14.0 | [MIT](licenses/shopify__react-native-skia@2.14.0.txt) | Copyright 2026-present, William Candillon; Copyright 2021-2026, Shopify Inc | direct, iOS |
| [@sinclair/typebox](https://github.com/sinclairzx81/typebox-legacy) | 0.27.10 | [MIT](licenses/sinclair__typebox@0.27.10.txt) | Copyright (c) 2017-2023 Haydn Paterson (sinclair) <haydn.developer@gmail.com> |  |
| [@supabase/auth-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__auth-js@2.108.1.txt) | Copyright (c) 2020 Supabase |  |
| [@supabase/functions-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__functions-js@2.108.1.txt) | Copyright (c) 2020 Supabase |  |
| [@supabase/phoenix](https://github.com/supabase/phoenix) | 0.4.2 | [MIT](licenses/supabase__phoenix@0.4.2.txt) | Copyright (c) 2014 Chris McCord |  |
| [@supabase/postgrest-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__postgrest-js@2.108.1.txt) | Copyright (c) 2020 Supabase |  |
| [@supabase/realtime-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__realtime-js@2.108.1.txt) | Copyright (c) 2020 Supabase |  |
| [@supabase/storage-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__storage-js@2.108.1.txt) | Copyright (c) 2020 Supabase |  |
| [@supabase/supabase-js](https://github.com/supabase/supabase-js) | 2.108.1 | [MIT](licenses/supabase__supabase-js@2.108.1.txt) | Copyright (c) 2020 Supabase | direct |
| [@types/emscripten](https://github.com/DefinitelyTyped/DefinitelyTyped) | 1.41.6 | [MIT](licenses/types__emscripten@1.41.6.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/istanbul-lib-coverage](https://github.com/DefinitelyTyped/DefinitelyTyped) | 2.0.6 | [MIT](licenses/types__istanbul-lib-coverage@2.0.6.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/istanbul-lib-report](https://github.com/DefinitelyTyped/DefinitelyTyped) | 3.0.3 | [MIT](licenses/types__istanbul-lib-report@3.0.3.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/istanbul-reports](https://github.com/DefinitelyTyped/DefinitelyTyped) | 3.0.4 | [MIT](licenses/types__istanbul-reports@3.0.4.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/json-schema](https://github.com/DefinitelyTyped/DefinitelyTyped) | 7.0.15 | [MIT](licenses/types__json-schema@7.0.15.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/node](https://github.com/DefinitelyTyped/DefinitelyTyped) | 25.9.1 | [MIT](licenses/types__node@25.9.1.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/react](https://github.com/DefinitelyTyped/DefinitelyTyped) | 19.3.0 | [MIT](licenses/types__react@19.3.0.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/react-test-renderer](https://github.com/DefinitelyTyped/DefinitelyTyped) | 19.3.0 | [MIT](licenses/types__react-test-renderer@19.3.0.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/vexflow](https://github.com/DefinitelyTyped/DefinitelyTyped) | 1.2.42 | [MIT](licenses/types__vexflow@1.2.42.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/yargs](https://github.com/DefinitelyTyped/DefinitelyTyped) | 17.0.35 | [MIT](licenses/types__yargs@17.0.35.txt) | Copyright (c) Microsoft Corporation |  |
| [@types/yargs-parser](https://github.com/DefinitelyTyped/DefinitelyTyped) | 21.0.3 | [MIT](licenses/types__yargs-parser@21.0.3.txt) | Copyright (c) Microsoft Corporation |  |
| [@ungap/structured-clone](https://github.com/ungap/structured-clone) | 1.3.1 | [ISC](licenses/ungap__structured-clone@1.3.1.txt) | Copyright (c) 2021, Andrea Giammarchi, @WebReflection |  |
| [@webgpu/types](https://github.com/gpuweb/types) | 0.1.21 | [BSD-3-Clause](licenses/webgpu__types@0.1.21.txt) | Copyright 2022 WebGPU Developers |  |
| [@xmldom/xmldom](https://github.com/xmldom/xmldom) | 0.8.13 | [MIT](licenses/xmldom__xmldom@0.8.13.txt) | Copyright 2019 - present Christopher J. Brody and other contributors, as listed in: https://github.com/xmldom/xmldom/graphs/contributors; Copyright 2012 - 2017 @jindw <jindw@xidea.org> and other contributors, as listed in: https://github.com/jindw/xmldom/graphs/contributors |  |
| [@xmldom/xmldom](https://github.com/xmldom/xmldom) | 0.9.12 | [MIT](licenses/xmldom__xmldom@0.9.12.txt) | Copyright 2019 - present Christopher J. Brody and other contributors, as listed in: https://github.com/xmldom/xmldom/graphs/contributors; Copyright 2012 - 2017 @jindw <jindw@xidea.org> and other contributors, as listed in: https://github.com/jindw/xmldom/graphs/contributors |  |
| [@yarnpkg/lockfile](https://github.com/yarnpkg/yarn/blob/master/packages/lockfile) | 1.1.0 | [BSD-2-Clause](licenses/yarnpkg__lockfile@1.1.0.txt) |  |  |
| [2g](https://github.com/kitten/2g) | 1.0.1 | [MIT](licenses/2g@1.0.1.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo), |  |
| [abbrev](https://github.com/npm/abbrev-js) | 4.0.0 | [ISC](licenses/abbrev@4.0.0.txt) | Copyright (c) Isaac Z. Schlueter and Contributors; Copyright Isaac Z. Schlueter and Contributors |  |
| [abort-controller](https://github.com/mysticatea/abort-controller) | 3.0.0 | [MIT](licenses/abort-controller@3.0.0.txt) | Copyright (c) 2017 Toru Nagashima |  |
| [accepts](https://github.com/jshttp/accepts) | 1.3.8 | [MIT](licenses/accepts@1.3.8.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [accepts](https://github.com/jshttp/accepts) | 2.0.0 | [MIT](licenses/accepts@2.0.0.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [acorn](https://github.com/acornjs/acorn) | 8.16.0 | [MIT](licenses/acorn@8.16.0.txt) | Copyright (C) 2012-2022 by various contributors (see AUTHORS) |  |
| [agent-base](https://github.com/TooTallNate/proxy-agents) | 7.1.4 | [MIT](licenses/agent-base@7.1.4.txt) | Copyright (c) 2013 Nathan Rajlich <nathan@tootallnate.net> |  |
| [agent-cli-detector](https://github.com/expo/agent-cli-detector) | 0.1.7 | [MIT](licenses/agent-cli-detector@0.1.7.txt) | Copyright (c) 2026 David Mokos |  |
| [ajv](https://github.com/ajv-validator/ajv) | 8.20.0 | [MIT](licenses/ajv@8.20.0.txt) | Copyright (c) 2015-2021 Evgeny Poberezkin |  |
| [ajv-formats](https://github.com/ajv-validator/ajv-formats) | 3.0.1 | [MIT](licenses/ajv-formats@3.0.1.txt) | Copyright (c) 2020 Evgeny Poberezkin |  |
| [ajv-keywords](https://github.com/epoberezkin/ajv-keywords) | 5.1.0 | [MIT](licenses/ajv-keywords@5.1.0.txt) | Copyright (c) 2016 Evgeny Poberezkin |  |
| [anser](https://github.com/IonicaBizau/anser) | 1.4.10 | [MIT](licenses/anser@1.4.10.txt) | Copyright (c) 2012-20 Ionică Bizău <bizauionica@gmail.com> (https://ionicabizau.net) |  |
| [ansi-escapes](https://github.com/sindresorhus/ansi-escapes) | 4.3.2 | [MIT](licenses/ansi-escapes@4.3.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [ansi-regex](https://github.com/chalk/ansi-regex) | 4.1.1 | [MIT](licenses/ansi-regex@4.1.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [ansi-regex](https://github.com/chalk/ansi-regex) | 5.0.1 | [MIT](licenses/ansi-regex@5.0.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [ansi-styles](https://github.com/chalk/ansi-styles) | 3.2.1 | [MIT](licenses/ansi-styles@3.2.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [ansi-styles](https://github.com/chalk/ansi-styles) | 4.3.0 | [MIT](licenses/ansi-styles@4.3.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [ansi-styles](https://github.com/chalk/ansi-styles) | 5.2.0 | [MIT](licenses/ansi-styles@5.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [arg](https://github.com/vercel/arg) | 5.0.2 | [MIT](licenses/arg@5.0.2.txt) | Copyright (c) 2021 Vercel, Inc |  |
| [argparse](https://github.com/nodeca/argparse) | 2.0.1 | [Python-2.0](licenses/argparse@2.0.1.txt) | Copyright (c) 1991 - 1995, Stichting Mathematisch Centrum Amsterdam, |  |
| [asap](https://github.com/kriskowal/asap) | 2.0.6 | [MIT](licenses/asap@2.0.6.txt) | Copyright 2009–2014 Contributors. All rights reserved |  |
| [await-lock](https://github.com/ide/await-lock) | 2.2.2 | [MIT](licenses/await-lock@2.2.2.txt) | Copyright (c) 2015-present James Ide |  |
| [babel-plugin-polyfill-corejs2](https://github.com/babel/babel-polyfills) | 0.4.17 | [MIT](licenses/babel-plugin-polyfill-corejs2@0.4.17.txt) | Copyright (c) 2014-present Nicolò Ribaudo and other contributors |  |
| [babel-plugin-polyfill-corejs3](https://github.com/babel/babel-polyfills) | 0.13.0 | [MIT](licenses/babel-plugin-polyfill-corejs3@0.13.0.txt) | Copyright (c) 2014-present Nicolò Ribaudo and other contributors |  |
| [babel-plugin-polyfill-regenerator](https://github.com/babel/babel-polyfills) | 0.6.8 | [MIT](licenses/babel-plugin-polyfill-regenerator@0.6.8.txt) | Copyright (c) 2014-present Nicolò Ribaudo and other contributors |  |
| [babel-plugin-react-compiler](https://github.com/facebook/react) | 1.0.0 | [MIT](licenses/babel-plugin-react-compiler@1.0.0.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [babel-plugin-react-native-web](https://github.com/necolas/react-native-web) | 0.21.4 | [MIT](licenses/babel-plugin-react-native-web@0.21.4.txt) | Copyright (c) Nicolas Gallagher |  |
| [babel-plugin-syntax-hermes-parser](https://github.com/facebook/hermes) | 0.36.0 | [MIT](licenses/babel-plugin-syntax-hermes-parser@0.36.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [babel-plugin-transform-flow-enums](https://github.com/facebook/flow) | 0.0.2 | [MIT](licenses/babel-plugin-transform-flow-enums@0.0.2.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [babel-preset-expo](https://github.com/expo/expo) | 58.0.20 | [MIT](licenses/babel-preset-expo@58.0.20.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [badgin](https://github.com/jaulz/badgin) | 1.2.3 | [MIT](licenses/badgin@1.2.3.txt) | Julian Hundeloh |  |
| [balanced-match](https://github.com/juliangruber/balanced-match) | 4.0.4 | [MIT](licenses/balanced-match@4.0.4.txt) |  |  |
| [barcode-detector](https://github.com/Sec-ant/barcode-detector) | 3.2.2 | [MIT](licenses/barcode-detector@3.2.2.txt) | Copyright (c) 2023 Ze-Zheng Wu |  |
| [base64-js](https://github.com/beatgammit/base64-js) | 1.5.1 | [MIT](licenses/base64-js@1.5.1.txt) | Copyright (c) 2014 Jameson Little |  |
| [baseline-browser-mapping](https://github.com/web-platform-dx/baseline-browser-mapping) | 2.11.21 | [Apache-2.0](licenses/baseline-browser-mapping@2.11.21.txt) | copyright license to reproduce, prepare Derivative Works of,; (c) You must retain, in the Source form of any Derivative Works |  |
| [big-integer](https://github.com/peterolson/BigInteger.js) | 1.6.52 | [Unlicense](licenses/big-integer@1.6.52.txt) | Peter Olson |  |
| [bindings](https://github.com/TooTallNate/node-bindings) | 1.5.0 | [MIT](licenses/bindings@1.5.0.txt) | Copyright (c) 2012 Nathan Rajlich &lt;nathan@tootallnate.net&gt; |  |
| [bit-twiddle](https://github.com/mikolalysenko/bit-twiddle) | 1.0.2 | [MIT](licenses/bit-twiddle@1.0.2.txt) | Copyright (c) 2013 Mikola Lysenko |  |
| [bl](https://github.com/rvagg/bl) | 4.1.0 | [MIT](licenses/bl@4.1.0.txt) | Copyright (c) 2013-2019 bl contributors |  |
| [boolbase](https://github.com/fb55/boolbase) | 1.0.0 | [ISC](licenses/boolbase@1.0.0.txt) | Felix Boehm |  |
| [bplist-creator](https://github.com/nearinfinity/node-bplist-creator) | 0.1.0 | [MIT](licenses/bplist-creator@0.1.0.txt) | Copyright (c) 2012 Near Infinity Corporation |  |
| [bplist-parser](https://github.com/nearinfinity/node-bplist-parser) | 0.3.1 | [MIT](licenses/bplist-parser@0.3.1.txt) | Joe Ferner |  |
| [brace-expansion](https://github.com/juliangruber/brace-expansion) | 5.0.6 | [MIT](licenses/brace-expansion@5.0.6.txt) | Copyright Julian Gruber <julian@juliangruber.com> |  |
| [braces](https://github.com/micromatch/braces) | 3.0.3 | [MIT](licenses/braces@3.0.3.txt) | Copyright (c) 2014-present, Jon Schlinkert |  |
| [browserslist](https://github.com/browserslist/browserslist) | 4.28.9 | [MIT](licenses/browserslist@4.28.9.txt) | Copyright 2014 Andrey Sitnik <andrey@sitnik.es> and other contributors |  |
| [bser](https://github.com/facebook/watchman) | 2.1.1 | [Apache-2.0](licenses/bser@2.1.1.txt) | Wez Furlong (http://wezfurlong.org) |  |
| [buffer](https://github.com/feross/buffer) | 5.7.1 | [MIT](licenses/buffer@5.7.1.txt) | Copyright (c) Feross Aboukhadijeh, and other contributors |  |
| [buffer-from](https://github.com/LinusU/buffer-from) | 1.1.2 | [MIT](licenses/buffer-from@1.1.2.txt) | Copyright (c) 2016, 2018 Linus Unnebäck |  |
| [bytes](https://github.com/visionmedia/bytes.js) | 3.1.2 | [MIT](licenses/bytes@3.1.2.txt) | Copyright (c) 2012-2014 TJ Holowaychuk <tj@vision-media.ca>; Copyright (c) 2015 Jed Watson <jed.watson@me.com> |  |
| [call-bind](https://github.com/ljharb/call-bind) | 1.0.9 | [MIT](licenses/call-bind@1.0.9.txt) | Copyright (c) 2020 Jordan Harband |  |
| [call-bind-apply-helpers](https://github.com/ljharb/call-bind-apply-helpers) | 1.0.2 | [MIT](licenses/call-bind-apply-helpers@1.0.2.txt) | Copyright (c) 2024 Jordan Harband |  |
| [call-bound](https://github.com/ljharb/call-bound) | 1.0.4 | [MIT](licenses/call-bound@1.0.4.txt) | Copyright (c) 2024 Jordan Harband |  |
| [camelcase](https://github.com/sindresorhus/camelcase) | 6.3.0 | [MIT](licenses/camelcase@6.3.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [caniuse-lite](https://github.com/browserslist/caniuse-lite) | 1.0.30001810 | [CC-BY-4.0](licenses/caniuse-lite@1.0.30001810.txt) | copyright and certain other rights. Our licenses are; copyright--then that use is not regulated by the license. Our |  |
| [canvaskit-wasm](https://github.com/google/skia/tree/main/modules/canvaskit) | 0.41.0 | [BSD-3-Clause](licenses/canvaskit-wasm@0.41.0.txt) | Copyright (c) 2011 Google Inc. All rights reserved |  |
| [chalk](https://github.com/chalk/chalk) | 2.4.2 | [MIT](licenses/chalk@2.4.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [chalk](https://github.com/chalk/chalk) | 4.1.2 | [MIT](licenses/chalk@4.1.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [chownr](https://github.com/isaacs/chownr) | 1.1.4 | [ISC](licenses/chownr@1.1.4.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [chownr](https://github.com/isaacs/chownr) | 3.0.0 | [BlueOak-1.0.0](licenses/chownr@3.0.0.txt) | Isaac Z. Schlueter (http://blog.izs.me/) |  |
| [ci-info](https://github.com/watson/ci-info) | 3.9.0 | [MIT](licenses/ci-info@3.9.0.txt) | Copyright (c) 2016 Thomas Watson Steen |  |
| [cli-cursor](https://github.com/sindresorhus/cli-cursor) | 2.1.0 | [MIT](licenses/cli-cursor@2.1.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [cli-spinners](https://github.com/sindresorhus/cli-spinners) | 2.9.2 | [MIT](licenses/cli-spinners@2.9.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [cliui](https://github.com/yargs/cliui) | 8.0.1 | [ISC](licenses/cliui@8.0.1.txt) | Copyright (c) 2015, Contributors |  |
| [clone](https://github.com/pvorb/node-clone) | 1.0.4 | [MIT](licenses/clone@1.0.4.txt) | Copyright © 2011-2015 Paul Vorbach <paul@vorba.ch> |  |
| [color-convert](https://github.com/Qix-/color-convert) | 1.9.3 | [MIT](licenses/color-convert@1.9.3.txt) | Copyright (c) 2011-2016 Heather Arthur <fayearthur@gmail.com> |  |
| [color-convert](https://github.com/Qix-/color-convert) | 2.0.1 | [MIT](licenses/color-convert@2.0.1.txt) | Copyright (c) 2011-2016 Heather Arthur <fayearthur@gmail.com> |  |
| [color-name](https://github.com/dfcreative/color-name) | 1.1.3 | [MIT](licenses/color-name@1.1.3.txt) | Copyright (c) 2015 Dmitry Ivanov |  |
| [color-name](https://github.com/colorjs/color-name) | 1.1.4 | [MIT](licenses/color-name@1.1.4.txt) | Copyright (c) 2015 Dmitry Ivanov |  |
| [commander](https://github.com/tj/commander.js) | 2.20.3 | [MIT](licenses/commander@2.20.3.txt) | Copyright (c) 2011 TJ Holowaychuk <tj@vision-media.ca> |  |
| [commander](https://github.com/tj/commander.js) | 7.2.0 | [MIT](licenses/commander@7.2.0.txt) | Copyright (c) 2011 TJ Holowaychuk <tj@vision-media.ca> |  |
| [commander](https://github.com/tj/commander.js) | 12.1.0 | [MIT](licenses/commander@12.1.0.txt) | Copyright (c) 2011 TJ Holowaychuk <tj@vision-media.ca> |  |
| [compressible](https://github.com/jshttp/compressible) | 2.0.18 | [MIT](licenses/compressible@2.0.18.txt) | Copyright (c) 2013 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2014 Jeremiah Senkpiel <fishrock123@rocketmail.com>; Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [compression](https://github.com/expressjs/compression) | 1.8.2 | [MIT](licenses/compression@1.8.2.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2014-2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [connect](https://github.com/senchalabs/connect) | 3.7.0 | [MIT](licenses/connect@3.7.0.txt) | Copyright (c) 2010 Sencha Inc; Copyright (c) 2011 LearnBoost; Copyright (c) 2011-2014 TJ Holowaychuk |  |
| [convert-source-map](https://github.com/thlorenz/convert-source-map) | 2.0.0 | [MIT](licenses/convert-source-map@2.0.0.txt) | Copyright 2013 Thorsten Lorenz |  |
| [core-js-compat](https://github.com/zloirock/core-js) | 3.50.0 | [MIT](licenses/core-js-compat@3.50.0.txt) | Copyright (c) 2013–2025 Denis Pushkarev (zloirock.ru); Copyright (c) 2025–2026 CoreJS Company (core-js.io) |  |
| [core-util-is](https://github.com/isaacs/core-util-is) | 1.0.3 | [MIT](licenses/core-util-is@1.0.3.txt) | Copyright Node.js contributors. All rights reserved |  |
| [cross-fetch](https://github.com/lquixada/cross-fetch) | 3.2.0 | [MIT](licenses/cross-fetch@3.2.0.txt) | Copyright (c) 2017 Leonardo Quixadá |  |
| [cross-spawn](https://github.com/moxystudio/node-cross-spawn) | 7.0.6 | [MIT](licenses/cross-spawn@7.0.6.txt) | Copyright (c) 2018 Made With MOXY Lda <hello@moxy.studio> |  |
| [css-in-js-utils](https://github.com/robinweser/css-in-js-utils) | 3.1.0 | [MIT](licenses/css-in-js-utils@3.1.0.txt) | Copyright (c) 2017 Robin Frischmann |  |
| [css-select](https://github.com/fb55/css-select) | 5.2.2 | [BSD-2-Clause](licenses/css-select@5.2.2.txt) | Copyright (c) Felix Böhm |  |
| [css-tree](https://github.com/csstree/csstree) | 1.1.3 | [MIT](licenses/css-tree@1.1.3.txt) | Copyright (C) 2016-2019 by Roman Dvornov |  |
| [css-what](https://github.com/fb55/css-what) | 6.2.2 | [BSD-2-Clause](licenses/css-what@6.2.2.txt) | Copyright (c) Felix Böhm |  |
| [csstype](https://github.com/frenic/csstype) | 3.2.3 | [MIT](licenses/csstype@3.2.3.txt) | Copyright (c) 2017-2018 Fredrik Nicol |  |
| [debug](https://github.com/visionmedia/debug) | 2.6.9 | [MIT](licenses/debug@2.6.9.txt) | Copyright (c) 2014 TJ Holowaychuk <tj@vision-media.ca> |  |
| [debug](https://github.com/visionmedia/debug) | 3.2.7 | [MIT](licenses/debug@3.2.7.txt) | Copyright (c) 2014 TJ Holowaychuk <tj@vision-media.ca> |  |
| [debug](https://github.com/debug-js/debug) | 4.4.3 | [MIT](licenses/debug@4.4.3.txt) | Copyright (c) 2014-2017 TJ Holowaychuk <tj@vision-media.ca>; Copyright (c) 2018-2021 Josh Junon |  |
| [deep-extend](https://github.com/unclechu/node-deep-extend) | 0.6.0 | [MIT](licenses/deep-extend@0.6.0.txt) | Copyright (c) 2013-2018, Viacheslav Lotsmanov |  |
| [deepmerge](https://github.com/TehShrike/deepmerge) | 4.3.1 | [MIT](licenses/deepmerge@4.3.1.txt) | Copyright (c) 2012 James Halliday, Josh Duff, and other contributors |  |
| [defaults](https://github.com/sindresorhus/node-defaults) | 1.0.4 | [MIT](licenses/defaults@1.0.4.txt) | Copyright (c) 2022 Sindre Sorhus; Copyright (c) 2015 Elijah Insua |  |
| [define-data-property](https://github.com/ljharb/define-data-property) | 1.1.4 | [MIT](licenses/define-data-property@1.1.4.txt) | Copyright (c) 2023 Jordan Harband |  |
| [define-lazy-prop](https://github.com/sindresorhus/define-lazy-prop) | 2.0.0 | [MIT](licenses/define-lazy-prop@2.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [defu](https://github.com/unjs/defu) | 6.1.7 | [MIT](licenses/defu@6.1.7.txt) | Copyright (c) Pooya Parsa <pooya@pi0.io> |  |
| [depd](https://github.com/dougwilson/nodejs-depd) | 2.0.0 | [MIT](licenses/depd@2.0.0.txt) | Copyright (c) 2014-2018 Douglas Christopher Wilson |  |
| [destroy](https://github.com/stream-utils/destroy) | 1.2.0 | [MIT](licenses/destroy@1.2.0.txt) | Copyright (c) 2014 Jonathan Ong me@jongleberry.com; Copyright (c) 2015-2022 Douglas Christopher Wilson doug@somethingdoug.com |  |
| [detect-libc](https://github.com/lovell/detect-libc) | 2.1.2 | [Apache-2.0](licenses/detect-libc@2.1.2.txt) | copyright license to reproduce, prepare Derivative Works of,; (c) You must retain, in the Source form of any Derivative Works |  |
| [dnssd-advertise](https://github.com/kitten/dnssd-advertise) | 1.1.6 | [MIT](licenses/dnssd-advertise@1.1.6.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo), |  |
| [dom-serializer](https://github.com/cheeriojs/dom-serializer) | 2.0.0 | [MIT](licenses/dom-serializer@2.0.0.txt) | Copyright (c) 2014 The cheeriojs contributors |  |
| [domelementtype](https://github.com/fb55/domelementtype) | 2.3.0 | [BSD-2-Clause](licenses/domelementtype@2.3.0.txt) | Copyright (c) Felix Böhm |  |
| [domhandler](https://github.com/fb55/domhandler) | 5.0.3 | [BSD-2-Clause](licenses/domhandler@5.0.3.txt) | Copyright (c) Felix Böhm |  |
| [domutils](https://github.com/fb55/domutils) | 3.2.2 | [BSD-2-Clause](licenses/domutils@3.2.2.txt) | Copyright (c) Felix Böhm |  |
| [dunder-proto](https://github.com/es-shims/dunder-proto) | 1.0.1 | [MIT](licenses/dunder-proto@1.0.1.txt) | Copyright (c) 2024 ECMAScript Shims |  |
| [ee-first](https://github.com/jonathanong/ee-first) | 1.1.1 | [MIT](licenses/ee-first@1.1.1.txt) | Copyright (c) 2014 Jonathan Ong me@jongleberry.com |  |
| [electron-to-chromium](https://github.com/Kilian/electron-to-chromium) | 1.5.422 | [ISC](licenses/electron-to-chromium@1.5.422.txt) | Copyright 2018 Kilian Valkhof |  |
| [emoji-regex](https://github.com/mathiasbynens/emoji-regex) | 8.0.0 | [MIT](licenses/emoji-regex@8.0.0.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [encodeurl](https://github.com/pillarjs/encodeurl) | 1.0.2 | [MIT](licenses/encodeurl@1.0.2.txt) | Copyright (c) 2016 Douglas Christopher Wilson |  |
| [encodeurl](https://github.com/pillarjs/encodeurl) | 2.0.0 | [MIT](licenses/encodeurl@2.0.0.txt) | Copyright (c) 2016 Douglas Christopher Wilson |  |
| [entities](https://github.com/fb55/entities) | 4.5.0 | [BSD-2-Clause](licenses/entities@4.5.0.txt) | Copyright (c) Felix Böhm |  |
| [env-paths](https://github.com/sindresorhus/env-paths) | 2.2.1 | [MIT](licenses/env-paths@2.2.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [error-stack-parser](https://github.com/stacktracejs/error-stack-parser) | 2.1.4 | [MIT](licenses/error-stack-parser@2.1.4.txt) | Copyright (c) 2017 Eric Wendelin and other contributors |  |
| [es-define-property](https://github.com/ljharb/es-define-property) | 1.0.1 | [MIT](licenses/es-define-property@1.0.1.txt) | Copyright (c) 2024 Jordan Harband |  |
| [es-errors](https://github.com/ljharb/es-errors) | 1.3.0 | [MIT](licenses/es-errors@1.3.0.txt) | Copyright (c) 2024 Jordan Harband |  |
| [es-object-atoms](https://github.com/ljharb/es-object-atoms) | 1.1.2 | [MIT](licenses/es-object-atoms@1.1.2.txt) | Copyright (c) 2024 Jordan Harband |  |
| [es-toolkit](https://github.com/toss/es-toolkit) | 1.52.0 | [MIT](licenses/es-toolkit@1.52.0.txt) | Copyright (c) 2024 Viva Republica, Inc; Copyright OpenJS Foundation and other contributors <https://openjsf.org/> |  |
| [escalade](https://github.com/lukeed/escalade) | 3.2.0 | [MIT](licenses/escalade@3.2.0.txt) | Copyright (c) Luke Edwards <luke.edwards05@gmail.com> (lukeed.com) |  |
| [escape-html](https://github.com/component/escape-html) | 1.0.3 | [MIT](licenses/escape-html@1.0.3.txt) | Copyright (c) 2012-2013 TJ Holowaychuk; Copyright (c) 2015 Andreas Lubbe; Copyright (c) 2015 Tiancheng "Timothy" Gu |  |
| [escape-string-regexp](https://github.com/sindresorhus/escape-string-regexp) | 1.0.5 | [MIT](licenses/escape-string-regexp@1.0.5.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [escape-string-regexp](https://github.com/sindresorhus/escape-string-regexp) | 4.0.0 | [MIT](licenses/escape-string-regexp@4.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [etag](https://github.com/jshttp/etag) | 1.8.1 | [MIT](licenses/etag@1.8.1.txt) | Copyright (c) 2014-2016 Douglas Christopher Wilson |  |
| [event-target-shim](https://github.com/mysticatea/event-target-shim) | 5.0.1 | [MIT](licenses/event-target-shim@5.0.1.txt) | Copyright (c) 2015 Toru Nagashima |  |
| [expand-template](https://github.com/ralphtheninja/expand-template) | 2.0.3 | [(MIT OR WTFPL)](licenses/expand-template@2.0.3.txt) | Copyright (c) 2018 Lars-Magnus Skog |  |
| [expo](https://github.com/expo/expo) | 58.0.19 | [MIT](licenses/expo@58.0.19.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-apple-authentication](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo-apple-authentication@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-application](https://github.com/expo/expo) | 58.1.2 | [MIT](licenses/expo-application@58.1.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-asset](https://github.com/expo/expo) | 58.0.18 | [MIT](licenses/expo-asset@58.0.18.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-audio](https://github.com/expo/expo) | 58.0.10 | [MIT](licenses/expo-audio@58.0.10.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-auth-session](https://github.com/expo/expo) | 58.0.14 | [MIT](licenses/expo-auth-session@58.0.14.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct |
| [expo-camera](https://github.com/expo/expo) | 58.0.12 | [MIT](licenses/expo-camera@58.0.12.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-clipboard](https://github.com/expo/expo) | 58.0.4 | [MIT](licenses/expo-clipboard@58.0.4.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-constants](https://github.com/expo/expo) | 58.0.13 | [MIT](licenses/expo-constants@58.0.13.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-crypto](https://github.com/expo/expo) | 58.0.7 | [MIT](licenses/expo-crypto@58.0.7.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-dev-client](https://github.com/expo/expo) | 58.0.15 | [MIT](licenses/expo-dev-client@58.0.15.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-dev-launcher](https://github.com/expo/expo) | 58.0.21 | [MIT](licenses/expo-dev-launcher@58.0.21.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-dev-menu](https://github.com/expo/expo) | 58.0.13 | [MIT](licenses/expo-dev-menu@58.0.13.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-dev-menu-interface](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo-dev-menu-interface@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-device](https://github.com/expo/expo) | 58.0.5 | [MIT](licenses/expo-device@58.0.5.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-document-picker](https://github.com/expo/expo) | 58.0.4 | [MIT](licenses/expo-document-picker@58.0.4.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-file-system](https://github.com/expo/expo) | 58.0.11 | [MIT](licenses/expo-file-system@58.0.11.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-font](https://github.com/expo/expo) | 58.0.10 | [MIT](licenses/expo-font@58.0.10.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-glass-effect](https://github.com/expo/expo) | 58.0.5 | [MIT](licenses/expo-glass-effect@58.0.5.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-haptics](https://github.com/expo/expo) | 58.0.7 | [MIT](licenses/expo-haptics@58.0.7.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-image](https://github.com/expo/expo) | 58.0.17 | [MIT](licenses/expo-image@58.0.17.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-image-loader](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo-image-loader@58.0.3.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [expo-image-manipulator](https://github.com/expo/expo) | 58.0.15 | [MIT](licenses/expo-image-manipulator@58.0.15.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-image-picker](https://github.com/expo/expo) | 58.0.10 | [MIT](licenses/expo-image-picker@58.0.10.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-json-utils](https://github.com/expo/expo) | 58.0.1 | [MIT](licenses/expo-json-utils@58.0.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-keep-awake](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo-keep-awake@58.0.3.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-linear-gradient](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo-linear-gradient@58.0.3.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-linking](https://github.com/expo/expo) | 58.0.14 | [MIT](licenses/expo-linking@58.0.14.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-localization](https://github.com/expo/expo) | 58.0.5 | [MIT](licenses/expo-localization@58.0.5.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-manifests](https://github.com/expo/expo) | 58.0.1 | [MIT](licenses/expo-manifests@58.0.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-modules-autolinking](https://github.com/expo/expo) | 58.0.15 | [MIT](licenses/expo-modules-autolinking@58.0.15.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [expo-modules-cli](https://github.com/expo/expo) | 0.3.2 | [MIT](licenses/expo-modules-cli@0.3.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [expo-modules-core](https://github.com/expo/expo) | 58.0.26 | [MIT](licenses/expo-modules-core@58.0.26.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-modules-jsi](https://github.com/expo/expo) | 58.0.19 | [MIT](licenses/expo-modules-jsi@58.0.19.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-modules-macros](https://github.com/expo/expo-modules-macros) | 0.22.0 | [MIT](licenses/expo-modules-macros@0.22.0.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [expo-notifications](https://github.com/expo/expo) | 58.1.6 | [MIT](licenses/expo-notifications@58.1.6.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-print](https://github.com/expo/expo) | 58.0.7 | [MIT](licenses/expo-print@58.0.7.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-quick-actions](https://github.com/evanbacon/expo-quick-actions) | 6.0.2 | [MIT](licenses/expo-quick-actions@6.0.2.txt) | Copyright (c) 2023 Evan Bacon | direct, iOS |
| [expo-screen-orientation](https://github.com/expo/expo) | 58.0.3 | [MIT](licenses/expo-screen-orientation@58.0.3.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-server](https://github.com/expo/expo) | 58.0.6 | [MIT](licenses/expo-server@58.0.6.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |  |
| [expo-sharing](https://github.com/expo/expo) | 58.0.20 | [MIT](licenses/expo-sharing@58.0.20.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-splash-screen](https://github.com/expo/expo) | 58.0.11 | [MIT](licenses/expo-splash-screen@58.0.11.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-sqlite](https://github.com/expo/expo) | 58.0.14 | [MIT](licenses/expo-sqlite@58.0.14.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-status-bar](https://github.com/expo/expo) | 58.0.4 | [MIT](licenses/expo-status-bar@58.0.4.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-store-review](https://github.com/expo/expo) | 58.0.2 | [MIT](licenses/expo-store-review@58.0.2.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [expo-updates-interface](https://github.com/expo/expo) | 58.0.1 | [MIT](licenses/expo-updates-interface@58.0.1.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | iOS |
| [expo-web-browser](https://github.com/expo/expo) | 58.0.6 | [MIT](licenses/expo-web-browser@58.0.6.txt) | Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) | direct, iOS |
| [exponential-backoff](https://github.com/coveooss/exponential-backoff) | 3.1.3 | [Apache-2.0](licenses/exponential-backoff@3.1.3.txt) | copyright license to reproduce, prepare Derivative Works of,; (c) You must retain, in the Source form of any Derivative Works; Copyright 2019 Coveo Solutions Inc |  |
| [fast-deep-equal](https://github.com/epoberezkin/fast-deep-equal) | 3.1.3 | [MIT](licenses/fast-deep-equal@3.1.3.txt) | Copyright (c) 2017 Evgeny Poberezkin |  |
| [fast-uri](https://github.com/fastify/fast-uri) | 3.1.8 | [BSD-3-Clause](licenses/fast-uri@3.1.8.txt) | Copyright (c) 2011-2021, Gary Court until https://github.com/garycourt/uri-js/commit/a1acf730b4bba3f1097c9f52e7d9d3aba8cdcaae; Copyright (c) 2021-present The Fastify team <https://github.com/fastify/fastify#team> |  |
| [fast-xml-builder](https://github.com/NaturalIntelligence/fast-xml-builder) | 1.2.0 | [MIT](licenses/fast-xml-builder@1.2.0.txt) | Copyright (c) 2026 Natural Intelligence |  |
| [fast-xml-parser](https://github.com/NaturalIntelligence/fast-xml-parser) | 5.8.0 | [MIT](licenses/fast-xml-parser@5.8.0.txt) | Copyright (c) 2017 Amit Kumar Gupta | direct |
| [fb-dotslash](https://github.com/facebook/dotslash) | 0.5.8 | [(MIT OR Apache-2.0)](licenses/fb-dotslash@0.5.8.txt) | Meta Platforms, Inc. and affiliates |  |
| [fb-watchman](https://github.com/facebook/watchman) | 2.0.2 | [Apache-2.0](licenses/fb-watchman@2.0.2.txt) | Wez Furlong (http://wezfurlong.org) |  |
| [fbjs](https://github.com/facebook/fbjs) | 3.0.5 | [MIT](licenses/fbjs@3.0.5.txt) | Copyright (c) 2013-present, Facebook, Inc |  |
| [fbjs-css-vars](https://github.com/facebook/fbjs) | 1.0.2 | [MIT](licenses/fbjs-css-vars@1.0.2.txt) | Copyright (c) 2013-present, Facebook, Inc |  |
| [fdir](https://github.com/thecodrr/fdir) | 6.5.0 | [MIT](licenses/fdir@6.5.0.txt) | Copyright 2023 Abdullah Atta |  |
| [fetch-nodeshim](https://github.com/kitten/fetch-nodeshim) | 0.4.10 | [MIT](licenses/fetch-nodeshim@0.4.10.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo),; Copyright (c) 2016 - 2020 Node Fetch Team, |  |
| [file-uri-to-path](https://github.com/TooTallNate/file-uri-to-path) | 1.0.0 | [MIT](licenses/file-uri-to-path@1.0.0.txt) | Copyright (c) 2014 Nathan Rajlich <nathan@tootallnate.net> |  |
| [fill-range](https://github.com/jonschlinkert/fill-range) | 7.1.1 | [MIT](licenses/fill-range@7.1.1.txt) | Copyright (c) 2014-present, Jon Schlinkert |  |
| [finalhandler](https://github.com/pillarjs/finalhandler) | 1.1.2 | [MIT](licenses/finalhandler@1.1.2.txt) | Copyright (c) 2014-2017 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [find-yarn-workspace-root](https://github.com/square/find-yarn-workspace-root) | 2.0.0 | [Apache-2.0](licenses/find-yarn-workspace-root@2.0.0.txt) | copyright license to reproduce, prepare Derivative Works of,; (c) You must retain, in the Source form of any Derivative Works; Copyright 2017 Square, Inc |  |
| [flow-enums-runtime](https://github.com/facebook/flow) | 0.0.6 | [MIT](licenses/flow-enums-runtime@0.0.6.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [flow-estree](https://github.com/facebook/flow) | 0.327.0 | [MIT](licenses/flow-estree@0.327.0.txt) | Flow Team |  |
| [flow-estree](https://github.com/facebook/flow) | 0.331.0 | [MIT](licenses/flow-estree@0.331.0.txt) | Flow Team |  |
| [flow-parser](https://github.com/facebook/flow) | 0.327.0 | [MIT](licenses/flow-parser@0.327.0.txt) | Flow Team |  |
| [flow-parser](https://github.com/facebook/flow) | 0.331.0 | [MIT](licenses/flow-parser@0.331.0.txt) | Flow Team |  |
| [fresh](https://github.com/jshttp/fresh) | 0.5.2 | [MIT](licenses/fresh@0.5.2.txt) | Copyright (c) 2012 TJ Holowaychuk <tj@vision-media.ca>; Copyright (c) 2016-2017 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [fs-constants](https://github.com/mafintosh/fs-constants) | 1.0.0 | [MIT](licenses/fs-constants@1.0.0.txt) | Copyright (c) 2018 Mathias Buus |  |
| [fs-extra](https://github.com/jprichardson/node-fs-extra) | 10.1.0 | [MIT](licenses/fs-extra@10.1.0.txt) | Copyright (c) 2011-2017 JP Richardson |  |
| [function-bind](https://github.com/Raynos/function-bind) | 1.1.2 | [MIT](licenses/function-bind@1.1.2.txt) | Copyright (c) 2013 Raynos |  |
| [gensync](https://github.com/loganfsmyth/gensync) | 1.0.0-beta.2 | [MIT](licenses/gensync@1.0.0-beta.2.txt) | Copyright 2018 Logan Smyth <loganfsmyth@gmail.com> |  |
| [get-caller-file](https://github.com/stefanpenner/get-caller-file) | 2.0.5 | [ISC](licenses/get-caller-file@2.0.5.txt) | Copyright 2018 Stefan Penner |  |
| [get-intrinsic](https://github.com/ljharb/get-intrinsic) | 1.3.0 | [MIT](licenses/get-intrinsic@1.3.0.txt) | Copyright (c) 2020 Jordan Harband |  |
| [get-proto](https://github.com/ljharb/get-proto) | 1.0.1 | [MIT](licenses/get-proto@1.0.1.txt) | Copyright (c) 2025 Jordan Harband |  |
| [getenv](https://github.com/ctavan/node-getenv) | 2.0.0 | [MIT](licenses/getenv@2.0.0.txt) | Copyright (c) 2012-2019 Christoph Tavan <dev@tavan.de> |  |
| [github-from-package](https://github.com/substack/github-from-package) | 0.0.0 | [MIT](licenses/github-from-package@0.0.0.txt) | James Halliday |  |
| [gl](https://github.com/stackgl/headless-gl) | 9.0.0-rc.10 | [BSD-2-Clause](licenses/gl@9.0.0-rc.10.txt) | Mikola Lysenko |  |
| [glob](https://github.com/isaacs/node-glob) | 13.0.6 | [BlueOak-1.0.0](licenses/glob@13.0.6.txt) | Isaac Z. Schlueter (https://blog.izs.me/) |  |
| [glsl-tokenizer](https://github.com/gl-modules/glsl-tokenizer) | 2.1.5 | [MIT](licenses/glsl-tokenizer@2.1.5.txt) | Copyright (c) 2014 [Chris Dickinson](http://github.com/chrisdickinson) |  |
| [gopd](https://github.com/ljharb/gopd) | 1.2.0 | [MIT](licenses/gopd@1.2.0.txt) | Copyright (c) 2022 Jordan Harband |  |
| [graceful-fs](https://github.com/isaacs/node-graceful-fs) | 4.2.11 | [ISC](licenses/graceful-fs@4.2.11.txt) | Copyright (c) 2011-2022 Isaac Z. Schlueter, Ben Noordhuis, and Contributors |  |
| [has-flag](https://github.com/sindresorhus/has-flag) | 3.0.0 | [MIT](licenses/has-flag@3.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [has-flag](https://github.com/sindresorhus/has-flag) | 4.0.0 | [MIT](licenses/has-flag@4.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [has-property-descriptors](https://github.com/inspect-js/has-property-descriptors) | 1.0.2 | [MIT](licenses/has-property-descriptors@1.0.2.txt) | Copyright (c) 2022 Inspect JS |  |
| [has-symbols](https://github.com/inspect-js/has-symbols) | 1.1.0 | [MIT](licenses/has-symbols@1.1.0.txt) | Copyright (c) 2016 Jordan Harband |  |
| [hasown](https://github.com/inspect-js/hasOwn) | 2.0.4 | [MIT](licenses/hasown@2.0.4.txt) | Copyright (c) Jordan Harband and contributors |  |
| [hermes-compiler](https://github.com/facebook/hermes) | 260318099.0.4 | [MIT](licenses/hermes-compiler@260318099.0.4.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [hermes-estree](https://github.com/facebook/hermes) | 0.36.0 | [MIT](licenses/hermes-estree@0.36.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [hermes-parser](https://github.com/facebook/hermes) | 0.36.0 | [MIT](licenses/hermes-parser@0.36.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [hosted-git-info](https://github.com/npm/hosted-git-info) | 7.0.2 | [ISC](licenses/hosted-git-info@7.0.2.txt) | Copyright (c) 2015, Rebecca Turner |  |
| [http-errors](https://github.com/jshttp/http-errors) | 2.0.1 | [MIT](licenses/http-errors@2.0.1.txt) | Copyright (c) 2014 Jonathan Ong me@jongleberry.com; Copyright (c) 2016 Douglas Christopher Wilson doug@somethingdoug.com |  |
| [https-proxy-agent](https://github.com/TooTallNate/proxy-agents) | 7.0.6 | [MIT](licenses/https-proxy-agent@7.0.6.txt) | Copyright (c) 2013 Nathan Rajlich <nathan@tootallnate.net> |  |
| [hyphenate-style-name](https://github.com/rexxars/hyphenate-style-name) | 1.1.0 | [BSD-3-Clause](licenses/hyphenate-style-name@1.1.0.txt) | Copyright (c) 2015, Espen Hovlandsdal |  |
| [iceberg-js](https://github.com/supabase/iceberg-js) | 0.8.1 | [MIT](licenses/iceberg-js@0.8.1.txt) | Copyright (c) 2025 Supabase |  |
| [ieee754](https://github.com/feross/ieee754) | 1.2.1 | [BSD-3-Clause](licenses/ieee754@1.2.1.txt) | Copyright 2008 Fair Oaks Labs, Inc |  |
| [ignore](https://github.com/kaelzhang/node-ignore) | 5.3.2 | [MIT](licenses/ignore@5.3.2.txt) | Copyright (c) 2013 Kael Zhang <i@kael.me>, contributors |  |
| [immediate](https://github.com/calvinmetcalf/immediate) | 3.0.6 | [MIT](licenses/immediate@3.0.6.txt) | Copyright (c) 2012 Barnesandnoble.com, llc, Donavon West, Domenic Denicola, Brian Cavalier |  |
| [inherits](https://github.com/isaacs/inherits) | 2.0.4 | [ISC](licenses/inherits@2.0.4.txt) | Copyright (c) Isaac Z. Schlueter |  |
| [ini](https://github.com/isaacs/ini) | 1.3.8 | [ISC](licenses/ini@1.3.8.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [inline-style-prefixer](https://github.com/robinweser/inline-style-prefixer) | 7.0.1 | [MIT](licenses/inline-style-prefixer@7.0.1.txt) | Copyright (c) 2015 Robin Frischmann |  |
| [invariant](https://github.com/zertosh/invariant) | 2.2.4 | [MIT](licenses/invariant@2.2.4.txt) | Copyright (c) 2013-present, Facebook, Inc |  |
| [is-core-module](https://github.com/inspect-js/is-core-module) | 2.16.2 | [MIT](licenses/is-core-module@2.16.2.txt) | Copyright (c) 2014 Dave Justice |  |
| [is-docker](https://github.com/sindresorhus/is-docker) | 2.2.1 | [MIT](licenses/is-docker@2.2.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [is-fullwidth-code-point](https://github.com/sindresorhus/is-fullwidth-code-point) | 3.0.0 | [MIT](licenses/is-fullwidth-code-point@3.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [is-number](https://github.com/jonschlinkert/is-number) | 7.0.0 | [MIT](licenses/is-number@7.0.0.txt) | Copyright (c) 2014-present, Jon Schlinkert |  |
| [is-plain-obj](https://github.com/sindresorhus/is-plain-obj) | 2.1.0 | [MIT](licenses/is-plain-obj@2.1.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [is-wsl](https://github.com/sindresorhus/is-wsl) | 2.2.0 | [MIT](licenses/is-wsl@2.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [isarray](https://github.com/juliangruber/isarray) | 0.0.1 | [MIT](licenses/isarray@0.0.1.txt) | Julian Gruber |  |
| [isarray](https://github.com/juliangruber/isarray) | 1.0.0 | [MIT](licenses/isarray@1.0.0.txt) | Julian Gruber |  |
| [isarray](https://github.com/juliangruber/isarray) | 2.0.5 | [MIT](licenses/isarray@2.0.5.txt) | Copyright (c) 2013 Julian Gruber <julian@juliangruber.com> |  |
| [isexe](https://github.com/isaacs/isexe) | 2.0.0 | [ISC](licenses/isexe@2.0.0.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [isexe](https://github.com/isaacs/isexe) | 4.0.0 | [BlueOak-1.0.0](licenses/isexe@4.0.0.txt) | Isaac Z. Schlueter (http://blog.izs.me/) |  |
| [jest-get-type](https://github.com/jestjs/jest) | 29.6.3 | [MIT](licenses/jest-get-type@29.6.3.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [jest-util](https://github.com/jestjs/jest) | 29.7.0 | [MIT](licenses/jest-util@29.7.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [jest-validate](https://github.com/jestjs/jest) | 29.7.0 | [MIT](licenses/jest-validate@29.7.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [jest-worker](https://github.com/jestjs/jest) | 29.7.0 | [MIT](licenses/jest-worker@29.7.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [jimp-compact](https://github.com/nuxt-community/jimp-compact) | 0.16.1 | [MIT](licenses/jimp-compact@0.16.1.txt) |  |  |
| [jiti](https://github.com/unjs/jiti) | 2.7.0 | [MIT](licenses/jiti@2.7.0.txt) | Copyright (c) Pooya Parsa <pooya@pi0.io> |  |
| [js-tokens](https://github.com/lydell/js-tokens) | 4.0.0 | [MIT](licenses/js-tokens@4.0.0.txt) | Copyright (c) 2014, 2015, 2016, 2017, 2018 Simon Lydell |  |
| [js-yaml](https://github.com/nodeca/js-yaml) | 4.3.2 | [MIT](licenses/js-yaml@4.3.2.txt) | Copyright (C) 2011-2015 by Vitaly Puzrin |  |
| [jsc-safe-url](https://github.com/robhogan/jsc-safe-url) | 0.2.4 | [0BSD](licenses/jsc-safe-url@0.2.4.txt) | Rob Hogan |  |
| [jsesc](https://github.com/mathiasbynens/jsesc) | 3.1.0 | [MIT](licenses/jsesc@3.1.0.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [json-schema-traverse](https://github.com/epoberezkin/json-schema-traverse) | 1.0.0 | [MIT](licenses/json-schema-traverse@1.0.0.txt) | Copyright (c) 2017 Evgeny Poberezkin |  |
| [json-stable-stringify](https://github.com/ljharb/json-stable-stringify) | 1.3.0 | [MIT](licenses/json-stable-stringify@1.3.0.txt) | Copyright (c) 2013 contributors |  |
| [json5](https://github.com/json5/json5) | 2.2.3 | [MIT](licenses/json5@2.2.3.txt) | Copyright (c) 2012-2018 Aseem Kishore, and [others] |  |
| [jsonfile](https://github.com/jprichardson/node-jsonfile) | 6.2.1 | [MIT](licenses/jsonfile@6.2.1.txt) | Copyright (c) 2012-2015, JP Richardson <jprichardson@gmail.com> |  |
| [jsonify](https://github.com/ljharb/jsonify) | 0.0.1 | [Public Domain](licenses/jsonify@0.0.1.txt) | Douglas Crockford |  |
| [jszip](https://github.com/Stuk/jszip) | 3.10.1 | [(MIT OR GPL-3.0-or-later)](licenses/jszip@3.10.1.txt) | Copyright (c) 2009-2016 Stuart Knightley, David Duponchel, Franz Buchinger, António Afonso; Copyright (C) 2007 Free Software Foundation, Inc. <http://fsf.org/>; copyright on the Program, and are irrevocable provided the stated | direct |
| [klaw-sync](https://github.com/manidlou/node-klaw-sync) | 6.0.0 | [MIT](licenses/klaw-sync@6.0.0.txt) | Copyright (c) 2017 Mani Maghsoudlou |  |
| [kleur](https://github.com/lukeed/kleur) | 3.0.3 | [MIT](licenses/kleur@3.0.3.txt) | Copyright (c) Luke Edwards <luke.edwards05@gmail.com> (lukeed.com) |  |
| [lan-network](https://github.com/kitten/lan-network) | 0.2.1 | [MIT](licenses/lan-network@0.2.1.txt) | Copyright (c) Phil Pluckthun, |  |
| [leven](https://github.com/sindresorhus/leven) | 3.1.0 | [MIT](licenses/leven@3.1.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [lie](https://github.com/calvinmetcalf/lie) | 3.3.0 | [MIT](licenses/lie@3.3.0.txt) | Copyright (c) 2014-2018 Calvin Metcalf, Jordan Harband |  |
| [lightningcss](https://github.com/parcel-bundler/lightningcss) | 1.33.0 | [MPL-2.0](licenses/lightningcss@1.33.0.txt) | (c) under Patent Claims infringed by Covered Software in the absence of |  |
| [lodash.debounce](https://github.com/lodash/lodash) | 4.0.8 | [MIT](licenses/lodash.debounce@4.0.8.txt) | Copyright jQuery Foundation and other contributors <https://jquery.org/>; Copyright and related rights for sample code are waived via CC0. Sample |  |
| [lodash.throttle](https://github.com/lodash/lodash) | 4.1.1 | [MIT](licenses/lodash.throttle@4.1.1.txt) | Copyright jQuery Foundation and other contributors <https://jquery.org/>; Copyright and related rights for sample code are waived via CC0. Sample |  |
| [log-symbols](https://github.com/sindresorhus/log-symbols) | 2.2.0 | [MIT](licenses/log-symbols@2.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [loglevel](https://github.com/pimterry/loglevel) | 1.9.2 | [MIT](licenses/loglevel@1.9.2.txt) | Copyright (c) 2013 Tim Perry |  |
| [loose-envify](https://github.com/zertosh/loose-envify) | 1.4.0 | [MIT](licenses/loose-envify@1.4.0.txt) | Copyright (c) 2015 Andres Suarez <zertosh@gmail.com> |  |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 5.1.1 | [ISC](licenses/lru-cache@5.1.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 10.4.3 | [ISC](licenses/lru-cache@10.4.3.txt) | Copyright (c) 2010-2023 Isaac Z. Schlueter and Contributors |  |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 11.5.0 | [BlueOak-1.0.0](licenses/lru-cache@11.5.0.txt) | Isaac Z. Schlueter |  |
| [lucide-react-native](https://github.com/lucide-icons/lucide) | 1.16.0 | [ISC](licenses/lucide-react-native@1.16.0.txt) | Copyright (c) 2026 Lucide Icons and Contributors; Copyright (c) 2013-present Cole Bemis | direct |
| [makeerror](https://github.com/daaku/nodejs-makeerror) | 1.0.12 | [BSD-3-Clause](licenses/makeerror@1.0.12.txt) | Copyright (c) 2014, Naitik Shah. All rights reserved |  |
| [math-intrinsics](https://github.com/es-shims/math-intrinsics) | 1.1.0 | [MIT](licenses/math-intrinsics@1.1.0.txt) | Copyright (c) 2024 ECMAScript Shims |  |
| [mdn-data](https://github.com/mdn/data) | 2.0.14 | [CC0-1.0](licenses/mdn-data@2.0.14.txt) | Copyright and Related Rights in the Work and the meaning and intended legal; Copyright and Related Rights in the Work or (ii) assert any associated claims |  |
| [memoize-one](https://github.com/alexreardon/memoize-one) | 5.2.1 | [MIT](licenses/memoize-one@5.2.1.txt) | Copyright (c) 2019 Alexander Reardon |  |
| [memoize-one](https://github.com/alexreardon/memoize-one) | 6.0.0 | [MIT](licenses/memoize-one@6.0.0.txt) | Copyright (c) 2019 Alexander Reardon |  |
| [merge-options](https://github.com/schnittstabil/merge-options) | 3.0.4 | [MIT](licenses/merge-options@3.0.4.txt) | Copyright (c) Michael Mayer <michael@schnittstabil.de> |  |
| [merge-stream](https://github.com/grncdr/merge-stream) | 2.0.0 | [MIT](licenses/merge-stream@2.0.0.txt) | Copyright (c) Stephen Sugden <me@stephensugden.com> (stephensugden.com) |  |
| [metro](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-babel-transformer](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-babel-transformer@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-cache](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-cache@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-cache-key](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-cache-key@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-config](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-config@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-core](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-core@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-file-map](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-file-map@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-minify-terser](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-minify-terser@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-resolver](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-resolver@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-runtime](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-runtime@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-source-map](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-source-map@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-symbolicate](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-symbolicate@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-transform-plugins](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-transform-plugins@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [metro-transform-worker](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/metro-transform-worker@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [micromatch](https://github.com/micromatch/micromatch) | 4.0.8 | [MIT](licenses/micromatch@4.0.8.txt) | Copyright (c) 2014-present, Jon Schlinkert |  |
| [mime](https://github.com/broofa/node-mime) | 1.6.0 | [MIT](licenses/mime@1.6.0.txt) | Copyright (c) 2010 Benjamin Thomas, Robert Kieffer |  |
| [mime](https://github.com/broofa/mime) | 4.1.0 | [MIT](licenses/mime@4.1.0.txt) | Copyright (c) 2023 Robert Kieffer |  |
| [mime-db](https://github.com/jshttp/mime-db) | 1.52.0 | [MIT](licenses/mime-db@1.52.0.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015-2022 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [mime-db](https://github.com/jshttp/mime-db) | 1.54.0 | [MIT](licenses/mime-db@1.54.0.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015-2022 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [mime-types](https://github.com/jshttp/mime-types) | 2.1.35 | [MIT](licenses/mime-types@2.1.35.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [mime-types](https://github.com/jshttp/mime-types) | 3.0.2 | [MIT](licenses/mime-types@3.0.2.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [mimic-fn](https://github.com/sindresorhus/mimic-fn) | 1.2.0 | [MIT](licenses/mimic-fn@1.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [minimatch](https://github.com/isaacs/minimatch) | 10.2.5 | [BlueOak-1.0.0](licenses/minimatch@10.2.5.txt) | Isaac Z. Schlueter (http://blog.izs.me) |  |
| [minimist](https://github.com/minimistjs/minimist) | 1.2.8 | [MIT](licenses/minimist@1.2.8.txt) | James Halliday |  |
| [minipass](https://github.com/isaacs/minipass) | 7.1.3 | [BlueOak-1.0.0](licenses/minipass@7.1.3.txt) | Isaac Z. Schlueter (http://blog.izs.me/) |  |
| [minizlib](https://github.com/isaacs/minizlib) | 3.1.0 | [MIT](licenses/minizlib@3.1.0.txt) | Copyright (c) 2017-2023 Isaac Z. Schlueter and Contributors; Copyright (c) 2017-2023 Node.js contributors. All rights reserved; Copyright (c) 2017-2023 Joyent, Inc. and other Node contributors. All rights reserved |  |
| [mkdirp-classic](https://github.com/mafintosh/mkdirp-classic) | 0.5.3 | [MIT](licenses/mkdirp-classic@0.5.3.txt) | Copyright (c) 2020 James Halliday (mail@substack.net) and Mathias Buus |  |
| [ms](https://github.com/zeit/ms) | 2.0.0 | [MIT](licenses/ms@2.0.0.txt) | Copyright (c) 2016 Zeit, Inc |  |
| [ms](https://github.com/vercel/ms) | 2.1.3 | [MIT](licenses/ms@2.1.3.txt) | Copyright (c) 2020 Vercel, Inc |  |
| [multitars](https://github.com/expo/multitars) | 1.0.2 | [MIT](licenses/multitars@1.0.2.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo), |  |
| [nan](https://github.com/nodejs/nan) | 2.27.0 | [MIT](licenses/nan@2.27.0.txt) | Copyright (c) 2018 [NAN contributors](<https://github.com/nodejs/nan#wg-members--collaborators>) |  |
| [nanoid](https://github.com/ai/nanoid) | 3.3.20 | [MIT](licenses/nanoid@3.3.20.txt) | Copyright 2017 Andrey Sitnik <andrey@sitnik.ru> |  |
| [napi-build-utils](https://github.com/inspiredware/napi-build-utils) | 2.0.0 | [MIT](licenses/napi-build-utils@2.0.0.txt) | Copyright (c) 2018 inspiredware |  |
| [negotiator](https://github.com/jshttp/negotiator) | 0.6.3 | [MIT](licenses/negotiator@0.6.3.txt) | Copyright (c) 2012-2014 Federico Romero; Copyright (c) 2012-2014 Isaac Z. Schlueter; Copyright (c) 2014-2015 Douglas Christopher Wilson |  |
| [negotiator](https://github.com/jshttp/negotiator) | 0.6.4 | [MIT](licenses/negotiator@0.6.4.txt) | Copyright (c) 2012-2014 Federico Romero; Copyright (c) 2012-2014 Isaac Z. Schlueter; Copyright (c) 2014-2015 Douglas Christopher Wilson |  |
| [negotiator](https://github.com/jshttp/negotiator) | 1.0.0 | [MIT](licenses/negotiator@1.0.0.txt) | Copyright (c) 2012-2014 Federico Romero; Copyright (c) 2012-2014 Isaac Z. Schlueter; Copyright (c) 2014-2015 Douglas Christopher Wilson |  |
| [nitro-core](https://github.com/margelo/nitro) | 0.37.2 | [MIT](licenses/nitro-core@0.37.2.txt) | Copyright (c) 2024 Marc Rousavy |  |
| [node-abi](https://github.com/electron/node-abi) | 3.92.0 | [MIT](licenses/node-abi@3.92.0.txt) | Copyright (c) 2016 Lukas Geiger |  |
| [node-fetch](https://github.com/bitinn/node-fetch) | 2.7.0 | [MIT](licenses/node-fetch@2.7.0.txt) | Copyright (c) 2016 David Frank |  |
| [node-forge](https://github.com/digitalbazaar/forge) | 1.4.0 | [(BSD-3-Clause OR GPL-2.0)](licenses/node-forge@1.4.0.txt) | Copyright (c) 2010, Digital Bazaar, Inc; Copyright (C) 1989, 1991 Free Software Foundation, Inc |  |
| [node-gyp](https://github.com/nodejs/node-gyp) | 12.3.0 | [MIT](licenses/node-gyp@12.3.0.txt) | Copyright (c) 2020 Node.js contributors. All rights reserved; Copyright (c) 2009 Google Inc. All rights reserved; copyright license to reproduce, prepare Derivative Works of, |  |
| [node-int64](https://github.com/broofa/node-int64) | 0.4.0 | [MIT](licenses/node-int64@0.4.0.txt) | Copyright (c) 2014 Robert Kieffer |  |
| [node-releases](https://github.com/chicoxyzzy/node-releases) | 2.0.54 | [MIT](licenses/node-releases@2.0.54.txt) | Copyright (c) 2017 Sergey Rubanov (https://github.com/chicoxyzzy) |  |
| [nopt](https://github.com/npm/nopt) | 9.0.0 | [ISC](licenses/nopt@9.0.0.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [noxcturnal](https://github.com/expo/noxcturnal) | 0.1.9 | [MIT](licenses/noxcturnal@0.1.9.txt) | Copyright (c) Meta Platforms, Inc. and affiliates; Copyright (c) 2026-present VoidZero Inc. & Contributors; Copyright (c) 2023 Boshen |  |
| [npm-package-arg](https://github.com/npm/npm-package-arg) | 11.0.3 | [ISC](licenses/npm-package-arg@11.0.3.txt) | Copyright (c) npm, Inc |  |
| [nth-check](https://github.com/fb55/nth-check) | 2.1.1 | [BSD-2-Clause](licenses/nth-check@2.1.1.txt) | Copyright (c) Felix Böhm |  |
| [nullthrows](https://github.com/zertosh/nullthrows) | 1.1.1 | [MIT](licenses/nullthrows@1.1.1.txt) | Copyright (c) 2016 Andres Suarez |  |
| [ob1](https://github.com/react/metro) | 0.87.1 | [MIT](licenses/ob1@0.87.1.txt) | Meta Platforms, Inc. and affiliates |  |
| [object-assign](https://github.com/sindresorhus/object-assign) | 4.1.1 | [MIT](licenses/object-assign@4.1.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [object-keys](https://github.com/ljharb/object-keys) | 1.1.1 | [MIT](licenses/object-keys@1.1.1.txt) | Copyright (C) 2013 Jordan Harband |  |
| [on-finished](https://github.com/jshttp/on-finished) | 2.3.0 | [MIT](licenses/on-finished@2.3.0.txt) | Copyright (c) 2013 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2014 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [on-finished](https://github.com/jshttp/on-finished) | 2.4.1 | [MIT](licenses/on-finished@2.4.1.txt) | Copyright (c) 2013 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2014 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [on-headers](https://github.com/jshttp/on-headers) | 1.1.0 | [MIT](licenses/on-headers@1.1.0.txt) | Copyright (c) 2014 Douglas Christopher Wilson |  |
| [onetime](https://github.com/sindresorhus/onetime) | 2.0.1 | [MIT](licenses/onetime@2.0.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [open](https://github.com/sindresorhus/open) | 7.4.2 | [MIT](licenses/open@7.4.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [open](https://github.com/sindresorhus/open) | 8.4.2 | [MIT](licenses/open@8.4.2.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [opensheetmusicdisplay](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay) | 1.9.9 | [BSD-3-Clause](licenses/opensheetmusicdisplay@1.9.9.txt) | Copyright 2019 PhonicScore | direct |
| [ora](https://github.com/sindresorhus/ora) | 3.4.0 | [MIT](licenses/ora@3.4.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [oxc-parser](https://github.com/oxc-project/oxc) | 0.141.0 | [MIT](licenses/oxc-parser@0.141.0.txt) | Copyright (c) 2024-present VoidZero Inc. & Contributors; Copyright (c) 2023 Boshen |  |
| [oxc-transform](https://github.com/oxc-project/oxc) | 0.141.0 | [MIT](licenses/oxc-transform@0.141.0.txt) | Copyright (c) 2024-present VoidZero Inc. & Contributors; Copyright (c) 2023 Boshen |  |
| [pako](https://github.com/nodeca/pako) | 1.0.11 | [(MIT AND Zlib)](licenses/pako@1.0.11.txt) | Copyright (C) 2014-2017 by Vitaly Puzrin and Andrei Tuputcyn |  |
| [parse-png](https://github.com/kevva/parse-png) | 2.1.0 | [MIT](licenses/parse-png@2.1.0.txt) | Copyright (c) Kevin Mårtensson <kevinmartensson@gmail.com> (github.com/kevva) |  |
| [parseurl](https://github.com/pillarjs/parseurl) | 1.3.3 | [MIT](licenses/parseurl@1.3.3.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2014-2017 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [patch-package](https://github.com/ds300/patch-package) | 8.0.1 | [MIT](licenses/patch-package@8.0.1.txt) | Copyright (c) 2017-Present David Sheldrick | direct |
| [path-expression-matcher](https://github.com/NaturalIntelligence/path-expression-matcher) | 1.5.0 | [MIT](licenses/path-expression-matcher@1.5.0.txt) | Copyright (c) 2024 |  |
| [path-key](https://github.com/sindresorhus/path-key) | 3.1.1 | [MIT](licenses/path-key@3.1.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [path-parse](https://github.com/jbgutierrez/path-parse) | 1.0.7 | [MIT](licenses/path-parse@1.0.7.txt) | Copyright (c) 2015 Javier Blanco |  |
| [path-scurry](https://github.com/isaacs/path-scurry) | 2.0.2 | [BlueOak-1.0.0](licenses/path-scurry@2.0.2.txt) | Isaac Z. Schlueter (https://blog.izs.me) |  |
| [picocolors](https://github.com/alexeyraspopov/picocolors) | 1.1.1 | [ISC](licenses/picocolors@1.1.1.txt) | Copyright (c) 2021-2024 Oleksii Raspopov, Kostiantyn Denysov, Anton Verinov |  |
| [picomatch](https://github.com/micromatch/picomatch) | 2.3.2 | [MIT](licenses/picomatch@2.3.2.txt) | Copyright (c) 2017-present, Jon Schlinkert |  |
| [picomatch](https://github.com/micromatch/picomatch) | 4.0.4 | [MIT](licenses/picomatch@4.0.4.txt) | Copyright (c) 2017-present, Jon Schlinkert |  |
| [picomatch](https://github.com/micromatch/picomatch) | 4.0.7 | [MIT](licenses/picomatch@4.0.7.txt) | Copyright (c) 2017-present, Jon Schlinkert |  |
| [plist](https://github.com/TooTallNate/node-plist) | 3.1.1 | [MIT](licenses/plist@3.1.1.txt) | Copyright (c) 2010-2017 Nathan Rajlich <nathan@tootallnate.net> |  |
| [pngjs](https://github.com/lukeapage/pngjs2) | 3.4.0 | [MIT](licenses/pngjs@3.4.0.txt) |  |  |
| [postcss](https://github.com/postcss/postcss) | 8.5.31 | [MIT](licenses/postcss@8.5.31.txt) | Copyright 2013 Andrey Sitnik <andrey@sitnik.es> |  |
| [postcss-value-parser](https://github.com/TrySound/postcss-value-parser) | 4.2.0 | [MIT](licenses/postcss-value-parser@4.2.0.txt) | Copyright (c) Bogdan Chadkin <trysound@yandex.ru> |  |
| [prebuild-install](https://github.com/prebuild/prebuild-install) | 7.1.3 | [MIT](licenses/prebuild-install@7.1.3.txt) | Copyright (c) 2015 Mathias Buus |  |
| [pretty-format](https://github.com/jestjs/jest) | 29.7.0 | [MIT](licenses/pretty-format@29.7.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [proc-log](https://github.com/npm/proc-log) | 4.2.0 | [ISC](licenses/proc-log@4.2.0.txt) | Copyright (c) GitHub, Inc |  |
| [proc-log](https://github.com/npm/proc-log) | 6.1.0 | [ISC](licenses/proc-log@6.1.0.txt) | Copyright (c) GitHub, Inc |  |
| [process-nextick-args](https://github.com/calvinmetcalf/process-nextick-args) | 2.0.1 | [MIT](licenses/process-nextick-args@2.0.1.txt) | Copyright (c) 2015 Calvin Metcalf |  |
| [progress](https://github.com/visionmedia/node-progress) | 2.0.3 | [MIT](licenses/progress@2.0.3.txt) | Copyright (c) 2017 TJ Holowaychuk <tj@vision-media.ca> |  |
| [promise](https://github.com/then/promise) | 7.3.1 | [MIT](licenses/promise@7.3.1.txt) | Copyright (c) 2014 Forbes Lindesay |  |
| [promise](https://github.com/then/promise) | 8.3.0 | [MIT](licenses/promise@8.3.0.txt) | Copyright (c) 2014 Forbes Lindesay |  |
| [prompts](https://github.com/terkelg/prompts) | 2.4.2 | [MIT](licenses/prompts@2.4.2.txt) | Copyright (c) 2018 Terkel Gjervig Nielsen |  |
| [punycode](https://github.com/mathiasbynens/punycode.js) | 2.3.1 | [MIT](licenses/punycode@2.3.1.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [quansync](https://github.com/quansync-dev/quansync) | 1.0.0 | [MIT](licenses/quansync@1.0.0.txt) | Copyright (c) 2025-PRESENT Anthony Fu <https://github.com/antfu> and Kevin Deng <https://github.com/sxzz> |  |
| [range-parser](https://github.com/jshttp/range-parser) | 1.2.1 | [MIT](licenses/range-parser@1.2.1.txt) | Copyright (c) 2012-2014 TJ Holowaychuk <tj@vision-media.ca>; Copyright (c) 2015-2016 Douglas Christopher Wilson <doug@somethingdoug.com |  |
| [rc](https://github.com/dominictarr/rc) | 1.2.8 | [(BSD-2-Clause OR MIT OR Apache-2.0)](licenses/rc@1.2.8.txt) | Copyright (c) 2011 Dominic Tarr; Copyright (c) 2013, Dominic Tarr |  |
| [react](https://github.com/react/react) | 19.3.0 | [MIT](licenses/react@19.3.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates | direct |
| [react-devtools-core](https://github.com/facebook/react) | 6.1.5 | [MIT](licenses/react-devtools-core@6.1.5.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [react-dom](https://github.com/react/react) | 19.3.0 | [MIT](licenses/react-dom@19.3.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates | direct |
| [react-is](https://github.com/facebook/react) | 18.3.1 | [MIT](licenses/react-is@18.3.1.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [react-native](https://github.com/react/react-native) | 0.88.0 | [MIT](licenses/react-native@0.88.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates | direct, iOS |
| [react-native-gesture-handler](https://github.com/software-mansion/react-native-gesture-handler) | 3.3.0 | [MIT](licenses/react-native-gesture-handler@3.3.0.txt) | Copyright (c) 2016 Software Mansion <swmansion.com> | direct, iOS |
| [react-native-is-edge-to-edge](https://github.com/zoontek/react-native-edge-to-edge) | 1.3.1 | [MIT](licenses/react-native-is-edge-to-edge@1.3.1.txt) | Copyright (c) 2024 Mathieu Acthernoene |  |
| [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv) | 4.3.2 | [MIT](licenses/react-native-mmkv@4.3.2.txt) | Marc Rousavy (https://github.com/mrousavy) | direct, iOS |
| [react-native-nitro-modules](https://github.com/margelo/nitro) | 0.37.2 | [MIT](licenses/react-native-nitro-modules@0.37.2.txt) | Copyright (c) 2024 Marc Rousavy | direct, iOS |
| [react-native-purchases](https://github.com/revenuecat/react-native-purchases) | 10.9.0 | [MIT](licenses/react-native-purchases@10.9.0.txt) | Copyright (c) 2023 RevenueCat | direct, iOS |
| [react-native-purchases-ui](https://github.com/revenuecat/react-native-purchases) | 10.9.0 | [MIT](licenses/react-native-purchases-ui@10.9.0.txt) | Copyright (c) 2023 RevenueCat | direct, iOS |
| [react-native-reanimated](https://github.com/software-mansion/react-native-reanimated) | 4.7.1 | [MIT](licenses/react-native-reanimated@4.7.1.txt) | Copyright (c) 2016 Software Mansion <swmansion.com> | direct, iOS |
| [react-native-safe-area-context](https://github.com/appandflow/react-native-safe-area-context) | 5.10.1 | [MIT](licenses/react-native-safe-area-context@5.10.1.txt) | Copyright (c) 2019 Th3rd Wave | direct, iOS |
| [react-native-skia-android](https://github.com/wcandillon/react-native-skia-binaries) | 154.0.0 | [MIT](licenses/react-native-skia-android@154.0.0.txt) |  |  |
| [react-native-skia-apple-ios](https://github.com/wcandillon/react-native-skia-binaries) | 154.0.0 | [MIT](licenses/react-native-skia-apple-ios@154.0.0.txt) |  |  |
| [react-native-skia-apple-macos](https://github.com/wcandillon/react-native-skia-binaries) | 154.0.0 | [MIT](licenses/react-native-skia-apple-macos@154.0.0.txt) |  |  |
| [react-native-skia-apple-tvos](https://github.com/wcandillon/react-native-skia-binaries) | 154.0.0 | [MIT](licenses/react-native-skia-apple-tvos@154.0.0.txt) |  |  |
| [react-native-svg](https://github.com/software-mansion/react-native-svg) | 15.16.0 | [MIT](licenses/react-native-svg@15.16.0.txt) | Copyright (c) [2015-2016] [Horcrux] | direct, iOS |
| [react-native-url-polyfill](https://github.com/charpeni/react-native-url-polyfill) | 3.0.0 | [MIT](licenses/react-native-url-polyfill@3.0.0.txt) | Copyright (c) 2019 Nicolas Charpentier | direct |
| [react-native-web](https://github.com/necolas/react-native-web) | 0.21.4 | [MIT](licenses/react-native-web@0.21.4.txt) | Copyright (c) Nicolas Gallagher; Copyright (c) Meta Platforms, Inc. and affiliates | direct |
| [react-native-webview](https://github.com/react-native-webview/react-native-webview) | 14.0.1 | [MIT](licenses/react-native-webview@14.0.1.txt) | Copyright (c) 2015-present, Facebook, Inc | direct, iOS |
| [react-native-worklets](https://github.com/software-mansion/react-native-reanimated) | 0.13.0 | [MIT](licenses/react-native-worklets@0.13.0.txt) | Copyright (c) 2024 nobody | direct, iOS |
| [react-reconciler](https://github.com/facebook/react) | 0.31.0 | [MIT](licenses/react-reconciler@0.31.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [react-refresh](https://github.com/facebook/react) | 0.14.2 | [MIT](licenses/react-refresh@0.14.2.txt) | Copyright (c) Facebook, Inc. and its affiliates |  |
| [readable-stream](https://github.com/isaacs/readable-stream) | 1.0.34 | [MIT](licenses/readable-stream@1.0.34.txt) | Copyright Joyent, Inc. and other Node contributors. All rights reserved |  |
| [readable-stream](https://github.com/nodejs/readable-stream) | 2.3.8 | [MIT](licenses/readable-stream@2.3.8.txt) | Copyright Node.js contributors. All rights reserved; Copyright Joyent, Inc. and other Node contributors. All rights reserved |  |
| [readable-stream](https://github.com/nodejs/readable-stream) | 3.6.2 | [MIT](licenses/readable-stream@3.6.2.txt) | Copyright Node.js contributors. All rights reserved; Copyright Joyent, Inc. and other Node contributors. All rights reserved |  |
| [regenerate](https://github.com/mathiasbynens/regenerate) | 1.4.2 | [MIT](licenses/regenerate@1.4.2.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [regenerate-unicode-properties](https://github.com/mathiasbynens/regenerate-unicode-properties) | 10.2.2 | [MIT](licenses/regenerate-unicode-properties@10.2.2.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [regenerator-runtime](https://github.com/facebook/regenerator/tree/main/packages/runtime) | 0.13.11 | [MIT](licenses/regenerator-runtime@0.13.11.txt) | Copyright (c) 2014-present, Facebook, Inc |  |
| [regexpu-core](https://github.com/mathiasbynens/regexpu-core) | 6.4.0 | [MIT](licenses/regexpu-core@6.4.0.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [regjsgen](https://github.com/bnjmnt4n/regjsgen) | 0.8.0 | [MIT](licenses/regjsgen@0.8.0.txt) | Copyright 2014-2020 Benjamin Tan <https://ofcr.se/> |  |
| [regjsparser](https://github.com/jviereck/regjsparser) | 0.13.2 | [BSD-2-Clause](licenses/regjsparser@0.13.2.txt) | Copyright (c) Julian Viereck and Contributors, All Rights Reserved |  |
| [require-directory](https://github.com/troygoode/node-require-directory) | 2.1.1 | [MIT](licenses/require-directory@2.1.1.txt) | Copyright (c) 2011 Troy Goode <troygoode@gmail.com> |  |
| [require-from-string](https://github.com/floatdrop/require-from-string) | 2.0.2 | [MIT](licenses/require-from-string@2.0.2.txt) | Copyright (c) Vsevolod Strukchinsky <floatdrop@gmail.com> (github.com/floatdrop) |  |
| [resolve](https://github.com/browserify/resolve) | 1.22.12 | [MIT](licenses/resolve@1.22.12.txt) | Copyright (c) 2012 James Halliday |  |
| [resolve-from](https://github.com/sindresorhus/resolve-from) | 5.0.0 | [MIT](licenses/resolve-from@5.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [resolve-workspace-root](https://github.com/byCedric/resolve-workspace-root) | 2.0.1 | [MIT](licenses/resolve-workspace-root@2.0.1.txt) | Copyright (c) 2024-present Cedric van Putten <me@cedric.dev> |  |
| [restore-cursor](https://github.com/sindresorhus/restore-cursor) | 2.0.0 | [MIT](licenses/restore-cursor@2.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [rtl-detect](https://github.com/shadiabuhilal/rtl-detect) | 1.1.2 | [BSD-3-Clause](licenses/rtl-detect@1.1.2.txt) | Copyright 2015 Yahoo Inc |  |
| [safe-buffer](https://github.com/feross/safe-buffer) | 5.1.2 | [MIT](licenses/safe-buffer@5.1.2.txt) | Copyright (c) Feross Aboukhadijeh |  |
| [safe-buffer](https://github.com/feross/safe-buffer) | 5.2.1 | [MIT](licenses/safe-buffer@5.2.1.txt) | Copyright (c) Feross Aboukhadijeh |  |
| [sandbox-cli-detector](https://github.com/davidmokos/sandbox-cli-detector) | 0.2.0 | [MIT](licenses/sandbox-cli-detector@0.2.0.txt) | Copyright (c) 2026 David Mokos |  |
| [sax](https://github.com/isaacs/sax-js) | 1.6.0 | [BlueOak-1.0.0](licenses/sax@1.6.0.txt) | Isaac Z. Schlueter (http://blog.izs.me/) |  |
| [scheduler](https://github.com/facebook/react) | 0.25.0 | [MIT](licenses/scheduler@0.25.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [scheduler](https://github.com/react/react) | 0.28.0 | [MIT](licenses/scheduler@0.28.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [schema-utils](https://github.com/webpack/schema-utils) | 4.5.0 | [MIT](licenses/schema-utils@4.5.0.txt) | Copyright JS Foundation and other contributors |  |
| [semver](https://github.com/npm/node-semver) | 6.3.1 | [ISC](licenses/semver@6.3.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [semver](https://github.com/npm/node-semver) | 7.8.1 | [ISC](licenses/semver@7.8.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [send](https://github.com/pillarjs/send) | 0.19.2 | [MIT](licenses/send@0.19.2.txt) | Copyright (c) 2012 TJ Holowaychuk; Copyright (c) 2014-2022 Douglas Christopher Wilson |  |
| [serialize-error](https://github.com/sindresorhus/serialize-error) | 2.1.0 | [MIT](licenses/serialize-error@2.1.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [serve-static](https://github.com/expressjs/serve-static) | 1.16.3 | [MIT](licenses/serve-static@1.16.3.txt) | Copyright (c) 2010 Sencha Inc; Copyright (c) 2011 LearnBoost; Copyright (c) 2011 TJ Holowaychuk |  |
| [set-function-length](https://github.com/ljharb/set-function-length) | 1.2.2 | [MIT](licenses/set-function-length@1.2.2.txt) | Copyright (c) Jordan Harband and contributors |  |
| [setimmediate](https://github.com/YuzuJS/setImmediate) | 1.0.5 | [MIT](licenses/setimmediate@1.0.5.txt) | Copyright (c) 2012 Barnesandnoble.com, llc, Donavon West, and Domenic Denicola |  |
| [setprototypeof](https://github.com/wesleytodd/setprototypeof) | 1.2.0 | [ISC](licenses/setprototypeof@1.2.0.txt) | Copyright (c) 2015, Wes Todd |  |
| [sf-symbols-typescript](https://github.com/nandorojo/typescript-sf-symbols) | 2.2.0 | [MIT](licenses/sf-symbols-typescript@2.2.0.txt) | Copyright (c) 2023 Fernando Rojo |  |
| [shebang-command](https://github.com/kevva/shebang-command) | 2.0.0 | [MIT](licenses/shebang-command@2.0.0.txt) | Copyright (c) Kevin Mårtensson <kevinmartensson@gmail.com> (github.com/kevva) |  |
| [shebang-regex](https://github.com/sindresorhus/shebang-regex) | 3.0.0 | [MIT](licenses/shebang-regex@3.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [shell-quote](http://github.com/ljharb/shell-quote) | 1.8.4 | [MIT](licenses/shell-quote@1.8.4.txt) | Copyright (c) 2013 James Halliday (mail@substack.net) |  |
| [signal-exit](https://github.com/tapjs/signal-exit) | 3.0.7 | [ISC](licenses/signal-exit@3.0.7.txt) | Copyright (c) 2015, Contributors |  |
| [simple-concat](https://github.com/feross/simple-concat) | 1.0.1 | [MIT](licenses/simple-concat@1.0.1.txt) | Copyright (c) Feross Aboukhadijeh |  |
| [simple-get](https://github.com/feross/simple-get) | 4.0.1 | [MIT](licenses/simple-get@4.0.1.txt) | Copyright (c) Feross Aboukhadijeh |  |
| [simple-plist](https://github.com/wollardj/simple-plist) | 1.3.1 | [MIT](licenses/simple-plist@1.3.1.txt) | Copyright (c) 2013 Joe Wollard |  |
| [sisteransi](https://github.com/terkelg/sisteransi) | 1.0.5 | [MIT](licenses/sisteransi@1.0.5.txt) | Copyright (c) 2018 Terkel Gjervig Nielsen |  |
| [slash](https://github.com/sindresorhus/slash) | 2.0.0 | [MIT](licenses/slash@2.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [slugify](https://github.com/simov/slugify) | 1.6.9 | [MIT](licenses/slugify@1.6.9.txt) | Copyright (c) Simeon Velichkov <simeonvelichkov@gmail.com> |  |
| [source-map](http://github.com/mozilla/source-map) | 0.5.7 | [BSD-3-Clause](licenses/source-map@0.5.7.txt) | Copyright (c) 2009-2011, Mozilla Foundation and contributors |  |
| [source-map](http://github.com/mozilla/source-map) | 0.6.1 | [BSD-3-Clause](licenses/source-map@0.6.1.txt) | Copyright (c) 2009-2011, Mozilla Foundation and contributors |  |
| [source-map-js](https://github.com/7rulnik/source-map-js) | 1.2.2 | [BSD-3-Clause](licenses/source-map-js@1.2.2.txt) | Copyright (c) 2009-2011, Mozilla Foundation and contributors |  |
| [source-map-support](https://github.com/evanw/node-source-map-support) | 0.5.21 | [MIT](licenses/source-map-support@0.5.21.txt) | Copyright (c) 2014 Evan Wallace |  |
| [stackframe](https://github.com/stacktracejs/stackframe) | 1.3.4 | [MIT](licenses/stackframe@1.3.4.txt) | Copyright (c) 2017 Eric Wendelin and other contributors |  |
| [stacktrace-parser](https://github.com/errwischt/stacktrace-parser) | 0.1.11 | [MIT](licenses/stacktrace-parser@0.1.11.txt) | Copyright (c) 2014-2019 Georg Tavonius |  |
| [statuses](https://github.com/jshttp/statuses) | 1.5.0 | [MIT](licenses/statuses@1.5.0.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2016 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [statuses](https://github.com/jshttp/statuses) | 2.0.2 | [MIT](licenses/statuses@2.0.2.txt) | Copyright (c) 2014 Jonathan Ong <me@jongleberry.com>; Copyright (c) 2016 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [stream-buffers](https://github.com/samcday/node-stream-buffer) | 2.2.0 | [Unlicense](licenses/stream-buffers@2.2.0.txt) | Sam Day |  |
| [string_decoder](https://github.com/rvagg/string_decoder) | 0.10.31 | [MIT](licenses/string_decoder@0.10.31.txt) | Copyright Joyent, Inc. and other Node contributors |  |
| [string_decoder](https://github.com/nodejs/string_decoder) | 1.1.1 | [MIT](licenses/string_decoder@1.1.1.txt) | Copyright Node.js contributors. All rights reserved; Copyright Joyent, Inc. and other Node contributors. All rights reserved |  |
| [string-width](https://github.com/sindresorhus/string-width) | 4.2.3 | [MIT](licenses/string-width@4.2.3.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [strip-ansi](https://github.com/chalk/strip-ansi) | 5.2.0 | [MIT](licenses/strip-ansi@5.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [strip-ansi](https://github.com/chalk/strip-ansi) | 6.0.1 | [MIT](licenses/strip-ansi@6.0.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [strip-json-comments](https://github.com/sindresorhus/strip-json-comments) | 2.0.1 | [MIT](licenses/strip-json-comments@2.0.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [strnum](https://github.com/NaturalIntelligence/strnum) | 2.3.0 | [MIT](licenses/strnum@2.3.0.txt) | Copyright (c) 2021 Natural Intelligence |  |
| [structured-headers](https://github.com/evert/structured-header) | 0.4.1 | [MIT](licenses/structured-headers@0.4.1.txt) | Evert Pot |  |
| [styleq](https://github.com/necolas/styleq) | 0.1.3 | [MIT](licenses/styleq@0.1.3.txt) | Copyright (c) Nicolas Gallagher |  |
| [supports-color](https://github.com/chalk/supports-color) | 5.5.0 | [MIT](licenses/supports-color@5.5.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [supports-color](https://github.com/chalk/supports-color) | 7.2.0 | [MIT](licenses/supports-color@7.2.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [supports-color](https://github.com/chalk/supports-color) | 8.1.1 | [MIT](licenses/supports-color@8.1.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [supports-hyperlinks](https://github.com/jamestalmage/supports-hyperlinks) | 2.3.0 | [MIT](licenses/supports-hyperlinks@2.3.0.txt) | Copyright (c) James Talmage <james@talmage.io> (github.com/jamestalmage) |  |
| [supports-preserve-symlinks-flag](https://github.com/inspect-js/node-supports-preserve-symlinks-flag) | 1.0.0 | [MIT](licenses/supports-preserve-symlinks-flag@1.0.0.txt) | Copyright (c) 2022 Inspect JS |  |
| [tagged-tag](https://github.com/sindresorhus/tagged-tag) | 1.0.0 | [MIT](licenses/tagged-tag@1.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [tar](https://github.com/isaacs/node-tar) | 7.5.15 | [BlueOak-1.0.0](licenses/tar@7.5.15.txt) | Isaac Z. Schlueter |  |
| [tar-fs](https://github.com/mafintosh/tar-fs) | 2.1.4 | [MIT](licenses/tar-fs@2.1.4.txt) | Copyright (c) 2014 Mathias Buus |  |
| [tar-stream](https://github.com/mafintosh/tar-stream) | 2.2.0 | [MIT](licenses/tar-stream@2.2.0.txt) | Copyright (c) 2014 Mathias Buus |  |
| [terminal-link](https://github.com/sindresorhus/terminal-link) | 2.1.1 | [MIT](licenses/terminal-link@2.1.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [terser](https://github.com/terser/terser) | 5.48.0 | [BSD-2-Clause](licenses/terser@5.48.0.txt) | Copyright 2012-2018 (c) Mihai Bazon <mihai.bazon@gmail.com> |  |
| [throat](https://github.com/ForbesLindesay/throat) | 5.0.0 | [MIT](licenses/throat@5.0.0.txt) | Copyright (c) 2013 Forbes Lindesay |  |
| [through2](https://github.com/rvagg/through2) | 0.6.5 | [MIT](licenses/through2@0.6.5.txt) | Copyright 2013, Rod Vagg (the "Original Author") |  |
| [tinyglobby](https://github.com/SuperchupuDev/tinyglobby) | 0.2.16 | [MIT](licenses/tinyglobby@0.2.16.txt) | Copyright (c) 2024 Madeline Gurriarán |  |
| [tmp](https://github.com/raszi/node-tmp) | 0.2.7 | [MIT](licenses/tmp@0.2.7.txt) | Copyright (c) 2014 KARASZI István |  |
| [tmpl](https://github.com/daaku/nodejs-tmpl) | 1.0.5 | [BSD-3-Clause](licenses/tmpl@1.0.5.txt) | Copyright (c) 2014, Naitik Shah. All rights reserved |  |
| [to-regex-range](https://github.com/micromatch/to-regex-range) | 5.0.1 | [MIT](licenses/to-regex-range@5.0.1.txt) | Copyright (c) 2015-present, Jon Schlinkert |  |
| [toidentifier](https://github.com/component/toidentifier) | 1.0.1 | [MIT](licenses/toidentifier@1.0.1.txt) | Copyright (c) 2016 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [toqr](https://github.com/kitten/toqr) | 0.1.1 | [MIT](licenses/toqr@0.1.1.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo), |  |
| [tr46](https://github.com/Sebmaster/tr46.js) | 0.0.3 | [MIT](licenses/tr46@0.0.3.txt) | Sebastian Mayr |  |
| [tslib](https://github.com/Microsoft/tslib) | 2.8.1 | [0BSD](licenses/tslib@2.8.1.txt) | Copyright (c) Microsoft Corporation |  |
| [tunnel-agent](https://github.com/mikeal/tunnel-agent) | 0.6.0 | [Apache-2.0](licenses/tunnel-agent@0.6.0.txt) | Mikeal Rogers (http://www.futurealoof.com) |  |
| [type-fest](https://github.com/sindresorhus/type-fest) | 0.7.1 | [(MIT OR CC0-1.0)](licenses/type-fest@0.7.1.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (sindresorhus.com) |  |
| [type-fest](https://github.com/sindresorhus/type-fest) | 0.21.3 | [(MIT OR CC0-1.0)](licenses/type-fest@0.21.3.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https:/sindresorhus.com) |  |
| [type-fest](https://github.com/sindresorhus/type-fest) | 5.9.0 | [(MIT OR CC0-1.0)](licenses/type-fest@5.9.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [typescript-collections](https://github.com/basarat/typescript-collections) | 1.3.3 | [MIT](licenses/typescript-collections@1.3.3.txt) | Copyright (c) 2010-2017 Tomasz Ciborski |  |
| [ua-parser-js](https://github.com/faisalman/ua-parser-js) | 0.7.41 | [MIT](licenses/ua-parser-js@0.7.41.txt) | Copyright (c) 2012-2025 Faisal Salman <<f@faisalman.com>> |  |
| [ua-parser-js](https://github.com/faisalman/ua-parser-js) | 1.0.41 | [MIT](licenses/ua-parser-js@1.0.41.txt) | Copyright (c) 2012-2025 Faisal Salman <<f@faisalman.com>> |  |
| [unconfig](https://github.com/antfu-collective/unconfig) | 7.5.0 | [MIT](licenses/unconfig@7.5.0.txt) | Copyright (c) 2021-PRESENT Anthony Fu <https://github.com/antfu> |  |
| [unconfig-core](https://github.com/antfu-collective/unconfig) | 7.5.0 | [MIT](licenses/unconfig-core@7.5.0.txt) | Copyright (c) 2021-PRESENT Anthony Fu <https://github.com/antfu> |  |
| [undici](https://github.com/nodejs/undici) | 6.25.0 | [MIT](licenses/undici@6.25.0.txt) | Copyright (c) 2020 Ethan Arrowood; Copyright (c) Matteo Collina and Undici contributors |  |
| [undici-types](https://github.com/nodejs/undici) | 7.24.6 | [MIT](licenses/undici-types@7.24.6.txt) | Copyright (c) Matteo Collina and Undici contributors |  |
| [unicode-canonical-property-names-ecmascript](https://github.com/mathiasbynens/unicode-canonical-property-names-ecmascript) | 2.0.1 | [MIT](licenses/unicode-canonical-property-names-ecmascript@2.0.1.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [unicode-match-property-ecmascript](https://github.com/mathiasbynens/unicode-match-property-ecmascript) | 2.0.0 | [MIT](licenses/unicode-match-property-ecmascript@2.0.0.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [unicode-match-property-value-ecmascript](https://github.com/mathiasbynens/unicode-match-property-value-ecmascript) | 2.2.1 | [MIT](licenses/unicode-match-property-value-ecmascript@2.2.1.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [unicode-property-aliases-ecmascript](https://github.com/mathiasbynens/unicode-property-aliases-ecmascript) | 2.2.0 | [MIT](licenses/unicode-property-aliases-ecmascript@2.2.0.txt) | Copyright Mathias Bynens <https://mathiasbynens.be/> |  |
| [universalify](https://github.com/RyanZim/universalify) | 2.0.1 | [MIT](licenses/universalify@2.0.1.txt) | Copyright (c) 2017, Ryan Zimmerman <opensrc@ryanzim.com> |  |
| [unpipe](https://github.com/stream-utils/unpipe) | 1.0.0 | [MIT](licenses/unpipe@1.0.0.txt) | Copyright (c) 2015 Douglas Christopher Wilson <doug@somethingdoug.com> |  |
| [update-browserslist-db](https://github.com/browserslist/update-db) | 1.3.2 | [MIT](licenses/update-browserslist-db@1.3.2.txt) | Copyright 2022 Andrey Sitnik <andrey@sitnik.es> and other contributors |  |
| [use-sync-external-store](https://github.com/facebook/react) | 1.5.0 | [MIT](licenses/use-sync-external-store@1.5.0.txt) | Copyright (c) Meta Platforms, Inc. and affiliates |  |
| [util-deprecate](https://github.com/TooTallNate/util-deprecate) | 1.0.2 | [MIT](licenses/util-deprecate@1.0.2.txt) | Copyright (c) 2014 Nathan Rajlich <nathan@tootallnate.net> |  |
| [utils-merge](https://github.com/jaredhanson/utils-merge) | 1.0.1 | [MIT](licenses/utils-merge@1.0.1.txt) | Copyright (c) 2013-2017 Jared Hanson |  |
| [validate-npm-package-name](https://github.com/npm/validate-npm-package-name) | 5.0.1 | [ISC](licenses/validate-npm-package-name@5.0.1.txt) | Copyright (c) 2015, npm, Inc |  |
| [vary](https://github.com/jshttp/vary) | 1.1.2 | [MIT](licenses/vary@1.1.2.txt) | Copyright (c) 2014-2017 Douglas Christopher Wilson |  |
| [verkit](https://github.com/sxzz/verkit) | 0.3.2 | [MIT](licenses/verkit@0.3.2.txt) | Copyright © 2026-PRESENT Kevin Deng (https://github.com/sxzz) |  |
| [vexflow](https://github.com/0xfe/vexflow) | 1.2.93 | [MIT](licenses/vexflow@1.2.93.txt) | Copyright (c) 2010 Mohit Muthanna Cheppudira |  |
| [vlq](https://github.com/Rich-Harris/vlq) | 1.0.1 | [MIT](licenses/vlq@1.0.1.txt) | Copyright (c) 2017 [these people](https://github.com/Rich-Harris/vlq/graphs/contributors) |  |
| [walker](https://github.com/daaku/nodejs-walker) | 1.0.8 | [Apache-2.0](licenses/walker@1.0.8.txt) | Copyright 2013 Naitik Shah |  |
| [wcwidth](https://github.com/timoxley/wcwidth) | 1.0.1 | [MIT](licenses/wcwidth@1.0.1.txt) | Copyright (C) 2012 by Jun Woong |  |
| [webidl-conversions](https://github.com/jsdom/webidl-conversions) | 3.0.1 | [BSD-2-Clause](licenses/webidl-conversions@3.0.1.txt) | Copyright (c) 2014, Domenic Denicola |  |
| [webidl-conversions](https://github.com/jsdom/webidl-conversions) | 5.0.0 | [BSD-2-Clause](licenses/webidl-conversions@5.0.0.txt) | Copyright (c) 2014, Domenic Denicola |  |
| [whatwg-fetch](https://github.com/github/fetch) | 3.6.20 | [MIT](licenses/whatwg-fetch@3.6.20.txt) | Copyright (c) 2014-2023 GitHub, Inc |  |
| [whatwg-url](https://github.com/jsdom/whatwg-url) | 5.0.0 | [MIT](licenses/whatwg-url@5.0.0.txt) | Copyright (c) 2015–2016 Sebastian Mayr |  |
| [whatwg-url-minimum](https://github.com/expo/whatwg-url-minimum) | 0.2.0 | [MIT](licenses/whatwg-url-minimum@0.2.0.txt) | Copyright (c) Phil Pluckthun,; Copyright (c) 650 Industries, Inc. (aka Expo),; Copyright (c) Sebastian Mayr |  |
| [whatwg-url-without-unicode](https://github.com/charpeni/whatwg-url) | 8.0.0-3 | [MIT](licenses/whatwg-url-without-unicode@8.0.0-3.txt) | Copyright (c) 2015–2016 Sebastian Mayr |  |
| [which](https://github.com/isaacs/node-which) | 2.0.2 | [ISC](licenses/which@2.0.2.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [which](https://github.com/npm/node-which) | 6.0.1 | [ISC](licenses/which@6.0.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [wrap-ansi](https://github.com/chalk/wrap-ansi) | 7.0.0 | [MIT](licenses/wrap-ansi@7.0.0.txt) | Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com) |  |
| [ws](https://github.com/websockets/ws) | 7.5.11 | [MIT](licenses/ws@7.5.11.txt) | Copyright (c) 2011 Einar Otto Stangvik <einaros@gmail.com> |  |
| [ws](https://github.com/websockets/ws) | 8.22.0 | [MIT](licenses/ws@8.22.0.txt) | Copyright (c) 2011 Einar Otto Stangvik <einaros@gmail.com>; Copyright (c) 2013 Arnout Kazemier and contributors; Copyright (c) 2016 Luigi Pinca and contributors |  |
| [xcode](https://github.com/apache/cordova-node-xcode) | 4.0.0 | [Apache-2.0](licenses/xcode@4.0.0.txt) | copyright license to reproduce, prepare Derivative Works of,; (c) You must retain, in the Source form of any Derivative Works; Copyright 2012-2020 The Apache Software Foundation |  |
| [xml-naming](https://github.com/NaturalIntelligence/xml-naming) | 0.1.0 | [MIT](licenses/xml-naming@0.1.0.txt) | Amit Gupta (https://solothought.com) |  |
| [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) | 0.6.0 | [MIT](licenses/xml2js@0.6.0.txt) | Copyright 2010, 2011, 2012, 2013. All rights reserved |  |
| [xmlbuilder](https://github.com/oozcitak/xmlbuilder-js) | 11.0.1 | [MIT](licenses/xmlbuilder@11.0.1.txt) | Copyright (c) 2013 Ozgur Ozcitak |  |
| [xmlbuilder](https://github.com/oozcitak/xmlbuilder-js) | 15.1.1 | [MIT](licenses/xmlbuilder@15.1.1.txt) | Copyright (c) 2013 Ozgur Ozcitak |  |
| [xtend](https://github.com/Raynos/xtend) | 4.0.2 | [MIT](licenses/xtend@4.0.2.txt) | Copyright (c) 2012-2014 Raynos |  |
| [y18n](https://github.com/yargs/y18n) | 5.0.8 | [ISC](licenses/y18n@5.0.8.txt) | Copyright (c) 2015, Contributors |  |
| [yallist](https://github.com/isaacs/yallist) | 3.1.1 | [ISC](licenses/yallist@3.1.1.txt) | Copyright (c) Isaac Z. Schlueter and Contributors |  |
| [yallist](https://github.com/isaacs/yallist) | 5.0.0 | [BlueOak-1.0.0](licenses/yallist@5.0.0.txt) | Isaac Z. Schlueter (http://blog.izs.me/) |  |
| [yaml](https://github.com/eemeli/yaml) | 2.9.0 | [ISC](licenses/yaml@2.9.0.txt) | Copyright Eemeli Aro <eemeli@gmail.com> |  |
| [yargs](https://github.com/yargs/yargs) | 17.7.2 | [MIT](licenses/yargs@17.7.2.txt) | Copyright 2010 James Halliday (mail@substack.net); Modified work Copyright 2014 Contributors (ben@npmjs.com) |  |
| [yargs-parser](https://github.com/yargs/yargs-parser) | 21.1.1 | [ISC](licenses/yargs-parser@21.1.1.txt) | Copyright (c) 2016, Contributors |  |
| [zod](https://github.com/colinhacks/zod) | 3.25.76 | [MIT](licenses/zod@3.25.76.txt) | Copyright (c) 2025 Colin McDonnell |  |
| [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) | 3.1.3 | [MIT](licenses/zxing-wasm@3.1.3.txt) | Copyright (c) 2023 Ze-Zheng Wu |  |
