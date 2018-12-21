## How can I launch it as multi thread?
```
th = threading.Thread(target=lambda: MyBitMEXWebsocket(endpoint='wss://www.bitmex.com/realtime?subscribe=tradeBin1m:XBTUSD'))
th.start()
```