# Atomic design

The atomic design approach is used to encapsulate screens structure. Check this link for more info [atomic design](https://bradfrost.com/blog/post/atomic-web-design/). It allows us to write the readable e2e tests and keep all the screens-related values and actions in a separate layer. 

# Folder that keeps the tests

In this project, the `e2e` folder in the root directory keeps all the files related to e2e testing. It doesn't make any sense to keep test files in the main part of the application since it's challenging to connect them to the specific files as opposed to the unit tests.

# Naming

You are free to name test scenarios as you wish, but they should contain `.e2e` in their names and the file resolutions should be ending with `.ts`. You can simply edit the `testRegex` configuration in [__e2e__/config.json](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/e2e/config.json). If you are going to cover the project with unit tests simultaneously, don't add the **.test** part to e2e test scenarios since they may have conflicts with unit tests.

# Examples

The project is fully covered with e2e tests and you can find a bunch of examples in the [e2e](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/e2e) directory.