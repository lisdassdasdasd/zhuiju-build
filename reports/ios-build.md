# 构建失败

2026-12-24 20:31 UTC
```
analysis_options.yaml
android
assets
ios
lib
pubspec.lock
pubspec.yaml
README.md
test
tool
Flutter
Runner
Runner.xcodeproj
Runner.xcworkspace
RunnerTests
Resolving dependencies...
Downloading packages...
  cupertino_icons 1.0.9 (2.0.0 available)
  material_color_utilities 0.13.0 (0.13.1 available)
  test_api 0.7.14 (0.7.16 available)
  vector_math 2.4.3 (2.4.4 available)
Got dependencies!
4 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
Warning: Building for device with codesigning disabled. You will have to manually codesign before deploying to device.
Building com.zhuiju.tv for device (ios-release)...
Running Xcode build...                                          
Xcode build done.                                           24.8s
Failed to build iOS app
Swift Compiler Error (Xcode): Extra argument 'isolation' in call
/Users/runner/.pub-cache/hosted/pub.dev/video_player_avfoundation-2.12.6/darwin/video_player_avfoundation/Sources/video_player_avfoundation/AVFactory.swift:119:55

Swift Compiler Error (Xcode): Generic parameter 'B' could not be inferred
/Users/runner/.pub-cache/hosted/pub.dev/video_player_avfoundation-2.12.6/darwin/video_player_avfoundation/Sources/video_player_avfoundation/VideoPlayer.swift:564:43

Swift Compiler Error (Xcode): Extraneous argument label 'isolation:' in call
/Users/runner/.pub-cache/hosted/pub.dev/video_player_avfoundation-2.12.6/darwin/video_player_avfoundation/Sources/video_player_avfoundation/VideoPlayer.swift:564:47

Encountered error while building for device.
```
