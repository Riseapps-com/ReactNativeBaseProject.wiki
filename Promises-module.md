# ⚖️ useAsync
The main purpose of this hook is to introduce the hooks approach for async functions and connect the results of an async function with the internal variables that are managed by the `useState` hook.

### Receives:

* `toCall` - the async function which should be invoked.
* `setIsLoadingCallback` - the function which sets the boolean value which is managed by the `useState` hook. Represents the loading state.
* `setResultCallback` - the functions which sets the `T` value which is managed by the `useState` hook. Represents the result that is returned from the async function.

### Returns:

* `doAsync` - the function which will invoke `toCall`.

### Usage

```ts
import { useAsync } from '~modules/promises';

const [isLoading, setIsLoading] = useState<boolean>();
const [result, setResult] = useState<T>();
const doAsync = useAsync();
const toCall = async () => {
   ...the body of the async function
};
doAsync(toCall, setIsLoading, setResult);
```

# ☁️ useRetriever

The main purpose of this hook is to retrieve the data asynchronously, using the hooks approach.

### Receives:

* `retrieveFn` - the async function which retrieves the data.
* `retrieveFnDeps` - the async function will be invoked if some item of the dependency array is changed.
* `defaultValue` - default value for the data.
* `runOnFocus`- should the async function be invoked every time a screen is focused, or not. `false` by default.

### Returns:

* `[result, isResultLoading]` - the result of the async function and the loading state.

### Usage

```ts
import { useRetriever } from '~modules/promises';

const [result, isLoadingResult] = useRetriver(() => someAsyncFunction(), [dependency1, dependency2], [], true);
```

# ⌛ useTimeout

The main purpose of this hook is to make it possible to call `setTimeout` using the hooks approach.

### Returns:

* `[withTimeout, cancel]` - the function which receives callback and timeout and the function which cancels the timeout.

### Usage

```ts
import { useTimeout } from '~modules/promises';

const [withTimeout, cancel] = useTimeout();

withTimeout(() => {}, 1000);
```