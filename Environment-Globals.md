# Objects Available as Globals 

## minter

The NFT minter. 

### Properties

`licenseFileInfo` 

License file to use for any minted NFT. Defualts to nothing.

### Methods

`async createNftFromFile(dataFileInfo, mintingInfo, metadata)`

Uploads the described file to ntf.storage and mints an NFT. Returns a `spend_bundle`.

`async createNftFromIpfs(mintingInfo, ipfsData)` Retruns an ` Returns a `spend_bundle`.

Mints an NFT from a ipfs nft file storage descriptor.

`async upload(dataFile, metadataContent, ipfsToken, licenseFile)` Returns an `ipfsData`.

Uploads a file, its metadata and optional license to nft.storage.
