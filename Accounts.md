SDK methods related to Account functionality.

## Open account

Request information about an account.

    risesdk.api.accounts.open("<secret key of account>")

## Get balance

Request the balance of an account.

    risesdk.api.accounts.getBalance("<address of account>")

## Get account public key

Get the public key of an account. If the account does not exist the API call will return an error.

    risesdk.api.accounts.getPublicKey("<address of account>")

## Generate public key

Returns the public key of the provided secret key.

    risesdk.api.accounts.generatePublicKey("<secret key of account>")

## Get account

Returns account information of an address.

    risesdk.api.accounts.getAccount("<address of account>")

## Get delegates

Returns delegate accounts by address.

    risesdk.api.accounts.getDelegates("<address of account>")

## Put delegates

Vote for the selected delegates. Maximum of 33 delegates at once.

    risesdk.api.accounts.putDelegates("<secret key of account>", "<public key of sender account>", <array of votes>, secondSecret: "<secret key from second transaction>")

* Secret key from second transaction, required only if user uses second signature.
*  The array of votes is an array of strings in the following format: ["+DelegatePublicKey"] OR ["-DelegatePublicKey"]. Use + to UPvote, - to DOWNvote
