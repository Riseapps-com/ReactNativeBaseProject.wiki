# 🏖️ Local component

Try to follow the next rules:

**If a `component` is going to be used:**

* only in one module then it makes sense to keep it in the `someModule/components/SomeComponent/index.tsx`.
* throughout the app, but it's possible to connect a component with the module then it makes sense to keep it in the `someModule/components/SomeComponent/index.tsx`.
* only in one component then it makes sense to keep it in the `someModule/components/SomeComponent/AnotherComponent.tsx` file.

# 🌍 Global components

If you understand that a component will be used throughout the app and you can't connect it with some module then it makes sense to keep this component in the `ui` module. The most striking example is [Text](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/ui/components/Text).

# 📚 Best practices

# 👨‍🏫 New component

# 🤔 3rd party libraries