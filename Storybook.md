# ℹ️ Intro
`Storybook` is an open-source tool for developing UI components in isolation for React, Vue, Angular, and more. It makes building stunning UIs organized and efficient.

# 📝 Rules
If you would like to test some component using `Storybook` then you should follow the next rules:
1) Create `__stories__` folder in the component's folder;
2) Create a file with the resolution `.stories`, e.g. `MyComponent.stories.tsx`. Otherwise it won't be added to `Storybook` with [react-native-storybook-loader](https://github.com/elderfo/react-native-storybook-loader);
3) Add a couple of stories for the component with `storiesOf('MyComponents', module)` and `add('test case', function)`.

# 👴 Best practices
If you are developing a component using `Storybook` then try to check the next cases:
1) Expected props;
2) Unexpected props (if you need to process undefined or null variables);
3) Different length of strings for the `Text` in order to make sure that they are cut correctly;
4) Without optional props.

# 🏃 Turn on Storybook mode
Go to this [file](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/storybook/config.ts) and change `USE_STORYBOOK` to `true` and then reload the app.

# 🔨 Scripts
| Script | Description |
| :--- | :--- |
| `prestorybook ` | Generates [storyLoader.js](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/storybook/generated/storyLoader.js) and adds a newly created story to Storybook. |
| `storybook ` | Runs Storybook in the browser and makes it possible to control the components from the browser. |
| `build-storybook` | Builds Storybook. | 

# 📁 Examples
Use [CountriesListItem.stories.tsx](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/countries/components/CountriesListItem/__stories__/CountriesListItem.stories.tsx) as a reference.