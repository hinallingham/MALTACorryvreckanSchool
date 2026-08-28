# MALTA2 Allpix Squared School

最初に、このREADMEを読みながら``../school/allpix-squard/training``の``model``、``geometry``、``config``の空白になっているパラメータに答えを記入してください。また、このREADMEでは補うことができないこともあるのでAllpix Squaredの公式マニュアルを辞書代わりに読むのもいいかもしれません。分からないことがあれば hnakamura@quark.hiroshima-u.ac.jp に連絡してください。

Corryvreckanのスクール(``../corryvreckan``)では、実際にビームテストで取得したMALTA2の実データを解析しました。今回のAllpix Squaredのスクールでは逆に、**実データと同じデータ構造を持つシミュレーションデータを自分で作る**ことを目標にします。Allpix Squaredは、検出器にどんな粒子がどう当たり、センサーの中でどう電荷が集められ、最終的にどんなピクセルヒットになるかをGeant4ベースでシミュレーションするソフトウェアです。作ったシミュレーションデータは、そのままCorryvreckanスクールのtraining用データとしても使えます。

## Step 1 &emsp;検出器モデルの作り方

Corryvreckanのgeometryファイルでは、検出器を``pixel_pitch``や``number_of_pixels``といった数値だけで扱っていました。Allpix Squaredではその一歩手前、**検出器そのものがどんな物質でできていて、どんな形をしているか**を定義する必要があります。これが検出器モデル(model)ファイルです。

まず
<br>
```
cd ~/school/allpix-squard/training/model
```
<br>
で作業場に移動します。このディレクトリの中に``MALTA2.conf``というファイルがあると思うのでそれを開きます。

modelファイルはgeometryファイルと違って検出器ごとのセクション分けはなく、ファイル全体で1つの検出器の種類(モデル)を定義します。``[implant]``、``[support]``のようなセクションは、センサーの中の特定の構造(電荷を集める領域や、支持基板)を表しています。

``MALTA2.conf``の中で既に埋まっているパラメータの意味も含めて、一通り整理すると以下のようになります。

| パラメータ | 意味 |
| --- | --- |
| ``type`` | センサーの構造の種類。モノリシック(センサーと読み出し回路が同じ基板上にある)な検出器なら``"monolithic"``を使います。 |
| ``geometry`` | ピクセル検出器なら``"pixel"``。 |
| ``number_of_pixels`` | ピクセル数(column方向, row方向の2成分)。 |
| ``pixel_size`` | 1ピクセルのサイズ(column方向, row方向の2成分)。 |
| ``sensor_thickness`` | センサー(電荷を集める活性層)の厚み。 |
| ``sensor_excess_top/bottom/left/right`` | ピクセル行列の端から、センサーの物理的な端までの余白。 |
| ``chip_thickness`` | 読み出しチップの厚み(モノリシックでない検出器で使用。ここではコメントアウトされています)。 |
| ``[implant]`` | ピクセルごとに電荷を実際に集める領域(インプラント)の形と大きさ。 |
| ``[support]`` | センサーを支えるPCBなどの支持材の情報。トラックが通過する材質量(多重散乱)にも影響します。 |

ここで、``MALTA2.conf``の中の空欄になっているパラメータを一つずつ見ていきましょう。

**1. ``number_of_pixels``、``pixel_size``**
<br>
Corryvreckanのスクールで既に``pixel_pitch``と``number_of_pixels``をMALTA2チップのデータシートから調べたはずです。それと同じ値を、それぞれ``column方向の値 row方向の値``の順に(こちらはカンマではなくスペース区切りであることに注意)単位付きで書き込んでください。

**2. ``sensor_thickness``**
<br>
MALTA2センサーの活性層(電荷を収集する部分)の厚みです。MALTA2はCMOSプロセスで作られたモノリシックセンサーで、薄いエピタキシャル層(epitaxial layer)を使っています。データシートや仕様書を調べて、適切な値(``um``単位)を書き込んでください。この値が大きいほど1粒子あたりに落とすエネルギー(電荷)は大きくなりますが、その分センサー自体の材質量も増えて多重散乱も大きくなる、というトレードオフがあることも覚えておいてください。

全ての空欄を埋め終わったら、``MALTA2.conf``を保存してStep 2に進みましょう。

## Step 2 &emsp;Geometryの作り方

検出器モデルができたので、次はその検出器を実験室のどこに、どんな向きで置くかを定義します。これはCorryvreckanのgeometryファイルとほぼ同じ考え方ですが、Allpix Squared側では実際にシミュレーションで使う「真の」位置・角度を定義する点が違います。この真の位置に、後で(自分が)Corryvreckanのアライメントで復元することになる小さなズレ(misalignment)をあらかじめ仕込んでおく、というのが今回のシミュレーションの狙いです。

