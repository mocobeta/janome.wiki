## 制限，留意事項

WIP.

## Reuirements

必要なソフトウェアは [mecab-ipadic-neologd](https://github.com/neologd/mecab-ipadic-neologd) の要件を参照してください。おそらく mecab 本体は不要なはず...。

## ビルド手順

① mecab-ipadic-neologd を clone し，NEologd 辞書を構築します。（インストールは不要です。）

```
$ clone git@github.com:neologd/mecab-ipadic-neologd.git
$ cd mecab-ipadic-neologd
$ libexec/make-mecab-ipadic-neologd.sh
```

実行すると，build/ 以下に NEologd 辞書が作成されます。

② janome をクローンし，NEologd 辞書を janome 内包辞書に変換します。

ビルドには 4GB 程度が必要です。デフォルトでは，2 ワーカープロセスを使ってビルドを行います（並列処理できる箇所のみ）。
ビルドには相当の時間がかかりますので，気長に待ってください。Core i5-2300 のデスクトップマシンで，1時間弱かかりました。

マルチコア環境で CPU をフルに使える場合は `ipadic/build.sh` の環境変数 `WORKER_PROCESS=2` の値を `WORKER_PROCESS=` としてください。ワーカープロセスを増やすと速くビルドが終わります。
ワーカープロセスごとに 2GB 程度のメモリを消費するので，メモリ使用量に注意してください。

```
$ git clone git@github.com:mocobeta/janome.git
$ cd janome
$ cd janome/ipadic
$ 
```
