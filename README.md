# MALTA2 Corryvreckan School

このディレクトリでは、MALTA2のテストビームデータをCorryvreckanで解析する演習を行います。まずは解析ソフトウェアであるCorryvreckanのインストールから始めましょう。

## Step 0 &emsp;Corryvreckanのインストール

### 1. Corryvreckan本体をclone

インストールしたい自分のPC上のディレクトリに``cd``して、そこでCorryvreckan本体をcloneします。

```
git clone https://gitlab.cern.ch/corryvreckan/corryvreckan.git
```

### 2. ``corry``コマンドのエイリアス設定

``corry``コマンドを毎回フルパスで打たなくていいように、エイリアスを設定します。

```
alias corry="~/corryvreckan/bin/corry"
```
<br>
このままターミナルに打つだけだと、ターミナルを閉じるたびに設定が消えてしまいます。次回以降も``corry``コマンドをそのまま使えるように、``~/.bashrc``(``zsh``を使っている場合は``~/.zshrc``)の末尾に上記の行を追記して、

```
source ~/.bashrc
```
<br>
で設定を反映させておきましょう。

### 3. MALTA2用モジュールをclone

Corryvreckanは標準では色々な検出器には対応していますが、MALTA2の生データを読み込むための``EventLoaderMALTA``モジュールは標準では入っていません。これは今回のためにMALTA2をCorryvreckanにインポートできるように作られた自作モジュールなので、別途cloneして追加します。

```
cd ~/corryvreckan/src/modules
git clone https://github.com/hinallingham/CorryvreckanMALTALoadModule.git
```

### 4. ビルド & インストール

モジュールを追加できたら、Corryvreckan本体をビルドします。新しく追加したモジュールもこの時に一緒に取り込まれるので、モジュールのcloneが終わってから実行してください。

```
cd ~/corryvreckan
mkdir build && cd build
cmake ..
make
make install
```
<br>
エラーなく``make install``まで完了すれば、環境構築は完了です。

## 次のステップ

環境構築ができたら、``training``ディレクトリにある[README](training/README.md)を見ながら演習を進めてください。geometryファイルの作り方から、Prealignment、Alignment、最後にDUTの効率評価まで、一通りの解析の流れを体験できます。

分からないことがあれば hnakamura@quark.hiroshima-u.ac.jp まで気軽に連絡してください。
