## 制限，留意事項

WIP.

## インストール要件

必要なソフトウェアは [mecab-ipadic-neologd](https://github.com/neologd/mecab-ipadic-neologd) の要件を参照してください。おそらく mecab 本体は不要なはず...。

## ビルド手順

① mecab-ipadic-neologd を clone し，NEologd 辞書を構築します。（インストールは不要です。）

```
$ clone git@github.com:neologd/mecab-ipadic-neologd.git
$ cd mecab-ipadic-neologd
$ libexec/make-mecab-ipadic-neologd.sh
```

実行すると，build/ 以下に NEologd 辞書が作成されます。

② janome をクローンし，NEologd 辞書から janome 内包辞書をビルドします。

ビルドには 4GB 程度が必要です。デフォルトでは，2 ワーカープロセスを使ってビルドを行います（並列処理できる箇所のみ）。
ビルドには相当の時間がかかりますので，気長にお待ちください。2017-07-17 の NEologd アップデートでは，Core i5-2300 のデスクトップマシンで1時間弱かかりました。

マルチCPU環境で CPU をフルに使える場合は `ipadic/build.sh` の環境変数 `WORKER_PROCESS=2` の値を空に設定し， `WORKER_PROCESS=` としてください。システムの CPU と同数のワーカープロセスが稼働し，速くビルドが終わります。
ワーカープロセスごとに約 2GB 程度のメモリを消費するので，メモリ使用量に注意してください！ 4 CPU なら 2 x 4 = 8GB 必要です。

```
$ git clone git@github.com:mocobeta/janome.git
$ cd janome
$ cd janome/ipadic
$ ./build.sh <path-to-mecab-ipadic-neologd>/build/mecab-ipadic-2.7.0-20070801-neologd-<YYYYMMDD> utf8
```

③ janome のモジュールを作成します。

PyPI 公開の janome と区別するため，setup.py のモジュール名を変更しておくことをおすすめします。

(例)

```
$ cd ..
$ vi setup.py
...
setup(
    name='Janome-neologd-<neologd-version>',  # name を変更
    version=version,
...
```

```
$ 
```
