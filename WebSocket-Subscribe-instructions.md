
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
* #### Parameter structure:
```
{
   "dataType":"281_ENTRUST_ADD_BTC_USDT", 
   "dataSize":50,
   "action":"ADD"
}
```
> * dataType: the dataType of a subscription, as explained in the following syntax
> * dataSize: number of data bars subscribed, which determines the number of bars of the first full amount of data. If no data is transmitted or 0, one data is returned
> * action: action type of subscription, ADD: Add data subscription, DEL: remove data subscription
* #### Parameter syntax interpretation
> The variable parameter is preceded by a $. Such as $marketId

|Subscribed datas|dataType|action|Description|
|-----|-------|--------|---------|
|kline|$marketId_KLINE_$klineType_$symbol |ADD/DEL|According to the cycle, subscribe to the K line data of the trading pair|
|Market Depth|$marketId_ENTRUST_ADD_$symbol |ADD/DEL|Based on the trading pair, subscribe to the depth data of the trading pair |
|Trade Detail|$marketId_TRADE_$symbol |ADD/DEL|Based on the trading pair, subscribe to the bargain data of the trading pair|
|Market Tickers|ALL_TRADE_STATISTIC_24H |ADD/DEL|Subscribe to the 24-hour Ticker data for all trading pairs|
|Market Tickers-single-market|$marketId_TRADE_STATISTIC_24H |ADD/DEL|Subscribe to a single trading pair of 24-hour Ticker data based on the market id|

* $marketId:  marketId, which can be obtained from [the market list access interface](https://github.com/bw-exchange/api_docs_cn/wiki/REST-API-Reference#%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0-%E8%8E%B7%E5%8F%96%E5%B8%81%E7%A7%8D%E5%88%97%E8%A1%A8)
* $klineType: K line period, optional value: 1M, 5M, 15M, 30M, 1H, 1D.
* $symbol：trade pair, the name of the trade pair corresponding to marketId, such as BTC_USDT...
### Technical support
* Technology discussion group: [telegram](https://t.me/api_bw_com)  (please specify uid and programming language when adding groups), we will try our best to help you answer questions.
