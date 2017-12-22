After user made a purchase of the book he will be able to find it in his dashboard. User will see "Read" button and click will redirect you to the reader window when the book will be displayed.

When user enters the reader page we will send request to a book contract where we will check if user actually have the balance of the tokens on his address.

In case if the user has the Read tokens on his account which are assigned to the books contract, we will generate a temporary signed URL which will be used to display this book to the user.

_Notes:_

_For the proof of concept we decided to simplify the reader, however in future we want to allow to upload as much of possible different book formats._

_In future you will be able to Sell or Transfer your tokens however for the proof of concept that wasn't implemented_
