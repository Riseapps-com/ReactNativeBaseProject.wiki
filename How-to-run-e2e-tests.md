# :scroll: Instruction:
1) Follow **Step 1: Environment Setup** from [detox configuration](https://github.com/wix/Detox/blob/master/docs/Introduction.GettingStarted.md);
2) Edit the project name in [config/e2e.js](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/config/e2e.js);
3) Setup the emulator for Android and edit its name in [config/e2e.js](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/config/e2e.js);
4) Setup the simulator for iOS and edit its UDID and name in [config/e2e.js](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/config/e2e.js). You can also find [here](https://stackoverflow.com/questions/6952279/how-to-check-device-id-of-iphone-simulator) how to find out the UDID of your simulator;
5) Run one of the scripts from [package.json](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/package.json).

# :hammer: Scripts:
| Script | Description |
| :--- | :--- |
| e2e | Runs e2e tests for the full application (without simulator visualization on iOS). |
| e2e:withSimulator | Runs e2e tests for the full application (with simulator visualization on iOS). |
| e2e:ios | Runs e2e tests for the full application on iOS (without simulator visualization). | 
| e2e:ios:withSimulator | Runs e2e tests for the full application on iOS (without simulator visualization). |
| e2e:android | Runs e2e tests for the full application on Android. |
| detox:clean | Cleans the cache of detox framework. |