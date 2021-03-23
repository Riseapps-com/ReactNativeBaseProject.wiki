# ⚖️ useAsync
The main purpose of this hook is to introduce the hooks approach for async functions and connect the results of an async function with the variables that are managed by `useState`.

## useAsync(toCall, setIsLoadingCallback, setResultCallback):
* `toCall: () => Promise<T>` - the async function which should be invoked.
* `setIsLoadingCallback?: (isLoading: boolean) => void` - the function which sets the boolean value which is managed by `useState`. Represents the loading state.
* `setResultCallback?: (result: T) => void` - the functions which sets the `T` value which is managed by `useState`. Represents the result which is returned from the async function.

## Usage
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

The main purpose of this hook is to retrieve the async data using the hooks approach.

## useRetriever(retrieveFn, retrieveFnDeps, defaultValue, runOnFocus):
* `retrieveFn: () => Promise<T>` - the async functions which retrieves the data.
* `retrieveFnDeps: any[]` - the dependencies array simillar to `useEffect`.
* `defaultValue?: T` - default value for the data.
* `runOnFocus = false `- should the async function be invoked everytime screen is focused or not.

## Usage
```ts
import { useRetriever } from '~modules/promises';

const [result, isLoadingResult] = useRetriver(() => someAsyncFunction(), [dependency1, dependency2], [], true);
```

# ⌛ useTimeout