```
cd ~/school/allpix-squard/training/geometry
```
<br>
で作業場に移動し、``3malta.conf``を開きます。

``[MALTA2_0]``、``[MALTA2_1]``、``[MALTA2_2]``という3つのセクションがあり、それぞれ``position``のZ成分だけが空欄になっていることに気づくと思います。X, Y成分にはすでに小さな値(``0.052um``や``145.28um``など)が入っていますが、これは意図的に仕込まれた微小なmisalignmentなので、そのままにしておいてください。``orientation``も同様に、微小な傾きのmisalignmentが既に入っています。

``[MALTA2_2]``の``position``は既に``-185.63um,124.07um,2.54cm``と、Z成分まで埋まっています。Corryvreckanのスクールで学んだのと同じように、3枚のMALTAセンサーが実際にビームライン上でどのように並んでいるか(間隔やどこを原点にするか)を思い出して、``[MALTA2_0]``と``[MALTA2_1]``の``position``のZ成分を埋めてください。コメントアウトされている``#position = 0um, 0um, ...``の行が、misalignmentを含まない「理想的な」位置のヒントになっています。

全ての空欄を埋め終わったら、``3malta.conf``を保存してStep 3に進みましょう。

## Step 3 &emsp;ビームと物理過程の設定

ここからは``config/Allpix_tel_3malta.conf``を編集していきます。このファイルが、シミュレーション全体の流れ(モジュールのパイプライン)を定義するメインの設定ファイルです。

```
cd ~/school/allpix-squard/training/config
```
<br>
で作業場に移動し、``Allpix_tel_3malta.conf``を開きます。

まず``[Allpix]``セクションと``[DepositionGeant4]``セクションを見てみましょう。``[Allpix]``はシミュレーション全体の設定、``[DepositionGeant4]``はGeant4を使ってビーム粒子を実際に検出器に打ち込み、エネルギーを落とす(deposit)過程を担当するモジュールです。

| パラメータ | 意味 |
| --- | --- |
| ``model_paths`` | Step 1で作った検出器モデルファイルが入っているディレクトリへのパス。 |
| ``detectors_file`` | Step 2で作ったgeometryファイルへのパス。 |
| ``number_of_events`` | シミュレーションするイベント(粒子)の数。 |
| ``multithreading``、``workers`` | 並列処理の設定。 |
| ``output_directory``、``root_file`` | Allpix自体の出力先ディレクトリとファイル名。 |
| ``physics_list`` | Geant4がどの物理過程(電磁相互作用、ハドロン相互作用など)を考慮するかのセット。 |
| ``particle_type`` | 入射粒子の種類。 |
| ``source_energy`` | 入射粒子のエネルギー。 |
| ``source_position`` | ビームが生成される位置(X, Y, Z)。 |
| ``source_type`` | ビームの空間分布の種類。``"beam"``は指定した位置から特定の方向に細く飛ばすタイプ。 |
| ``beam_size``、``beam_divergence`` | ビームの広がりと発散角。 |
| ``beam_direction`` | ビームが進む方向(単位ベクトル)。 |
| ``number_of_particles`` | 1イベントあたりに発生させる粒子数。 |

空欄を一つずつ埋めていきましょう。

**1. ``model_paths``、``detectors_file``**
<br>
それぞれStep 1、Step 2で作ったファイルへの相対パスを指定します。今のファイル(``training/config/Allpix_tel_3malta.conf``)から見て、``training/model``や``training/geometry``がどこにあるか考えて、パスを書き込んでください。

**2. ``number_of_events``**
<br>
今回は動作確認が目的なので、大きすぎない値(数百から数千程度)にしておくと、待ち時間を抑えつつ後で確認するヒストグラムにもある程度の統計を持たせられます。

**3. ``particle_type``、``source_energy``**
<br>
Corryvreckanのスクールで扱った実データや、この``school``ディレクトリで繰り返し出てくる``3GeV``というキーワードを思い出してください。MALTA2テレスコープのビームテストで実際に使われている入射粒子の種類とエネルギーを書き込みます(``particle_type``はGeant4の粒子名で、電子なら``"e-"``のように指定します)。

**4. ``source_position``**
<br>
既に``0 0``まで書かれていて、Z成分だけが空欄です。ビームがGeometryで定義した3枚の検出器(Z座標はStep 2で``-25.4mm``〜``25.4mm``程度の範囲になっているはずです)に当たる前の、十分手前の位置から出発する必要があります。単位も含めて、適切なZ座標を書き込んでください(例えば``-400mm``のように、検出器より十分手前の値)。

