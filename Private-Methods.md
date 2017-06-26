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
