# ノート

## 手順

* message.txtを作成
```
$ echo himitsu >> message.txt
```

* opensslで使用できるハッシュ関数を出力
```
$ openssl list-message-digest-commands
```

* RIPEMD-160方式でmessage.txtをハッシュ化
```
$ openssl rmd160 message.txt 
```

## 出力結果

* message.txtがハッシュ化された値
```
RIPEMD160(message.txt)= 9c1185a5c5e9fc54612808977ee8f548b2258d31
```
