# Index
* [Static methods](https://github.com/scientistnik/btsdex/wiki/class-BitShares#static-methods)
  * init()
  * connect()
  * subscribe()
  * generateKeys()
  * ticker()
  * tradeHistory()
* [Object methods](https://github.com/scientistnik/btsdex/wiki/class-BitShares#object-methods)
  * constructor()
  * setFeeAsset()
  * setMemoKey()
  * balances()
  * buy()
  * sell()
  * transfer()
  * cancelOrder()
  * orders()

## Static methods
### init()
Signature:
```js
static init(node = "wss://bitshares.openledger.info/ws", autoconnect = false)
``` 
### connect()
Signature:
```js
static async connect()
```
#### Example
```js
const BitShares = require('btsdex');

async function start() {
  BitShares.init();
  await BitShares.connect();

  // Do something...
}

start()
```
### subscribe()
Signature:
```js
static subscribe(event, callback)
```
Now have only 'connected' event
#### Example
```js
const BitShares = require('btsdex');

async function startAfterConnect() {
  // Do something...
}

BitShares.init();
BitShares.connect();
BitShares.subscribe('connected', startAfterConnect);
```
### generateKeys()
Signature:
```js
static generateKeys(name, password, arrKeysName)
``` 
This method need if you know only login and password. And you need active and memo private keys. THis method will be change!
### ticker()
Signature:
```js
static async ticker(baseSymbol, quoteSymbol)
```
#### Example
```js
const BitShares = require('btsdex');

async function start() {
  BitShares.init();
  await BitShares.connect();

  let ticker = await BitShares.ticker('usd', 'bts');
  console.log(ticker); // { latest: '0.3857908',lowest_ask: ... }
}

start()
```
### tradeHistory()
Signature:
```js
static async tradeHistory(quoteSymbol, baseSymbol, startDate, stopDate, bucketSeconds)
```
#### Example
```js
const BitShares = require('btsdex');

async function start() {
  BitShares.init();
  await BitShares.connect();

  let start = new Date();
  start.setMonth(start.getMonth() - 1); // Month back
  let stop = new Date();

  let data = await BitShares.tradeHistory("usd","bts", start, stop, 60 * 60 * 24)); 
  console.log(data); // [{high_base:..., low_quote:...}, {...}]
}

start()
```
## Object methods
### constructor()
Signature:
```js
constructor(accountName, activeKey, feeSymbol = 'bts')
```
### setFeeAsset()
Signature:
```js
async setFeeAsset(feeSymbol)
```
### setMemoKey()
Signature:
```js
setMemoKey(memoKey)
```
### balances()
Signature:
```js
async balances()
```
### buy()
Signature:
```js
async buy(buySymbol, baseSymbol, amount, price, fill_or_kill = false, expire = "2020-02-02T02:02:02")
```
### sell()
Signature:
```js
async sell(sellSymbol, baseSymbol, amount, price, fill_or_kill = false, expire = "2020-02-02T02:02:02")
```
### transfer()
Signature:
```js
async transfer(toName, assetSymbol, amount, memo)
```
#### Example
```js
const BitShares = require("btsdex");

async function start() {
  BitShares.init("wss://bitshares.openledger.info/ws");
  await BitShares.connect();

  let bot = new BitShares("name-account", "yourPrivateActiveKey");

  await bot.transfer("scientistnik","BTS", 10);
}
```
### cancelOrder()
Signature:
```js
async cancelOrder(id)
```
### orders()
Signature:
```js
async orders()
```
#### Example
//TO DO