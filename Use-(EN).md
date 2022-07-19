## zyheaps
This is a simplified API based on the heaps engine. The purpose is to make it have the out of the box ability of available android/ios/mac/window/html5/ games and other platforms.

## Issues
The current status is open, and there will be a lot of problems to be solved.

## Install
```shell
haxelib git zyheaps https://github.com/rainyt/zyheaps.git
```

## Config zyheaps.xml
You need to create a `zyheaps.xml` file, which is similar to openfl's `project.xml` has similar functions. However, the function has not been fully realized.
```xml
<project>
    <meta title="ILandes" package="com.sample.ilandes" version="1.0.0" company="Company Name" />
    <!-- Main app -->
    <app main="Main" path="Export" file="ILandes"/>
    <!-- Assets -->
    <assets path="Assets" rename="assets" />
    <!-- Haxelib -->
    <haxelib name="zyheaps" />
    <haxelib name="heaps" />
    <!-- Sources -->
    <source name="src" />
    <!-- Android Config -->
    <define name="NDK_DIR" value="/Users/xxxxxx/Documents/SDK/android-ndk-r18b" />
    <define name="ANDROID_SDK_DIR" value="/Users/xxxxxx/Library/Android/sdk" />
    <define name="NDK_VERSION" value="18.1.5063045" />
</project>
```

## HTML5
When using HTML5 targets, the compilation can use:
```shell
haxelib run zyheaps build html5
```
Test html5:
When you need to test HTML5 goals:
```shell
haxelib run zyheaps test html5
```
When compressing HTML5 targets:
```shell
haxelib run zyheaps test html5 -final
```

## Android hashlink
When compiling Android, you need to configure the corresponding NDK version number:
```xml
<!-- NDK Dir -->
<define name="NDK_DIR" value=""/>
<!-- Android SDK Dir -->
<define name="ANDROID_SDK_DIR" value=""/>
<!-- NDK Version -->
<define name="NDK_VERSION" value=""/>
```
Then quickly compile with the following commands:
```shell
haxelib run zyheaps build android
```
Android-ndk-r18b is recommended for NDK version

## IOS hashlink
When compiling IOS, the Xcode project can be compiled by command.
```shell
haxelib run zyheaps build ios
```
After that, you need to open Xcode and compile in Xcode.

## Mac hashlink
The current MAC target is the bate version for the time being, and the feasibility is uncertain. Use:
```shell
haxelib run zyheaps build mac
```

## Window hashlink
The target is SDL by default as the default renderer, using:
```shell
haxelib run zyheaps build window
```
When you need to use DirectX as the renderer, please add in the XML configuration:
```xml
<define name="dx"/>
```

## Wechat Game
```shell
haxelib run zyheaps build wechat
```