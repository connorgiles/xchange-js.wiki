Public API is used to access public market data. All functions can be accessed either via callback or Promises.
```node
const xchange = require('xchange-js');
const client = new xchange.Bitstamp.PublicClient();
```
## Pairs
Get an array of supported pairs. Response is an array of the pairs as strings.
```node
client.pairs().then(pairs => {
   console.log(pairs);
});
```
## Ticker
Get the current ticker of the pair. Response is an object of the ticker.
```node
client.ticker('BTCUSD').then(ticker => {
   console.log(ticker);
});
```
## Trades
Get a list of recent trades for a pair. Response is an array of objects representing the trades.
```node
client.trades('BTCUSD').then(trades => {
   console.log(trades);
});
```
## Orderbook
Get the current state of the orderbook for a pair. Response is an Market object with the orderbook.
```node
client.orderbook('BTCUSD').then(market => {
   console.log(market.book.state());
});
```

***

## Callback
Here is an example of the API using a callback instead of promises.
```node
client.orderbook('BTCUSD', (err, market) => {
   console.log(market.book.state());
});
```