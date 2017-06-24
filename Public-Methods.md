# Public Methods

This are the endpoints that no require authentication.

## getTime()

This is to aid in approximating the skew time between the server and client.

Returns a Promise with the time of the Kraken servers as an JSON object with the time in unix and RFC 1123 format. 

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getTime().then((time) => {  
  console.log(time); // { unixtime: 1497805936, rfc1123: 'Sun, 18 Jun 17 17:12:16 +0000' }
}).catch(error => console.log(error));
```

## getAssetInfo(asset)

Params

asset (required) : all or a list of comma separated assets (altname) for example ETH,XRP. 

Returns a Promise with an array of asset names and their info

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getAssetInfo('all').then((response) => {
  console.log(response);
}).catch(error => console.log(error));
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

kraken.getAssetInfo('ETH,XRP').then((response) => {
  console.log(response);
}).catch(error => console.log(error));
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
## getTradableAssetPairs({info, pair})

Params

info: 'all',  (required) could be all, leverage, fees, margin. 
pair: 'all', (optional) comma delimited list of asset pairs to get info on

Returns a Promise with an JSON Object of pair assets information

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getTradableAssetPairs({ info: 'all', pair: 'ETHUSD,XRPUSD' }).then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```

Example response:

```
{"DASHUSD": {"altname": "DASHUSD","aclass_base": "currency","base": "DASH",
 "aclass_quote": "currency","quote": "ZUSD","lot": "unit","pair_decimals": 5,
 "lot_decimals": 8,"lot_multiplier": 1,"leverage_buy": [],"leverage_sell": [],"fees": [...],
 "fees_maker": [..],"fee_volume_currency": "ZUSD","margin_call": 80,"margin_stop": 40
}
```

## getTickerInformation(pair)

Params

pair (required) : a list of comma separated of assets pair, for example ETHUSD,XRPXBTC. 

Returns a Promise with an array of pair assets and their info

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getTickerInformation('LTCXBT').then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```
Example response:

```
{ XLTCXXBT: 
   { a: [ '0.01668000', '1', '1.000' ],
     b: [ '0.01666600', '5', '5.000' ],
     c: [ '0.01663200', '13.12281665' ],
     v: [ '2165.85803457', '115056.75362181' ],
     p: [ '0.01676613', '0.01694275' ],
     t: [ 137, 6727 ],
     l: [ '0.01661700', '0.01530000' ],
     h: [ '0.01698100', '0.01864400' ],
     o: '0.01672100' } }
```

## getOHLC({pair: null, interval:1, since:null})

Params

pair (required) : a list of comma separated of assets pair, for example ETHUSD,XRPXBTC.
interval: time frame interval in minutes (optional): 1 (default), 5, 15, 30, 60, 240, 1440, 10080, 21600
since: return committed OHLC data since given id (optional.  exclusive)

Returns an array of pair names and their ticker info on Open, High, Low, Close values.

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getOHLC({ pair: 'LTCXBT', interval: 1, since: 1497268800}).then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```
Example response:

```
{ XLTCXXBT: 
   [ [ 1498293000,
       '0.016443',
       '0.016443',
       '0.016443',
       '0.016443',
       '0.000000',
       '0.00000000',
       0 ],
     [ 1498293060,
       '0.016443',
       '0.016443',
       '0.016443',
       '0.016443',
       '0.000000',
       '0.00000000',
       0 ],
     [ 1498293120,
       ....
}
```

## getOrderBook({pair: null, count: null})

Params

pair (required) : a list of comma separated of assets pair, for example ETHUSD,XRPXBTC.
count (optional): maximum number of asks/bids. 

Returns an array of pair name and market depth.
<pair_name> = pair name
asks = ask side array of array entries(<price>, <volume>, <timestamp>)
bids = bid side array of array entries(<price>, <volume>, <timestamp>)

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getOrderBook({ pair: 'LTCXBT', count: 5 }).then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```
Example response:

```
{ XLTCXXBT: 
   { XLTCXXBT: 
     { asks:  
        [ [Array], [Array], [Array], [Array], [Array]  ], 
       bids:
         [ [Array], [Array], [Array], [Array], [Array]  ] 
     } 
   }
}
```

## getTrades({pair: null, since: null})

Params

pair (required) : a list of comma separated of assets pair, for example ETHUSD,XRPXBTC.
since (optional): return trade data since given id (exclusive).

Returns an array of pair name and recent trade data.

<pair_name> = pair name
array of array entries(<price>, <volume>, <time>, <buy/sell>, <market/limit>, <miscellaneous>)
last = id to be used as since when polling for new trade data

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getTrades({ pair: 'LTCXBT' }).then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```
Example response:

```
{ XLTCXXBT: 
   [ [ '0.01659800', '7.18559300', 1498314525.2248, 's', 'l', '' ],
     [ '0.01660300', '0.09800000', 1498314560.6664, 'b', 'l', '' ],
     [ '0.01660300', '0.42893067', 1498314560.7941, 'b', 'l', '' ],
     [ '0.01660300', '2.25975976', 1498314563.8699, 'b', 'l', '' ],
     [ '0.01660300', '3.21991992', 1498314563.9101, 'b', 'l', '' ],
     ...
   ],
   last: 1498339591
}
```

## getSpread({pair: null, since: null})

Params

pair (required) : a list of comma separated of assets pair, for example ETHUSD,XRPXBTC.
since (optional): return trade data since given id (inclusive).
> Note: "since" is inclusive so any returned data with the same time as the previous set should overwrite all of > the previous set's entries at that time

Returns an array of pair name and recent spread data.

<pair_name> = pair name
array of array entries(<time>, <bid>, <ask>)
last = id to be used as since when polling for new trade data

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken();

kraken.getSpread({ pair: 'LTCXBT' }).then((response) => {
  console.log(response);
}).catch(error => { console.log(error) });
```
Example response:

```
{ XLTCXXBT: 
   [ [ 1498338834, '0.01653900', '0.01660500' ],
     [ 1498338834, '0.01654000', '0.01660500' ],
     [ 1498338838, '0.01654100', '0.01660500' ],
     [ 1498338842, '0.01654100', '0.01660400' ],
     ...
   ],
   last: 1498339591
}
```
