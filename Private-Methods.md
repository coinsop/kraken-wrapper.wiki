This are the endpoints that require authentication, you must configure a API key and secret, that you can obtain in the Kraken account settings.

## getBalance()

Returns a Promise with an object of asset names and balance amount.

[Documentation API Link](https://www.kraken.com/en-us/help/api#get-account-balance)

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken('api_key', 'api_secret');

kraken.getBalance().then((response) => {  
  console.log(response);
}).catch(error => console.log(error));
```

Example response:
```
{ ZUSD: '0.0000', XLTC: '0.0000000000', XETH: '0.0000000000' }
```

## getTradeBalance()

Returns a Promise with an object of trade balance info.

[Documentation API Link](https://www.kraken.com/en-us/help/api#get-trade-balance)

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken('api_key', 'api_secret');

kraken.getTradeBalance().then((response) => {  
  console.log(response);
}).catch(error => console.log(error));
```
> Note: Kraken give two parameters aclass and assets but it appear that there are not working.

### Result parameters
```
eb = equivalent balance (combined balance of all currencies)
tb = trade balance (combined balance of all equity currencies)
m = margin amount of open positions
n = unrealized net profit/loss of open positions
c = cost basis of open positions
v = current floating valuation of open positions
e = equity = trade balance + unrealized net profit/loss
mf = free margin = equity - initial margin (maximum margin available to open new positions)
ml = margin level = (equity / initial margin) * 100
```
> Rates used for the floating valuation is the midpoint of the best bid and ask prices

Example response:
```
{ eb: '12.2627',  tb: '0.0000',  m: '0.0000',  n: '0.0000',  c: '0.0000',  v: '0.0000', e: '0.0000',  mf: '0.0000' }
```

## getOpenOrders()

Returns a Promise with an object of order info.

[Documentation API Link](https://www.kraken.com/en-us/help/api#get-open-orders)

### Usage

```javascript
const Kraken = require('kraken');

const kraken = new Kraken('api_key', 'api_secret');

kraken.getOpenOrders().then((response) => {  
  console.log(response);
}).catch(error => console.log(error));
```
> Note: Kraken give two parameters trades and userref but it appear that there are not working.

### Result parameters
```
refid = Referral order transaction id that created this order
userref = user reference id
status = status of order:
    pending = order pending book entry
    open = open order
    closed = closed order
    canceled = order canceled
    expired = order expired
opentm = unix timestamp of when order was placed
starttm = unix timestamp of order start time (or 0 if not set)
expiretm = unix timestamp of order end time (or 0 if not set)
descr = order description info
    pair = asset pair
    type = type of order (buy/sell)
    ordertype = order type (See Add standard order)
    price = primary price
    price2 = secondary price
    leverage = amount of leverage
    order = order description
    close = conditional close order description (if conditional close set)
vol = volume of order (base currency unless viqc set in oflags)
vol_exec = volume executed (base currency unless viqc set in oflags)
cost = total cost (quote currency unless unless viqc set in oflags)
fee = total fee (quote currency)
price = average price (quote currency unless viqc set in oflags)
stopprice = stop price (quote currency, for trailing stops)
limitprice = triggered limit price (quote currency, when limit based order type triggered)
misc = comma delimited list of miscellaneous info
    stopped = triggered by stop price
    touched = triggered by touch price
    liquidated = liquidation
    partial = partial fill
oflags = comma delimited list of order flags
    viqc = volume in quote currency
    fcib = prefer fee in base currency (default if selling)
    fciq = prefer fee in quote currency (default if buying)
    nompp = no market price protection
trades = array of trade ids related to order (if trades info requested and data available)
```
> Unless otherwise stated, costs, fees, prices, and volumes are in the asset pair's scale, not the currency's scale. For example, if the asset pair uses a lot size that has a scale of 8, the volume will use a scale of 8, even if the currency it represents only has a scale of 2. Similarly, if the asset pair's pricing scale is 5, the scale will remain as 5, even if the underlying currency has a scale of 8.

Example response:
```
{ open:
   { 'OLMMW7-xxxxx-xxxxx':
     { refid: null,
       userref: null,
       status: 'open',
       opentm: 1498506263.838,
       starttm: 0,
       expiretm: 0,
       descr: [Object],
       vol: '1.00000000',
       vol_exec: '0.00000000',
       cost: '0.00000',
       fee: '0.00000',
       price: '0.00000',
       misc: '',
       oflags: 'fciq' } } }
```

