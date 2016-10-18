Signature management SDK.

## Get signature

Gets the second signature status of an account.

    risesdk.api.signatures.get("<id of signature>")

## Add second signature

Add a second signature to an account.

    risesdk.api.signatures.add("<secret key of account>", "<second secret key of account>", publicKey: "<public key of account>")

The public key is optional. It is used to verify that the account and secret key are valid.
