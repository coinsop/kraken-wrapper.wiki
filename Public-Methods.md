# Public Methods

This are the endpoints that no require authentication.

## getTime();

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
  console.log(error); // { unixtime: 1497805936, rfc1123: 'Sun, 18 Jun 17 17:12:16 +0000' }
});
```