**5. ``beam_direction``**
<br>
ビームが進む方向を単位ベクトルで指定します。Step 2で検出器をZ軸に沿って並べ、``source_position``でビームをZ軸のマイナス側から出発させたので、ビームがどちらの方向(X, Y, Zのどの軸方向)に進めば検出器に当たるか考えて書き込んでください。

全ての空欄を埋め終わったら、Step 4に進みましょう(まだ実行はしません)。

## Step 4 &emsp;センサー内の電荷輸送とデジタイズ

粒子が検出器に落としたエネルギーは、まだ「シリコンの中にできた電子・正孔対」でしかありません。ここから実際に電極まで電荷を運び(``GenericPropagation``)、ピクセルに電荷を割り振り(``SimpleTransfer``)、電子回路のノイズや閾値を考慮して最終的なヒットに変換する(``DefaultDigitizer``)、という一連の流れがあります。その前段階として、センサー内部の電場(``ElectricFieldReader``)とドーピング分布(``DopingProfileReader``)も必要です。

| パラメータ | 意味 |
| --- | --- |
| ``bias_voltage``(``ElectricFieldReader``) | センサーにかける逆バイアス電圧。空乏層を広げ、電荷収集を速くするために必要です。 |
| ``doping_concentration``(``DopingProfileReader``) | 基板のドーピング濃度。符号がp型/n型を表します。 |
| ``propagate_electrons``(``GenericPropagation``) | 電子を電荷キャリアとして輸送するかどうか。``false``にすると正孔(hole)側を輸送します。 |
| ``threshold``(``DefaultDigitizer``) | この電荷量(電子数)を超えたピクセルだけがヒットとして記録されます。 |
| ``electronics_noise``(``DefaultDigitizer``) | 読み出し回路のノイズの大きさ(電子数換算)。 |

空欄を一つずつ埋めていきましょう。

**1. ``bias_voltage``**
<br>
逆バイアスなので符号に注意してください。``doping_concentration``が既に負の値(p型基板を表す)になっていることも参考に、適切な符号と大きさ(``V``単位)を考えて書き込んでください。大きすぎると空乏化が過剰になったりセンサーが壊れたりしますし、小さすぎると電荷収集が遅く不完全になります。

**2. ``propagate_electrons``**
<br>
MALTA2はn-in-p(p型基板の上にn型のインプラントを作る)構造のモノリシックセンサーで、シグナルとして読み出すのは電子側です。``true``/``false``のどちらにすべきか考えて書き込んでください。

**3. ``threshold``、``electronics_noise``**
<br>
この2つは独立には決められません。``threshold``が``electronics_noise``に対して小さすぎると、ノイズだけでピクセルが閾値を超えてしまい、偽のヒット(ノイズヒット)が大量に発生してしまいます。逆に大きすぎると、本当に粒子が通過したピクセルまで拾えなくなってしまいます。一般的には、閾値をノイズの標準偏差の数倍程度に設定します。この関係を踏まえて、両方とも電子数(``e``)の単位で書き込んでください。

全ての空欄を埋め終わったら、Step 5に進みましょう。

## Step 5 &emsp;出力の設定 — Corryvreckanへのバトンタッチ

最後に、シミュレーション結果をどう出力するかを設定します。``[DetectorHistogrammer]``はAllpix自身の確認用プロットを作るモジュールなので、既に全て埋まっています。ここで空欄になっているのは``[Malta2TreeWriter]``と``[CorryvreckanWriter]``です。

- ``[Malta2TreeWriter]``: シミュレーション結果を、**実際のMALTA2 DAQが出力するのと同じデータ構造**(``run_XXXXXX_N.root``)で書き出すモジュールです。これがあるおかげで、シミュレーションデータをCorryvreckanの``EventLoaderMALTA``でそのまま読み込めます。
- ``[CorryvreckanWriter]``: Corryvreckan独自のフォーマット(イベント・ピクセル・MCParticleの情報を含む)で書き出すモジュールです。こちらは``FileReader``モジュールで読み込む形式で、MCの真の情報(飛跡の真値など)も一緒に保存されるので、シミュレーションの答え合わせに使えます。

空欄を一つずつ埋めていきましょう。

**1. ``run_number``**(``Malta2TreeWriter``)
<br>
書き出すデータのrun番号です。もしこの後Corryvreckanのtraining用データディレクトリ(``../corryvreckan/training/data``)に実データと混ぜて置くことを考えているなら、既存のrun番号と衝突しない番号を選んでください。

**2. ``trigger_detectors``**(``Malta2TreeWriter``)
<br>
実際のMALTA2テレスコープでは、3枚のうちどれとどれの同時ヒットをトリガー(データ収集のきっかけ)として使っているか思い出してください。Step 2のgeometryで、DUTの位置に相当するのはどの検出器で、テレスコープの両端(トリガーに使う側)はどれか考えて、2枚の検出器名を``"MALTA2_0", "MALTA2_2"``のように指定してください。

