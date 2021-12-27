# How to Mint

See [this repo](https://github.com/1ofx/vanilla) for an example project. It contains all the steps required, otherwise follow these steps:

1. **Create an html file with your artwork.**

    * The artwork must be web based.
    * Static assets are allowed but must use relative urls. Although relative urls are not required on [1ofx.net](1ofx.net), other sites like OpenSea require relative urls for assets.
    * A square image will be taken of the art so make sure the art works at a 1:1 aspect ratio.
    * Scale your art to fill the viewport.
    * Set `document.body.style.backgroundColor`. 1 of X will use this to create a theme for your token.

2. [Include the 1 of X script](https://github.com/1ofx/vanilla/blob/main/1ofx.js) as the **first** script in your html file.

   This script reads the token data from the url hash and patches the `Math.random` function for you. This is so your artwork is deterministic by default and functions like `random` from `p5js` will work as expected. This script is not magic and you can change it if needed. The OneOfX object must exist.

3. **Trigger the snapshot and save features by calling `window.OneOfX.save(features)`**

   1 of X's will render variations of your artwork and save a screenshot on IPFS. It is up to you to decide when the screenshot is taken. 1 of X will take a snapshot at 10 seconds if `OneOfX.save` is not called.

4. **Zip and upload.**
    
   Zip your files and upload them on [https://1ofx.net/profile/upload](https://1ofx.net/profile/upload). You'll be prompted to select a price and a supply of tokens. You will have to submit a transaction to put your project on the blockchain and another to enable minting.
