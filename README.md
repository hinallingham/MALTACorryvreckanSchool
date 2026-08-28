# MALTA2 School

このリポジトリには、MALTA2 telescopeを題材にした2つのスクールがあります。

- **[corryvreckan](corryvreckan/)**: MALTA2のテストビーム実データをCorryvreckanで解析する演習。
- **[allpix-squard](allpix-squard/)**: Allpix Squaredを使って、実データと同じデータ構造を持つシミュレーションデータを自分で作る演習。作ったデータはそのままcorryvreckanの演習にも使えます。

どちらから始めても構いませんが、初めての場合はまずCorryvreckanのインストールに進んで実データの解析を体験し、その後にallpix-squardでシミュレーション側も体験するのがおすすめです。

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

環境構築ができたら、``corryvreckan/training``ディレクトリにある[README](corryvreckan/training/README.md)を見ながら演習を進めてください。geometryファイルの作り方から、Prealignment、Alignment、最後にDUTの効率評価まで、一通りの解析の流れを体験できます。

分からないことがあれば hnakamura@quark.hiroshima-u.ac.jp まで気軽に連絡してください。

# MALTA2 Allpix Squared School

このディレクトリでは、``allpix``を使用したMALTA2 telescopeのシミュレーションの扱い方を解説していきます。Corryvreckanのスクールが実データの解析だったのに対して、こちらは**実データと同じデータ構造を持つシミュレーションデータを自分で作る**ことが目標です。まずはシミュレーションソフトウェアであるAllpix Squaredのインストールから始めましょう。

## Step 0 &emsp;Allpix Squaredのインストール

### 1. Allpix Squared本体をclone

インストールしたい自分のPC上のディレクトリに``cd``して、そこでAllpix Squared本体をcloneします。

```
git clone https://gitlab.cern.ch/allpix-squared/allpix-squared.git
```

### 2. ``allpix``コマンドのエイリアス設定

``allpix``コマンドを毎回フルパスで打たなくていいように、エイリアスを設定します。

```
alias allpix="~/allpix-squared/bin/allpix"
```
<br>
このままターミナルに打つだけだと、ターミナルを閉じるたびに設定が消えてしまいます。次回以降も``allpix``コマンドをそのまま使えるように、``~/.bashrc``(``zsh``を使っている場合は``~/.zshrc``)の末尾に上記の行を追記して、

```
source ~/.bashrc
```
<br>
で設定を反映させておきましょう。

### 3. MALTA2用モジュールをclone

Allpix Squaredは標準では色々な検出器のシミュレーションに対応していますが、シミュレーション結果を実際のMALTA2 DAQ(MaltaMultiDAQ)と同じデータ構造で書き出すための``Malta2TreeWriter``モジュールは標準では入っていません。これは今回のために作られた自作モジュールなので、別途cloneして追加します。

```
cd ~/allpix-squared/src/modules
git clone git@github.com:hinallingham/Allpix2_likeMALTA2Behavior.git Malta2TreeWriter
```

### 4. ビルド & インストール

モジュールを追加できたら、Allpix Squared本体をビルドします。新しく追加したモジュールもこの時に一緒に取り込まれるので、モジュールのcloneが終わってから実行してください。Geant4とROOTのインストールが事前に必要です。

```
cd ~/allpix-squared
mkdir build && cd build
cmake ..
make
make install
```
<br>
エラーなく``make install``まで完了すれば、環境構築は完了です。

## 次のステップ

環境構築ができたら、``allpix-squard/training``ディレクトリにある[README](allpix-squard/training/README.md)を見ながら演習を進めてください。検出器モデルの作り方から、geometryの作成、ビームと物理過程の設定、センサー内の電荷輸送とデジタイズ、そして最後にCorryvreckan向けの出力までの一連の流れを体験できます。

作ったシミュレーションデータは、そのまま``corryvreckan/training``の演習にも使えます。実データの代わりに自分で作ったデータでPrealignment・Alignmentを試して、geometryに仕込んだmisalignmentの値をどれだけ正しく復元できるか確認してみるのもおすすめです。

分からないことがあれば hnakamura@quark.hiroshima-u.ac.jp まで気軽に連絡してください。
