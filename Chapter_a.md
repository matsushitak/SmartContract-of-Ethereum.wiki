# ノート

## Ganacheにコントラクトをデプロイ

- Ganacheを起動
- MetamaskにGanacheのPrivateネットワークを作成
- GanacheのアカウントのPrivateKeyからインポート
- truffleのコンソールに入る
```
$ truffle console
```
- マイグレートを上書きする
```
> migrate --reset
```

## 注意

- 以下のコマンドをするとGanacheではなく、truffleのネットワークにマイグレートされる
```
$ truffle migrate
```
