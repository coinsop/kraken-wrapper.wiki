# Public Methods

This are the endpoints that no require authentication.

## getTime(cb)

This is to aid in approximating the skew time between the server and client.

Returns the time of the Kraken servers as an JSON object with the time in unix and RFC 1123 format. 

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getTime((error, time) => {
  if (error) {
    console.log(error);
    return;
  }
  console.log(time); // { unixtime: 1497805936, rfc1123: 'Sun, 18 Jun 17 17:12:16 +0000' }
});
```

## getAssetInfo(asset, cb)

Params

asset (required) : all or a list of comma separated assets (altname) for example ETH,XRP. 

Returns an array of asset names and their info

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getAssetInfo('all', (error, response) => {
  if (error) {
    console.log(error);
    return;
  }
  console.log(response);
});
```

Example response:

```
{ DASH: 
   { aclass: 'currency',
     altname: 'DASH',
     decimals: 10,
     display_decimals: 5 },
  GNO: 
   { aclass: 'currency',
     altname: 'GNO',
     decimals: 10,
     display_decimals: 5 },
  KFEE: 
   { aclass: 'currency',
     altname: 'FEE',
     decimals: 2,
     display_decimals: 2 },
  USDT:
  ...
```

If you want just a pair of assets:

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getAssetInfo('ETH,XRP', (error, response) => {
  if (error) {
    console.log(error);
    return;
  }
  console.log(response);
});
```
Example response:

```
{ XETH: 
   { aclass: 'currency',
     altname: 'ETH',
     decimals: 10,
     display_decimals: 5 },
  XXRP: 
   { aclass: 'currency',
     altname: 'XRP',
     decimals: 8,
     display_decimals: 5 } }
```

