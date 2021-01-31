# :page_facing_up: Test IDs
One of the most popular ways how to find a component during a test scenario is to use its `testID` property. Each component from the `react-native` library has this property and a lot of 3rd party libraries provide us with the components that also have this property. A good practice is to have a separate file and keep test IDs there. In this project, you can find the object that keeps test IDs for the whole application in [config/config.js](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/config/config.ts).
You can choose a suitable name for each component, there are no strict restrictions.

# :file_folder: Folder that keeps the tests
In this project `__e2e__` folder in the root directory keeps all the files related to e2e testing. It doesn't make any sense to keep test files in the main part of the application since it's challenging to connect them to the specific files as opposed to the unit tests.

# :pencil2: Naming
You are free to name test scenarios as you wish, but they should contain `.e2e` in their names and the file resolutions should be ending with `.ts`. You can simply edit the `testRegex` configuration in [__e2e__/config.json](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/__e2e__/config.json). If you are going to cover the project with unit tests simultaneously, don't add the **.test** part to e2e test scenarios since they may have conflicts with unit tests.

# :book: Examples
The project is fully covered with e2e tests and you can find a bunch of examples in [__e2e__](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/__e2e__) directory.