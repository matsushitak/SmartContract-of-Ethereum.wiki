# ノート

## 手順

* 秘密鍵を作成
```
$ openssl ecparam -genkey -name secp256k1 -out secp256k1-private.pem
```
* 秘密鍵から公開鍵を作成
```
$ openssl ec -in secp256k1-private.pem -pubout -out secp256k1-public.pem
```
* 送信する仮ファイルを作成
```
$ echo "himitsu" > message.txt
```
* 仮のデータをSHA256方式でハッシュ化して、新規ファイルを作成
```
$ openssl sha256 message.txt | cut -c1-64 > message_hash.txt
```
* 署名データを作成
```
$ openssl dgst -SHA256 -sign secp256k1-private.pem message_hash.txt > message_hash.sig
```
* 公開鍵で署名データを検証
```
$ openssl dgst -SHA256 -verify secp256k1-public.pem -signature message_hash.sig message_hash.txt
```