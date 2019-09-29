
WebSocket protocol is a new network protocol based on TCP. It realizes the full duplex communication between the client and the server on a single TCP connection, and the server actively sends information to the client, reducing the unnecessary overhead such as frequent authentication. It has two biggest advantage :
* Header data requested by both parties is very small, only about 2 Bytes
* The server no longer passively receives the client's request and then returns the data, but actively pushes the new data to the client.

The advantages brought by the above WebSocket protocol make it very suitable for the real-time interface of digital currency quotation and trading

### 1.Address 
* Mainland China users: wss://kline.bw.io/websocket
* Non-mainland Chinese users please users: wss://kline.bw.com/websocket
### 2.Subscribe illustration
* Data that supports subscriptions: KLine, Market Depth, Trade, Ticker.
* Push mechanism is the first full amount of data, after which new data is pushed incrementally.
* #### 参数结构:
```
{
   "dataType":"281_ENTRUST_ADD_BTC_USDT", 
   "dataSize":50,
   "action":"ADD"
}
```
> * dataType: 订阅的数据类型，详见以下语法解释
> * dataSize: 订阅的数据条数，决定首次全量数据的条数，不传或者为 0 则返回一条数据
> * action:   订阅的动作类型，ADD:增加数据订阅，DEL:移除数据订阅
* #### 参数语法解释
> 参数前面带有$，表示可变参数。 如$marketId

|数据类型|dataType|action|描述|
|-----|-------|--------|---------|
|kline|$marketId_KLINE_$klineType_$symbol |ADD/DEL|依据周期，订阅交易对的K线数据|
|Market Depth|$marketId_ENTRUST_ADD_$symbol |ADD/DEL|依据交易对，订阅交易对的深度数据|
|Trade Detail|$marketId_TRADE_$symbol |ADD/DEL|依据交易对，订阅交易对的成交数据|
|Market Tickers|ALL_TRADE_STATISTIC_24H |ADD/DEL|订阅全部交易对的24小时的Ticker数据|
|Market Tickers-single-market|$marketId_TRADE_STATISTIC_24H |ADD/DEL|依据市场id，订阅单个交易对24小时的Ticker数据|

* $marketId: 市场id，可从[获取市场列表](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0-%E8%8E%B7%E5%8F%96%E5%B8%81%E7%A7%8D%E5%88%97%E8%A1%A8)接口获取
* $klineType：K 线周期，可选值：1M, 5M, 15M, 30M, 1H, 1D
* $symbol：交易对, 为marketId相对应的交易对名字，如BTC_USDT
### 技术支持
* 技术讨论群: [telegram](https://t.me/api_bw_com)（加群时请注明uid和编程语言），我们将尽力帮您答疑解惑。
