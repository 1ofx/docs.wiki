# Comparison to Other Platforms

## artblocks.io

I actually intended to publish on Art Blocks until I read [this thread](https://discord.com/channels/411959613370400778/763407935127945226/890256865290768444) in the Art Blocks discord. Art Blocks is a closed platform, and that seems to be working very well for them. Unfortunately for me, it means I cant publish my artwork without going through a lengthy application process.

After researching how Art Blocks works, I found some parts of their technology were not as bullet proof as I had hoped.

1. Art Blocks hosts their metadata on their server at artblocks.io.

   NFTs are a deed to digital property. By hosting the token meta data on their server, they can change the metadata as they need. I'm sure this has come in handy but it means they can alter artwork after it has been created. Although this is unlikely, it would be nice if the token you purchased was guaranteed not to change. Art Blocks guards against this by storing some token information on the blockchain, but this is outside the ERC721 specification. Secondary marketplaces like OpenSea would display the altered token.

   Hosting the metadata on artblocks.io means if artblocks.io goes down, or Art Blocks the organization [discontinues without notice](https://news.bitcoin.com/popular-tezos-nft-marketplace-discontinues-services-without-explanation/), all the artwork hosted at artblocks.io may be destroyed. Because everything is hosted mutably on their servers, there are no guarantees that the artwork will be around.

   For this reason, Art Blocks should be using IPFS. IPFS is the standard for NFTs because it gives immutability guarantees, and the hosting can be changed without disrupting the service of the NFT.

2. Art Blocks metadata is created after minting.

   Most generative art minting platforms have this issue as well. There are three options for the creation of metadata. Either the metadata is created before you mint (like 1 of X), after you mint and stored off chain mutably (like Art Blocks), or you mint the token, then then metadata (like fxhash). Only creating the metadata before minting guarantees the metadata does not change.

3. Art Blocks stores part but not all of the script on the blockchain.

   Art Blocks claims to be "on-chain" by storing the script from the artist directly in the Art Blocks contract. The token is rendered from the script stored in the contract. The script of a project [can change](https://etherscan.io/address/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a#code) which means a token can change, but even if the script couldn't change, the script is not completely stored on chain, and depends on servers at artblocks.io to add the missing pieces. One of those missing pieces is the library chosen by the artist. These are currently hosted on [https://cloudflare.com/](https://cloudflare.com/) which is a reputable service designed for serving these types of things, but is not controlled by Art Blocks. If Cloudflare goes down or changes something on their end, many Art Blocks tokens will be affected.

   Storing the script on the contract is also very expensive and restricts artists from being able to make larger projects. Artists are encouraged to make their script as small as possible for this reason.

4. Gas fees

   Ethereum's gas fees are too high. It cost ~$100 to mint an NFT. When Ethereum's gas fees become manageable 1ofx.net will go multichain on both Ethereum and Polygon. Hopefully this happens soon.

## fxhash.xyz

I have little bad to say about fxhash. Ciphrd has been able to capture much of the market left from Hic et nunc shutting down. 1 of X was in development before fxhash launched, and some parts of 1 of X have been influenced by the success and struggles of fxhash. For example, 1 of X originally required the entire artwork to be a single html file. This changed after seeing how fxhash handled zip uploads to IPFS.

There are two aspects of fxhash that 1 of X improves on, that may not be important to the Tezos community.

1. Polygon and the Ethereum Bridge.

   1 of X mints artwork to the Polygon network, which means collectors can sell their tokens on OpenSea. 1 of X will also have a bridge contract on Ethereum so you can transfer your tokens between Polygon and Mainnet.

2. Metadata is immutable on 1 of X.

   On fxhash metadata is assigned after minting. I can't tell if this is only allowed once or indefinitely.

## polyblocks.io

PolyBlocks was just released. The metadata is created just before minting and the screenshot is uploaded from the buyer's computer, which means an image could be injected that is not actually from the collection. PolyBlocks uses ipfs, but uses the ipfs.io domain instead of the ipfs:// protocol. Although most ipfs lookups use ipfs.io, depending on ipfs.io always being available is not necessary.

PolyBlocks has also not verified their contract. On the website they say the contract is at [0x0EbA52CccC57052CDB43EAE1D7d0B2715A0fe24E](https://polygonscan.com/address/0x0EbA52CccC57052CDB43EAE1D7d0B2715A0fe24E#code) but transactions are sent to [0x311965DF66a29A0dAEFdfb3F62ad1f457Bebb7a3](https://polygonscan.com/address/0x311965DF66a29A0dAEFdfb3F62ad1f457Bebb7a3). I assume this is the `marketplace` mentioned in the verified contract. The contract also has an escape hatch to set the token metadata to anything, which means tokens are not immutable.

## 1ofx.net

1 of X aims to solve each of these concerns while being an open platform where anybody can create and collect NFTs.

1. Metadata on 1 of X is immutably stored in IPFS and there is no way to change the metadata url after minting.

   Even if 1 of X is shut down, the artwork can be pinned by anyone and the token will live on. IPFS saved Hic et nunc's collectors from loosing their tokens.

2. Artwork on 1ofx.net is lazy minted.

   A collector can view the token and its metadata before purchasing. They do not need to wait for a token's metadata to be assigned.

3. 1 of X runs on Polygon.

   The most expensive gas fees you'll pay are when you bridge your erc20 matic into polygon network matic. Everything else is basically free. This allows artists to experiment and create inexpensive pieces of art.

4. No artist application.

   There is no need. Moderation is done via enabling or disabling lazy minting.

5. Bridge to Ethereum (coming soon)

   The 1 of X contract is POS bridge compatible. You can transfer your Polygon tokens to Ethereum.