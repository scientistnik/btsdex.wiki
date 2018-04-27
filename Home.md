# Implementation

The main class in the package is `BitShares`. All you need is in it. There are a couple more helper classes, but they are not really designed for use outside of the `BitShares` class. Perhaps at some next version this will change.

The `BitShares` class consists of static methods intended for working with the BitShares public blockchain API. Using the BitShares class, you can create an object whose methods provide access to the private part of the BitShares blockchain API.

# Install
```
$ npm install btsdex
```
Requre in your project:
```js
const BitShares = require("btsdex");
```

# Use

To connect to the BitShares network, you must initialize and connect:
```js
BitShares.init("wss://bitshares.openledger.info/ws")
await BitShares.connect();
```
### Public API

After the connection, you can use any public method from [official documentation](http://docs.bitshares.org/api/blockchain-api.html) (if the method is still relevant!).

#### Database API

To access the [Database API](http://docs.bitshares.org/api/database.html), you can use the __BitShares.db__ object.

An example of methods from the Database API:

[__get_objects (const vector <object_id_type> & ids) const__](http://docs.bitshares.org/api/database.html#objects)

[__list_assets (const string & lower_bound_symbol, uint32_t limit) const__](http://docs.bitshares.org/api/database.html#assets)


To use them:
```js
let obj = await BitShares.db.get_objects(["1.3.0"])
let bts = await BitShares.db.list_assets("BTS", 100)
```
#### History API

To access the [Account History API](http://docs.bitshares.org/api/history.html), you can use the __BitShares.history__ object.

Example of a method from the Account History API:

[__get_account_history (account_id_type account, operation_history_id_type stop = operation_history_id_type (), unsigned limit = 100, operation_history_id_type start = operation_history_id_type ()) const__](http://docs.bitshares.org/api/history.html#account-history)

To use it:
```js
let ops = await BitShares.history.get_account_history("1.2.849826", "1.11.0", 10, "1.11.0")
```
### Private API

If you want to have access to account operations, you need to create a BitShares object:
```js
let bot = new BitShares("accountName", "privateActiveKey")
```

While this object can not much: buy, sell, transfer, cancel orders.

Signatures of methods:
```js
bot.buy(buySymbol, baseSymbol, amount, price, fill_or_kill = false, expire = "2020-02-02T02: 02: 02")
bot.sell(sellSymbol, baseSymbol, amount, price, fill_or_kill = false, expire = "2020-02-02T02: 02: 02")
bot.cancelOrder(id)
bot.transfer(toName, assetSymbol, amount, memo)
```

Examples of using:
```js
await bot.buy("OPEN.BTC", "BTS", 0.002, 140,000)
await bot.sell("BTS", "USD", 187, 0.24)
await bot.transfer("scientistnik", "BTS", 10)
```

If you want to send tokens with memo, then before that you need to set a private memo-key:
```js
bot.setMemoKey("privateMemoKey")
await bot.transfer("scientistnik", "USD", 10, "Thank you for BTSDEX!")
```
### Helper classes
There are a couple more helper classes, such as __BitShares.assets__ and __BitShares.accounts__:
```js
let usd = await BitShares.assets.usd;
let btc = await BitShares.assets["OPEN.BTS"];
let bts = await BitShares.assets["bts"];

let iam = await BitShares.accounts.scientistnik;
let tradebot = await BitShares.accounts["trade-bot"];
```
The returned objects contain all the fields that blockchain returns when the given asset or account name is requested.