In this article we will go through the technological stack, structure and components of the application. There are multiple things in this application which are not secure, and we are aware of that. Making this app bulletproof was not the task of the exercise. I will also note all the insecure places we are aware of during our journey through these pages.

## Technology stack

In this PoC we used well known technological stack, because we wanted to bring this working platform to you as soon as possible:

* Laravel
* Vue.js
* Web3.js
* Solidity

## Components

Client side and server side of the application is boilerplate Laravel 5.5 with Vue.js so I assume this is not the information you are looking for.

### Blockchain interaction layer

The part of this project you are interested the most is located under the `resources/assets/js`

```
- components - Components folder contains all Vue.JS components of our concept
-- book - Book folder contains all the components related to interaction with the book
-- ui - UI folder contain basic markup elements
-- user - User folder contains all the components related to interaction with the user

- config - various configurations
-- index.js - Global config with the all necessary information for the Frontend to work
-- statuses.js - Constants to make status ID more descriptive across the codebase

- filters
-- convertFromWei.js - Filter that allows us to convert regular string numbers to proper BigNumber
-- convertToFiat.js - Filter that allows us to convert PBL to any currency using provided rate
-- convertToPbl.js - Filter that allows us to convert any currency to PBL using provided rate
-- formatDate.js - Filter that allows us to format a date to a pretty format
-- formatNumber.js - Filter that allows us to format a number to a pretty format

- plugins
-- logger.js - Helper function to log various errors/info across the project

- store - Store is a folder that working/defining Vuex store and it's state/mutations/actions

- utils
-- managers
--- blockchain.js - web3 wrapper for various blockchain interactions
--- pebble.js - web3 wrapper for various Pebble contract interactions
--- read.js - web3 wrapper for various READ contract interactions

app.js - Entry point and initialization of our application
```

For now there are 3 main managers that interact with blockchain. 2 of them are for contract operations and other one is a class that we use as an interface for blockchain operations, in case we decide to change the Web3.js to something different.

```
/resources/assets/js/utils/managers/blockchain.js
```

Interface for the blockchain interaction. This interface allows us to use `BlockchainManager` all over the code, and in case we decide to change Web3.js to different provider, we won't need to do a lot of code updates. This class also implements `callAuthorized` method  that allows to unlock account before the operation and lock it straight away when transaction was created.

```
/resources/assets/js/utils/managers/pebble.js
```

This manager allows us to interact with PBL smart contract. Implements calls to contract methods we use in this application.

```
/resources/assets/js/utils/managers/read.js
```

This manager allows us to interact with Book smart contract. Implements call to contract methods we use in this application.