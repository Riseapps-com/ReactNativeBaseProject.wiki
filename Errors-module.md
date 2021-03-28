# 🔭 Intro

Errors module was developed in order to control the errors throughout the app.

# 📱 Error screen

In the current implementation, if some component caught an error then the [ErrorScreen](https://github.com/Riseapps-com/ReactNativeBaseProject/tree/master/src/modules/errors/components/ErrorScreen) would be shown. You can customize it as you need.

# ❌ Errors

## 📵 Runtime error

This type of error could be used in order to handle any errors in the app.

**new RuntimeError(code, message, details):**
* `code` - a unit of [ErrorCode](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/errors/types.ts).
* `message` - custom message. `error.message` by default.
* `details` - custom error details. `{}` by default.

## 🚫 HttpRequest error

This type of error could be used in order to handle HTTP request errors in the app.

**new HttpRequestError(httpStatusCode, message, details):**
* `httpsStatusCode` - a unit of [HttpStatusCode](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/errors/types.ts).
* `message` - custom message. `error.message` by default.
* `details` - custom error details. `{}` by default.

## 🔞 Validation error

This type of error could be used in order to handle any validation errors in the app.

**new ValidationError(code, message, details):**
* `code` - a unit of [ErrorCode](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/errors/types.ts).
* `message` - custom message. `error.message` by default.
* `details` - custom error details. `{}` by default.

# ⌨️ Usage

At first, you need to implement a function that will parse errors. Use this as an example:
```ts
import { errorsUtilities } from '~modules/errors'

export const parseError = (error: unknown) => {
    const parsedError = errorsUtilities.parseError(error);

    logError(parsedError);

    return parsedError;
};
```

Then, throw an error where it's needed:
```ts
try {
   if (someCondition) throw new RuntimeError(someErrorCode);
} catch(error) {
    throw parseError(error);
}
```