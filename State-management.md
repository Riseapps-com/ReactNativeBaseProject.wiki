# 🤔 Intro
Nowadays, there are quite a lot of different solutions for state management in React. All of them have their own benefits and drawbacks. Some of them have a vast ecosystem and are checked over time, like [Redux](https://redux.js.org/) or [Mobx](https://mobx.js.org/README.html). Some of them are experimental, but show great promise, like [Recoil](https://recoiljs.org/) and [Hookstate](https://hookstate.js.org/). It's also possible not to use any 3rd party solutions and implement your own which will be based on React hooks. In this project, `Recoil` is used as a state management system, but don't forget that you can try any other solution. Don't be afraid to experiment and always try to open something new, since the `Web` field is like a train that is moving at high speed. It's impossible to overtake the train but we should try to catch up with it.

# New state
In order to create a new state, follow the next steps:
1) Create a new folder in [state](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/state);
2) Create a new file `atoms` that will contain the atoms;
3) Create a new file `types` that will contain the types to describe the state;
4) Create a new file `config` that will contain the default values for the atoms;

# Usage
You can find a working example in the [useStatusMessage](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/statusMessages/hooks/useStatusMessage.ts) hook and [StatusMessage](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/statusMessages/components/StatusMessage/index.tsx) component.

# Example
Find a full example in [statusMessage](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/state/statusMessages) state.