**3. ``file_name``、``geometry_file``**(``CorryvreckanWriter``)
<br>
出力する``.root``ファイルと、自動生成されるgeometryファイル(``.conf``)の保存先です。Corryvreckanのtrainingディレクトリ(``../../corryvreckan/training``)の中の、それぞれ適切な場所(データはdataディレクトリへ、geometryファイルはgeometryディレクトリへ)を指す相対パスを、今のファイルの場所から考えて書き込んでください。ファイル名は``corryvreckan_Tel_3GeV_3.root`` / ``corryvreckan_Tel_3GeV_3.conf``のように、拡張子以外を揃えておくと分かりやすいです。

**4. ``reference``、``dut``**(``CorryvreckanWriter``)
<br>
これはCorryvreckanのスクールで学んだ``role``の考え方そのものです。3枚のうちどれを``reference``(基準検出器)に、どれを``dut``(解析対象)にするか、Step 2・Step 3で決めたgeometryの並びを踏まえて指定してください。

### 実行して確認する

全ての空欄を埋め終わったら、実行してみましょう。

```
allpix -c Allpix_tel_3malta.conf
```

実行が終わると、``output_directory``に指定したディレクトリに``Allpix_Tel.root``が、``Malta2TreeWriter``で指定した名前で``run_XXXXXX_0.root``・``run_XXXXXX_1.root``・``run_XXXXXX_2.root``(検出器3枚分)が、そしてStep 5で指定したパスに``CorryvreckanWriter``の``.root``と``.conf``ができているはずです。

まず``Allpix_Tel.root``をROOTで開いて確認しましょう。

```
root -l ../output/Allpix_Tel.root
```
<br>
```
new TBrowser
```
<br>
でファイルブラウザを開き、``DetectorHistogrammer``の中にある``deposited_charge``(タイトルは``Deposited Charge``)というヒストグラムを検出器ごとに見てください。3GeVの電子(最小電離粒子とみなせます)がStep 1で決めた厚みのシリコンを通過したときに落とすエネルギー(電荷)に対応する、0より大きいどこかにピークを持つ分布になっていれば、``[DepositionGeant4]``から``[GenericPropagation]``までの電荷生成・輸送が正しく機能しています。もしヒストグラムが空だったり、明らかにおかしい値(異常に大きい/小さい)にピークがある場合は、``source_energy``や``bias_voltage``、``sensor_thickness``の設定を見直してみてください。

次に、``run_XXXXXX_0.root``をROOTで開き、Corryvreckanのスクールで扱った実データのファイル(``run_000027_0.root``など)と中身(ツリー名やブランチ構成)を見比べてみてください。同じ構造になっていれば、Step 5の``Malta2TreeWriter``が正しく機能している証拠です。

最後に、このシミュレーションで作ったデータを使って、実際にCorryvreckanのスクール(``../../corryvreckan/training``)のStep 1〜4を、実データの代わりに**自分で作ったこのシミュレーションデータ**でもう一度やってみましょう。``base_path``を今回``Malta2TreeWriter``で出力したディレクトリに向け、``run_number``をStep 5で指定した番号にすれば、同じ手順でPrealignment・Alignmentが実行できるはずです。Step 2でgeometryファイルに仕込んだmisalignmentの値と、Alignmentの結果得られた``position``・``orientation``の補正値を見比べて、近い値になっていれば、Corryvreckanのアライメントが正しく機能していることをシミュレーションレベルで確認できたことになります。

---

お疲れ様でした!これでMALTA2テレスコープのシミュレーションを、検出器モデルの定義からgeometryの作成、ビームと物理過程の設定、センサー内の電荷輸送とデジタイズ、そして最後にCorryvreckan向けの出力までの一連の流れを一通り体験したことになります。

今回のテンプレートで使ったモジュールはAllpix Squaredのごく一部でしかありません。公式マニュアル(特にModulesの章)には、他の電荷輸送モデル(``TransientPropagation``など)や、ノイズマップを考慮したデジタイザ(``CSADigitizer``など)、可視化モジュール(``VisualizationGeant4``)など、他にもたくさんのモジュールが載っているので、自分のやりたいシミュレーションに合わせて探してみてください。

また、``Malta2TreeWriter``のように、既存のモジュールだけで足りない場合は自分でモジュールを作ってしまうという手もあります。モジュールの作り方は公式マニュアルのDevelopment/Modulesの章にまとまっているので、興味があれば挑戦してみてください。

分からないことがあれば、最初に書いた通り hnakamura@quark.hiroshima-u.ac.jp まで気軽に連絡してください。
