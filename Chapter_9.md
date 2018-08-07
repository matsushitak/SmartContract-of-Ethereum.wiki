# ノート

## メモ

### コントラクトをデプロイ

* Mistをインストール
https://github.com/ethereum/mist/releases
* gethを起動
```
$ geth --rpccorsdomain "*" --rpcapi db,eth,net,web3,personal,web3 --rpc --rpcaddr "localhost" --rpcport "8545" --port "30304" --networkid "42" --nodiscover --datadir "eth_private_net/" console 2>> eth_private_net/geth_err.log
```
* 別タブでコンソールを開く
* Mistをテストサーバーで起動
```
$ "/Applications/Mist.app/Contents/MacOS/Mist" --rpc http://localhost:8545
```
* コントラクトをデプロイ
* エラーが発生
* 追記：エラーの原因はgeth起動じのオプションを修正（--rpcapi db,eth,net,web3,personal,web3）
```
[2018-06-21T21:15:01.141] [ERROR] ipcProviderBackend - Send request failed { code: -32601,
message: 'The method net_peerCount does not exist/is not available' }
```

## 参考

https://qiita.com/oggata/items/eea4d5e37f38785f6079
