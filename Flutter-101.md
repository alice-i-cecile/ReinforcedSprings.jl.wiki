# Hello World
https://flutter.dev/docs/get-started/install

https://flutter.dev/docs/get-started/test-drive?tab=terminal

# Desktop
Swap to master, then update: https://github.com/flutter/flutter/wiki/Flutter-build-release-channels

https://github.com/flutter/flutter/wiki/Desktop-shells

Clone https://github.com/google/flutter-desktop-embedding, then `flutter run` in the `example` folder.

In order to get support for desktop, copy the most recent `linux`, `macos` and `windows` folders from that example folder into your Flutter project.

Your main startup function must override the target platform in order to build properly. To do so:


`import 'package:flutter/foundation.dart'
    show debugDefaultTargetPlatformOverride;`

Then before creating the app:
  `debugDefaultTargetPlatformOverride = TargetPlatform.fuchsia;`


# Dependency management

Add packages to `pubspec.yaml`

Install packages with `flutter pub get`

Import packages with `import 'package:PACKAGE';`

# Intercommunication
https://flutter.dev/docs/development/platform-integration/platform-channels

https://github.com/JuliaIO/ProtoBuf.jl
https://developers.google.com/protocol-buffers/docs/darttutorial

# Animation

https://flutter.dev/docs/cookbook/animation/physics-simulation

# Resources
https://flutter.dev/docs/cookbook
https://api.flutter.dev/