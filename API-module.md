# Remote API

The project contains the base layer for `axios` which can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts).
The main methods (`get`, `post`, `put`) from the `HTTP` protocol are implemented. The other methods could be also implemented based on demand. 

## Layers
If the API you're using has a different business logic part then you need to separate them between different folders. Let's overview the files from the `countries` folder.

### API

All the `API` requests should be implemented in [countriesApi.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/countriesApi.ts) using the methods from the base layer.

### Types

All the remote types should be specified in [types.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/types.ts).

### Config

All the API-related constants should be kept in [config.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/config.ts).

## Base URL

The base URL can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts). But the best practice is to keep all the URL files in the env file.

# Local API

Using one more layer between the remote API and the components allows us to resolve the next problems:
- Not keeping the business logic in the components. Instead, we're going to call only abstract methods.
- Having the ability to combine the different API requests.
- If the remote API has been updated then we will be processing all the changes in a separate layer and the components will be untouchable.

## Remote / Local models

It's a good practice to have the local models for the data due to the next benefits:
1) Remote models don't always have the needed structure;
2) You are able to move all the business logic to a separate layer and components will just display the data without any additional calculations. It's easier to debug, extend and maintain the code;
3) You have every chance of creating as few redundant as possible models.

## Local API

The local API should be described and kept in the `services` folder inside the modules. In this layer, we're going to accept the different params from the components, log them and process the errors and of course, call the remote API. Check an example for the [countriesApi](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/countries/services/countriesApi.ts).

## Parsers

The parsers are needed to parse the data from the remote types to local and vise-versa. We can specify the convenient format of the data, and parse different data types such as date and time, etc. Check an example for the [countriesParsers](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/countries/services/countriesParsers.ts).