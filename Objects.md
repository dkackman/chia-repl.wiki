# Description of Objects that Get Passed Around

## NFT

### mintingInfo

Information needed by [nft_mint-nft](https://dkackman.github.io/chia-api/?urls.primaryName=Wallet#/NFT%20Wallet/nft_mint_nft). Only `wallet_id` and 'target_address` are required.

```javascript
{
  wallet_id: 0,
  target_address: '',
  royalty_address: '',
  edition_number: 1,
  edition_total: 1,
  royalty_percentage: 0,
  did_id: '',  
  fee: 0,
}
```

### ipfsData

This is the out of the minter's `upload` function and is passed to `createNftFromIpfs`. createNftFromIpfs can also be called directly for a pre-existing ipfs folder. `dataUris`, `hash`, `meta_uris`, and `meta_hash` are required.

```javascript
{
  dataUris: [],
  hash: '',
  meta_uris: [],
  meta_hash: '',
  license_uris: [],
  license_hash: '',
}
```

### fileInfo

Used to point to and describe part of an NFT. All fields are required. 

```javascript
{
  name: '',
  type: '', // the MIME type of the file
  filepath: ''
};
```


### licenseFileInfo

Used to point to and describe the NFT license. `type` and one of `filepath` or `uri` are required.

```javascript
{
  type: '',     // the MIME type of the license file
  filepath: '', // if present this will be upload with the NFT
  uri: ''       // otherwise the license can point to a URI
};
```
