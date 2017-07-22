v0.3.3 で，mmap サポートと辞書ビルドの並列化を行い，NEologd 辞書を内包した janome をビルドできるようになりました。NEologd の更新頻度やデータサイズを考慮すると，ビルドした janome を公開するのは現実的ではないので，ビルド手順のみ公開します。制限・留意事項を了解のうえ，よければお試しください。

## 制限・留意事項

- 非公式＆実験的な試みです。ここに記載の手順ではビルドできなくなったり，環境によっては動作しない可能性があります。
- ビルドには，相当の CPU 時間とメモリを消費します。
- ビルドした janome パッケージは 200 MB 程度になります。（2017-07-17 の NEologd でビルドした場合です。NEologd のエントリが増えるに従い，パッケージサイズは大きくなります。）
- 解析時には，1 GB 程度のメモリが必要です。また， PyPI 公開の janome を使う場合より解析が遅くなります。
- 解析時， [mmap](https://docs.python.jp/3/library/mmap.html) を使います。GAE や Heroku など PaaS 環境では動かないかもしれません。
- ビルドは Python 2 / 3 いずれでも行なえますが，Python 3 でビルドした場合は Python 2 では動きません。Python 2 でビルドした場合は Python 3 でも動作します。

## インストール要件

Python 2.7 または Python 3.3 以上が必要です。

それ以外に必要なソフトウェアについては [mecab-ipadic-neologd](https://github.com/neologd/mecab-ipadic-neologd) の要件を参照してください。おそらく mecab 本体は不要なはず...。

## ビルド手順

① mecab-ipadic-neologd を clone し，NEologd 辞書を make します。インストールの必要はありません。

```
$ clone git@github.com:neologd/mecab-ipadic-neologd.git
$ cd mecab-ipadic-neologd
$ libexec/make-mecab-ipadic-neologd.sh
```

実行すると，mecab-ipadic-neologd/build/ 以下に NEologd 辞書が作成されます。

② janome を clone し，①で作成した NEologd 辞書から janome 内包辞書をビルドします。

デフォルトでは，2 ワーカープロセスを使ってビルドを行います（並列処理できる箇所のみ，マルチプロセスで実行します）。ビルドには 4GB 程度が必要です。ビルドには時間がかかりますので，気長にお待ちください。2017-07-17 の NEologd アップデートでは，Core i5-2300 のデスクトップマシンで1時間弱かかりました。

※ マルチコア環境で CPU をフルに使える場合は `ipadic/build.sh` の環境変数 `WORKER_PROCESS=2` の値を空に設定し， `WORKER_PROCESS=` としてください。システムの CPU と同数のワーカープロセスが稼働し，速くビルドが終わります。
ワーカープロセスごとに約 2GB 程度のメモリを消費するので，メモリ使用量に注意してください！ 4 CPU なら 2 x 4 = 8GB 必要です。

```
$ git clone git@github.com:mocobeta/janome.git
$ cd janome
$ cd janome/ipadic
$ ./build.sh <path-to-mecab-ipadic-neologd>/build/mecab-ipadic-2.7.0-20070801-neologd-<YYYYMMDD> utf8
```

### ③ janome のパッケージを作成します。

PyPI 公開の janome と区別するため，setup.py のモジュール名を変更しておくことをおすすめします。

```
$ cd <janome-repo>
$ vi setup.py
...
setup(
    name='Janome-neologd-<neologd-version>',  # name を変更
    version=version,
...
```

パッケージを作成します。少し（5分程度）時間がかかるので気長にお待ちください。dist/ 以下にパッケージができていれば成功です。 :100: 

```
$ python setup.py sdist
$ ls dist/
Janome-neologd-20170717-0.3.4.dev1.tar.gz
```

## インストール

作成したパッケージを pip でインストールします。普通にインストールするとかなり時間がかかってしまうため， `--no-compile` オプションをつけてコンパイルし，インストール後に必要なモジュールのみコンパイルしてください（下記実行例を参照）。

（例）

```
$ python3.6 -m venv venv36
$ source venv36/bin/activate
$ pip install janome/dist/Janome-neologd-20170717-0.3.4.dev1.tar.gz --no-compile
$ python -c "from janome.tokenizer import Tokenizer; Tokenizer(mmap=True)"
```