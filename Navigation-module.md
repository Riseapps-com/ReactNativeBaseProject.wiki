# 🌞🌚 Intro
Basically, there are 2 main navigation libraries for bare `react-native` projects, [react-navigation](https://reactnative.dev/), and [react-native-navigation](https://github.com/wix/react-native-navigation). Each of them has its own benefits. If we shortly compare them, `react-native-navigation` provides us with the full native implementation of the navigation. All the navigation views and screens are implemented natively. On the other hand, `react-navigation` is implemented mostly on the JS side using a couple of native libraries in order to boost the performance. Of course, it's important to make the right choice, but simply put, `react-navigation` is more stable, more flexible, and configurable. In the future, it'll endure `react-native-navigation`. So, `react-navigation` is used in this project.

# 🗃️ Navigation stacks
Try to decompose the stacks of the screens. For example, if your application has multiple roles, then each role should have its own stack. The authentication process could also have its own stack.

# 📖 Reccomendations
Try to follow the next recommendations in order to follow the best practices:
1) Keep all the screens in the `screens` folder;
2) Try to keep the components that represent screens clean and simple. Don't implement any complex logic, these should be just simple files;
3) Don't put any large objects to navigation params. These should be some primitive variables;
4) Don't put navigation params to the child components. They can be obtained using the `useRoute` hook in child components.

# 📱 New screen
In order to add a new screen, follow the next steps:
