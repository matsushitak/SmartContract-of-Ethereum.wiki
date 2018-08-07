# ノート

## メモ

* スマートコントラクト開発の準備を行う
* Gethのインストール
```
$ brew install ethereum
```
* パスが通っていることを確認
```
$ which geth
/usr/local/bin/geth
```
* 任意のファイルを作成して移動
```
$ mkdir ..../Brockchain/eth_private_net
$ cd ..../Brockchain/eth_private_net

(以下"Brockchain"ファイルでコマンドを実行している)
```
* genesis.jsonを作成
```
$ vim eth_private_net/genesis.json
```
* genesis.jsonに以下を設定（参考URLのものをコピペしました）
```
{
    "config": {
            "chainId": 42,
            "homesteadBlock": 0,
            "eip155Block": 0,
            "eip158Block": 0
    },
    "nonce": "0x0000000000000042",
    "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "difficulty": "0x400",
    "alloc": {},
    "coinbase": "0x3333333333333333333333333333333333333333",
    "timestamp": "0x0",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x00",
    "gasLimit": "0x8000000"
}
```
* データ用のディレクトリとgenesisファイルを指定して初期化処理を実行
```
$ geth --datadir eth_private_net/ init eth_private_net/genesis.json
.
.
.
INFO [06-11|22:25:38] Successfully wrote genesis state
```
* gethを起動
```
$ geth --networkid "42" --nodiscover --datadir "eth_private" console 2>> eth_private/geth_err.log
Welcome to the Geth JavaScript console!
```

（これ以降はgethコンソール）
* アカウントの4つ作成
```
> personal.newAccount("password")
"0x3c598a65e0b130894e641a8b9afa42f02e887abb"
> personal.newAccount("password")
"0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa"
> personal.newAccount("password")
"0x86fece74f8d8f96c73b0e27be76fb1d94f99677c"
> personal.newAccount("password")
"0xb510a664a8ab826f38e99e84f4c5d394582344a6"
```
* アカウントの確認
* 同じ文字でも異なるアドレスが生成される
* 配列のインデックスでも確認ができる
```
> eth.accounts
["0x3c598a65e0b130894e641a8b9afa42f02e887abb", "0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa", "0x86fece74f8d8f96c73b0e27be76fb1d94f99677c", "0xb510a664a8ab826f38e99e84f4c5d394582344a6"]
> eth.accounts[0]
"0x3c598a65e0b130894e641a8b9afa42f02e887abb"
```
* coinbaseの確認（マイニングに使用するアカウント）
* 初期では配列のインデックス０のアカウントが設定されている
```
> eth.coinbase
"0x3c598a65e0b130894e641a8b9afa42f02e887abb"
```
* coinbaseの変更と確認（元に戻しておく）
```
> miner.setEtherbase(eth.accounts[1])
true
> eth.coinbase
"0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa"

> miner.setEtherbase(eth.accounts[0])
true
> eth.coinbase
"0x3c598a65e0b130894e641a8b9afa42f02e887abb"
```
* genesisブロックの確認（genesis.jsonが出力される）
* 引数はブロック高を指定する（０を指定することでgenesisブロックを確認できる）
```
> eth.getBlock(0)
{
    ....
}
```
* マイニング開始
* 引数にはマイニングに利用するスレッド数を指定する。
```
> miner.start(2)
null
```
* マイニング中かどうかを確認
```
> eth.mining
true
```
* coinbaseの残高を確認する
* Weiで出力されるので、Etherに変換する
* 他のアカウントの残高を確認することもできる
```
> eth.getBalance(eth.coinbase)
1.58e+21
> web3.fromWei(eth.getBalance(eth.coinbase), "ether")
1640

> eth.getBalance(eth.accounts[1])
0
```
* ロックの解除
```
> personal.unlockAccount(eth.accounts[0])
Unlock account 0x3c598a65e0b130894e641a8b9afa42f02e887abb
Passphrase: <アカウント作成時のパスワードを入力>
true
```
* geth終了
```
> exit
```
* geth起動時に全てにアンロックオプションを付与する
* セキュリティ的にはよくないが、ローカルで試すだけなので、許容する
* "eth_private_net"フォルダに"password.txt"を作成する
```
$ touch eth_private_net/password.txt
```
* password.txtを以下のように編集
```
password
password
password
password
```
* アンロックオプションを指定してgethを起動（うまくいかないorz）
```
$ geth --networkid "10" --nodiscover --datadir "eth_private" --rpc --rpcaddr "localhost" --rpcport "8545" --rpccorsdomain "*" --rpcapi "eth,net,web3,personal" --targetgaslimit "20000000" --unlock "0x3c598a65e0b130894e641a8b9afa42f02e887abb", "0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa", "0x86fece74f8d8f96c73b0e27be76fb1d94f99677c", "0xb510a664a8ab826f38e99e84f4c5d394582344a6" --password "eth_private/password.txt" console 2 >> eth_private/geth_err.log geth --networkid "10" --nodiscover --datadir "eth_private" --rpc --rpcaddr "localhost" --rpcport "8545" --rpccorsdomain "*" --rpcapi "eth,net,web3,personal" --targetgaslimit "20000000" --unlock "0x3c598a65e0b130894e641a8b9afa42f02e887abb", "0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa", "0x86fece74f8d8f96c73b0e27be76fb1d94f99677c", "0xb510a664a8ab826f38e99e84f4c5d394582344a6" --password "eth_private/password.txt" console 2 >> eth_private/geth_err.log geth --networkid "10" --nodiscover --datadir "eth_private" --rpc --rpcaddr "localhost" --rpcport "8545" --rpccorsdomain "*" --rpcapi "eth,net,web3,personal" --targetgaslimit "20000000" --unlock "0x3c598a65e0b130894e641a8b9afa42f02e887abb", "0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa", "0x86fece74f8d8f96c73b0e27be76fb1d94f99677c", "0xb510a664a8ab826f38e99e84f4c5d394582344a6" --password "eth_private/password.txt" console 2 >> eth_private/geth_err.log

Fatal: Failed to read passphrase: liner: function not supported in this terminal
```

## アカウントのパスワードを変更してトライ

* アカウントの4つ作成
```
> personal.newAccount("password1")
"0x3c598a65e0b130894e641a8b9afa42f02e887abb"
> personal.newAccount("password2")
"0xc03f9b4f44d67d802842b57b9675d2e60bfd57aa"
> personal.newAccount("password3")
"0x86fece74f8d8f96c73b0e27be76fb1d94f99677c"
> personal.newAccount("password4")
"0xb510a664a8ab826f38e99e84f4c5d394582344a6"
```
* password.txtを以下のように編集
```
password1
password2
password3
password4
```
* アンロックオプションを指定(ディレクトリから作り直しました)
```
$ geth --networkid "10" --nodiscover --datadir "eth_private_net/" --rpc --rpcaddr "localhost" --rpcport "8545" --rpccorsdomain "*" --rpcapi "eth,net,web3,personal" --targetgaslimit "20000000" --unlock 0x27c67b86ac230bdfa6fc5d8fff5dd64feb166401,0x9c90dfbdd594e849b5184dff8bd5ac005ea19069,0x94437a1ac284f8d62f58aa1d59334817e98f194b,0x73d65a7e330095e2cc7944fe470d8e86bb3d243a --password "eth_private_net/password.txt" console 2 >> eth_private_net/geth_err.log
```
* 解除されてないっぽい(orz)
```
> eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[2], value: web3.toWei(5, "ether")})
Error: authentication needed: password or unlock
    at web3.js:3143:20
    at web3.js:6347:15
    at web3.js:5081:36
    at <anonymous>:1:1
```
* 個別にアンロックするとトランザクションはできた
```
> personal.unlockAccount(eth.accounts[0])
Unlock account 0x27c67b86ac230bdfa6fc5d8fff5dd64feb166401
Passphrase:
true
> eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[2], value: web3.toWei(5, "ether")})
"0xf36ae6e07f3aef084db9dfa4d3a9f838d19466e37f9a3b7c08f0d8ad1e607263"
```
* トランザクションのレシートを確認
```
> eth.getTransactionReceipt("0xf36ae6e07f3aef084db9dfa4d3a9f838d19466e37f9a3b7c08f0d8ad1e607263")
{
  blockHash: "0x05c4c75043e1036d8c33533b57fce20bc588b6f7b2ab74e2da6c5c1e861541d9",
  blockNumber: 231,
  contractAddress: null,
  cumulativeGasUsed: 21000,
  from: "0x27c67b86ac230bdfa6fc5d8fff5dd64feb166401",
  gasUsed: 21000,
  logs: [],
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  root: "0x78f898b9e523a84c92ed8c3b8b88195d706faf891942ebdcd364d0dd4ea2699a",
  to: "0x94437a1ac284f8d62f58aa1d59334817e98f194b",
  transactionHash: "0xf36ae6e07f3aef084db9dfa4d3a9f838d19466e37f9a3b7c08f0d8ad1e607263",
  transactionIndex: 0
}
```

## 参考

https://qiita.com/oggata/items/eea4d5e37f38785f6079
