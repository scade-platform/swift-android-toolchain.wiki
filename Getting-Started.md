## Installation

The easiest way to install the Swift Toolchain for Android is by installing `scd`, the SCADE Build Tool, via the Homebrew package manager. The `scd` tool will install all the necessary components for building Swift code for Android. To install `scd` via Brew, run the following command:
```
brew install scade-platform/toolchain/scd
```

## Creating Swift SPM project

You can create a new SPM project with the `swift package` command:
```
mkdir AndroidHelloWorld
cd AndroidHelloWorld
swift package init --type executable
```

## Building Swift SPM project for Android

To build the project for Android platform, execute the `scd build` command and pass desired Android platform to build for:
```
scd build --platform android-arm64-v8a
```

## Running Swift SPM project on Android

To run the project on a connected Android device or emulator, execute the `scd run` command and pass
correct Android platform and connected device or AVD name. If device name is not specified then the `scd run` command
will try detect connected device automatically.
```
scd run --platform android-arm64-v8a
Building for debugging...
[1/1] Write swift-version--1B4E18939B7FC918.txt
Build complete! (0.14s)
Installing archive /Users/user/AndroidHelloWorld/run/android-arm64-v8a-Debug/lib to device...

Starting executable...
Swift Hello World!
```