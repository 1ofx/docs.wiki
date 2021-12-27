# Lazy Minting

Unlike other Generative Art minting platforms, [1ofx.net](1ofx.net) lazy mints every token. This is beneficial for several reasons:

1. Buyers know what they're buying.
2. Artists have a gallery to promote, even if no tokens have been sold.
3. Artists can change the price of a token without submitting a transaction. This is useful for reducing the price over time.
4. The generated token is truly immutable. Nobody can change a token after it has been minted, not even 1 of X.
5. 1 of X can generate an entire collection before a drop, which means bogging down the snapshotting process is not an issue.

## How does it work?

When you click _mint_, you receive a voucher containing metadata signed by 1 of X. This voucher also signed by you through your wallet when you submit the transaction. The blockchain will verify your signature as it normally would, and the 1 of X contract will also verify that the voucher came from 1 of X. If everything checks out, your transaction will be accepted and the token metadata will be stored on the blockchain.

