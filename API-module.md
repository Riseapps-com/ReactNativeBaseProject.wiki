# 🏗️ Base layer

The project contains the base layer for `axios` which can be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/services/axiosBase.ts).
The main methods (`get`, `post`, `put`) from the `HTTP` protocol are implemented. The other methods could be also implemented base on demand. This file also contains `interceptors` that might be configured as needed.

# 🕸️ API layer

All the `API` requests should be implemented in [api.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/services/countriesApi.ts) using the methods from the base layer. If the application works with the `multiple APIs`, they should be separated into different files. 

# 🔗 Base URL

The base URL might be configured in [axiosBase.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/services/axiosBase.ts).

# ⌨️ Types

All the remote types should be kept in [types.ts](https://github.com/Riseapps-com/ReactNativeBaseProject/blob/master/src/modules/api/types.ts).