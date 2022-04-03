# Base layer

The project contains the base layer for `axios` which can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts).
The main methods (`get`, `post`, `put`) from the `HTTP` protocol are implemented. The other methods could be also implemented based on demand. 

# Layers
If the API you're using has a different business logic part then you need to separate them between different folders. Let's overview the files from the `countries` folder.

## API

All the `API` requests should be implemented in [countriesApi.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/countriesApi.ts) using the methods from the base layer.

## Types

All the remote types should be specified in [types.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/types.ts).

## Config

All the API-related constants should be kept in [config.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/countries/config.ts).

# Base URL

The base URL can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts). But the best practice is to keep all the URL files in the env file.