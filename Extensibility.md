Since the repl uses the nodejs REPL it is easy to define your own functions and modules. Scripts loaded with these mechanisms have access to the full repl environment so can use the various globally defined objects and default imports.

# .editor

This enters a edit mode where you can define functions that are subsequently available to be called.

# .load

The node repl has the ability to load an arbitrary js file into the environment with [.load](https://node.readthedocs.io/en/latest/api/repl/#repl-features). This will execute the js in immediate mode and any defined functions will be available to be subsequently called.

For instance if you have this script defined in a file:

```javascript
async function mintSimpleNFT(walletId, targetAddress, name, filepath, type) {
    let dataFileInfo = {
        name: name,
        type: type,
        filepath: filepath
    };
    let mintingInfo = {
        wallet_id: walletId,
        target_address: targetAddress,
    };
    let collectionMetaData = metadataFactory.createCollectionMetadata(`${name}-collection`);
    let nftMetadata = metadataFactory.createNftMetadata(name, collectionMetaData);
    await minter.createNftFromFile(dataFileInfo, mintingInfo, nftMetadata);
}
```

you can do this:
```
🌿 .load c:\\path\\to\\mintSimpleNFT.js
// it will echo the top part of the file
undefined
🌿 await mintSimpleNFT(2, 'someaddres', 'somename', 'some file path', 'image/png')
```
<!---
# Your Own Modules

At start up, the repl will [dynamically import](https://techsparx.com/nodejs/esnext/dynamic-import-2.html) any modules located in `options.scriptFolder`. Each module file has to have the `.mjs` file extension and use ES6 module export syntax. All of its exports will be available as a module with the base name of the file. for instance, with a named `mintHelper.mjs` like below will show up as `mintHelper` in the repl and its exports can be called like `await mintHelper.mintNFT(etc etc)`.

*mintHelper.mjs*

```javascript
export async function mintNFT(walletId, targetAddress, name, filepath, type, description, traits = [], collectionMetaData = undefined) {
    let dataFileInfo = {
        name: name,
        type: type,
        filepath: filepath
    };
    let mintingInfo = {
        wallet_id: walletId,
        target_address: targetAddress,
        royalty_address: targetAddress,
        royalty_percentage: 250,
        fee: 1000,
    };

    // if no collection passed in create a simple one
    if (collectionMetaData === undefined) {
        collectionMetaData = metadataFactory.createCollectionMetadata(`${name}-collection`,
            [
                ['description', `${description} collection`],
            ]);
    }

    let nftMetadata = metadataFactory.createNftMetadata(name,
        collectionMetaData,
        traits,
        description);

    // this is a link to an Apache 2.0 pdf
    minter.licenseFileInfo = { type: 'application/pdf', uri: 'https://bafybeibbnjrv3nwlq6gnx3bd5l2uwozxek4sm6ad4j2gazgv3paouldvai.ipfs.nftstorage.link/license' };
    await minter.createNftFromFile(dataFileInfo, mintingInfo, nftMetadata);
}

export async function createSimpleNFT(walletId, targetAddress, name, filepath, type) {
    let dataFileInfo = {
        name: name,
        type: type,
        filepath: filepath
    };
    let mintingInfo = {
        wallet_id: walletId,
        target_address: targetAddress,
    };
    let collectionMetaData = metadataFactory.createCollectionMetadata(`${name}-collection`);
    let nftMetadata = metadataFactory.createNftMetadata(name, collectionMetaData);
    await minter.createNftFromFile(dataFileInfo, mintingInfo, nftMetadata);
}
```

--->
