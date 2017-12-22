#### Create a book

First step in order to publish a book is book creation in our system. It consists of providing all the required data for book creation form and submitting it. At this point we will simply store the book data in the database using Laravel standard flow of storing data in the database - no blockchain interactions happened yet.

`Component Create.vue ; Method called: saveBook`

#### Make Public

After you filled in all information about your book and it's crowdsale it's time to make it public. Your book profile page will become available for everyone and you can start working on your marketing campaign. It is important to note that by making your book public you do not start the actual crowdsale, that would be the next step of your journey.

`Component Create.vue ; Method called: makePublic`

#### Start Crowdsale

If this is the first book that author is publishing - KYC \(Know Your Customer\) procedure should be completed.

For now KYC procedure consists of uploading pictures of your

* Passport 
* Utility bill
* Selfie with passport

Input fields will appear in the model window, where you will need to upload the pictures and, in case everything is correct, we will trigger book save and contract deployment to the blockchain - will start crowdsale.

`Component Kyc.vue ; Method called: submit`

After finalizing the KYC procedure following actions will be triggered:

1. First we call `Component: View.vue ; Method called: startCrowdSale`  method which will deploy contract for this specific book with all the needed data. Contract deployment happens in the `ReadManager.createInstance` method which will call using `BlockchainManager.callAuthorized` wrapper for transactions. This wrapper will unlock account before making the transaction and will lock it back once the transaction hash is received.

2. When we receive the transaction hash for contract deployment - we put it in the database using `Component: View.vue ; Method called: saveContract`

_Note: More info about direct blockchain interaction can be found in _[_Blockchain Managers_](https://arturslataks.gitbooks.io/publica-poc-documentation/content/blockchain.html)_ section_

###### Components paths

```
Book create component: resources/assets/js/book/Create.vue
Book view component: resources/assets/js/book/View.vue
ReadManager: resources/assets/js/utils/managers/read.js
```

