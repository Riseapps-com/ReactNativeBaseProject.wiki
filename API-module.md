# Base layer

The project contains the base layer for `axios` which can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts).
The main methods (`get`, `post`, `put`) from the `HTTP` protocol are implemented. The other methods could be also implemented based on demand. 

# Layers
If the API you're using has a different business logic part then you need to separate it between different folders.

# Countries layer

All the `API` requests should be implemented in [countries.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/services/countries/countriesApi.ts) using the methods from the base layer.

# Base URL

The base URL can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/axiosBase.ts).