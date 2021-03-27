# 🤔 Intro
Nowadays, there is quite a lot of different solutions for state management in React. All of them have their own benefits and drawbacks. Some of them have a vast ecosystem and checked by the time, like [Redux](https://redux.js.org/) or [Mobx](https://mobx.js.org/README.html). Some of them are experimental, but show great promise, like [Recoil](https://recoiljs.org/) and [Hookstate](https://hookstate.js.org/). It's also possible not to use any 3rd party solutions and implement your own which will be based on React hooks. In this project, Mobx is used as a state management system, but don't forget that you can try any other solution. Don't be afraid to experiment and always try to open something new, since `Web` field is like a train that is moving at high speed. It's impossible to overtake the train but we should try to catch up with it.

# 🔖 Storage structure planning
It's important to plan the architecture of the storage from scratch. Perfectly, the storages should be isolated from each other and have as few connections as possible. So, we should strive for this. Try to plan this in the very beginning.

# 📦 Stores
In order to create a new store, follow the next steps:
1) Create a new folder in [state/stores](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/state/stores);
2) Create a new file with the class that will implement the `Ressetable` type;
3) Add a newly created class to [rootStore](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/state/stores/root/rootStore.ts) by the example;
4) Implement a needed functionality.

# ♻️ Ressetable
The main purpose of this type is to implement resetting of all the stores from a single place. It's configurable and each store could implement it as needed, so this way is more flexible.

# 🏝️ Remote / Local models
It's a good practice to have the local models for the data due to the next benefits:
1) Remote models don't always have the needed structure and you are open;
2) You are able to move all the business logic to a separate layer and components will just display the data without any additional calculations. It's easier to debug, extend and maintain the code;
3) You have every chance of creating as few redundant as possible models.

# 🔀 Parsers layer
Each store folder might contain all the necessary files with parser functions.

# ✂️ Usage
You can find a working example in [CountryDetails](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/countries/components/CountryDetails/index.tsx) component.

# 📺 Example
Find a full example for [CountriesStore](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/state/stores/countries).