# Introduction

`Detox` is an end-to-end framework for mobile apps developed by `Wix`, one of the top contributors to the React Native community.

# Detox setup

To start with `Detox` you need to configure its ecosystem. This is well documented in the [Step 1: Environment Setup](https://wix.github.io/Detox/docs/introduction/getting-started#step-1-environment-setup) section.

## Detox setup - iOS

The next step is to configure the native platforms. Let's start with the `iOS` platform. This is also well documented on the [official page](https://wix.github.io/Detox/docs/introduction/ios-dev-env). Please, follow the instructions step by step.

## Detox setup - Android

If you would like to run the e2e tests on the `Android` platform too, then you need to configure it following the [official page](https://wix.github.io/Detox/docs/introduction/android-dev-env). These instructions are pretty long, but you might not need to follow each step.

# Config file

Let's overview the `config.json` file:
```json
{
  "ios": {
    "binaryPath": "ios/build/Build/Products/Debug-iphonesimulator/ReactNativeBaseProject.app",
    "build": "xcodebuild -workspace ios/ReactNativeBaseProject.xcworkspace -scheme ReactNativeBaseProject -configuration Debug -sdk iphonesimulator -derivedDataPath ios/build",
    "device": {
      "type": "iPhone 13",
      "UDID": "4B5D647D-5972-413A-AE44-F45F422F39C0"
    }
  },
  "android": {
    "binaryPath": "android/app/build/outputs/apk/debug/app-debug.apk",
    "build": "cd android && ./gradlew assembleDebug assembleAndroidTest -DtestBuildType=debug",
    "device": {
      "avdName": "Pixel_4_API_30_1"
    }
  }
}
```
- `ios.binaryPath` - the path of the local artifact.
- `ios.build` - the command to build the local artifact.
- `ios.device.type` - the name of the simulator the tests will be run on.
- `ios.device.UDID` - the UDID of the simulator that will be opened before the tests are run.
- `android.binaryPath` - the path of the local artifact.
- `android.build` - the command to build the local artifact.
- `android.device.avdName` - the name of the emulator the tests will be run on.

## How to check the UDID of the iOS simulator

1) Open `XCode`.
2) Go to `Window -> Devices and Simulators`.

<img width="407" alt="Screenshot 2022-02-21 at 17 34 58" src="https://user-images.githubusercontent.com/45354628/154986646-06857330-cc98-4dbb-9b6c-c3ce3696c880.png">

3) Select the `simulator` you would like to open and copy its `UDID`.

<img width="1033" alt="Screenshot 2022-02-21 at 17 35 13" src="https://user-images.githubusercontent.com/45354628/154986718-57995fae-d758-4276-9389-684277d14503.png">

## How to check the name of the Android emulator

1) Open `Android Studio`.
2) Go to `Tools -> AVD Manager`.

<img width="287" alt="Screenshot 2022-02-21 at 17 36 49" src="https://user-images.githubusercontent.com/45354628/154986957-139c5133-6c1b-4fc8-8f19-18f3aace6ae2.png">

3) Check the `name` of the `emulator` you would like to open (or create a new one). **Note:** When you set the name of the emulator you should change all the spaces with the bottom dashes. For instance, `Pixel 4 API 30 -> Pixel_4_API_30`.

<img width="1234" alt="Screenshot 2022-02-21 at 17 37 08" src="https://user-images.githubusercontent.com/45354628/154987496-63634aa3-9487-4c7e-9e47-7fb238d2f986.png">

# Local

You can configure different options when you're building the artifacts locally:
- `shouldRebuildApp` (**no** by default) - the option that decides whether the application will be re-built or not. You have to rebuild the artifacts only if you change some parts of the code.
- `shouldOpenSimulator` (**yes** by default) - relevant only for the `iOS` platform. The option that decides if the simulator will be opened. It's possible to run the tests without the opened simulator on the `iOS` platform.

<img width="689" alt="Screenshot 2022-02-21 at 17 48 14" src="https://user-images.githubusercontent.com/45354628/154989078-a92b08bb-e1e4-45c6-ba5a-6512c9a63800.png">


# CI

There is also a bunch of scripts specifically for the CI environment. They don't interact with the user and use the remote build system.

# Scripts
| Script | Description |
| :--- | :--- |
| _**e2e:ios**_ | Runs the e2e tests on the `iOS` platform with the interaction. |
| _**e2e:android**_ | Runs the e2e tests on the `Android` platform with the interaction. |
| _**e2e**_ | Runs the e2e tests on both platforms with the interaction. | 
| _**e2e:ios:ci**_ | Runs the e2e tests on the `iOS` platform without the interaction. |
| _**e2e:android:ci**_ | Runs the e2e tests on the `Android` platform without the interaction. |
| _**e2e:ci**_ | Runs the e2e tests on both platforms without the interaction. |