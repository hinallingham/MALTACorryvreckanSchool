# MALTA2 Corryvreckan School

最初に、このREADMEを読みながら``../school/corryvreckan/training``の　``config``や``geometry``の空白になっているパラメータに答えを記入してください。また、このREADMEでは補うことができないこともあるのでCorryvreckanの公式マニュアルを辞書代わりに読むのもいいかもしれません。分からないことがあれば hnakamura@quark.hiroshima-u.ac.jp に連絡してください。


## Step 1 &emsp;Geometryの作り方

Corryvreckanで解析するためには最初にソフトウェアに解析する世界を教える必要があります。それがgeometryファイルです。これは、解析したい実験室の情報やどのような検出器を使用するのかなどの情報を要請します。

まず
<br>
```
cd ~/school/correvreckan/training/geometry
```
<br>
で作業場に移動します。このディレクトリの中に``template_init.conf``というファイルがあると思うのでそれを開きます。
<br>
さて、まずは``pixel_pitch``にMALTA2におけるそれの値と単位を書き込みましょう。
<br>

geometryファイルは``[MALTA_0]``のように検出器ごとにセクションが分かれていて、その中に`key = value`の形でパラメータを書いていく形式になっています。単位を持つ値(長さや角度など)は必ず単位を明記してください(例: ``25.4mm``、``-0deg``)。単位を書かないとCorryvreckanはデフォルトの単位(長さは``mm``、角度は``rad``)で解釈してしまうので、意図しない値になってしまいます。

``template_init.conf``の中で既に埋まっているパラメータの意味も含めて、一通り整理すると以下のようになります。

| パラメータ | 意味 |
| --- | --- |
| ``coordinates`` | センサー内のローカル座標系の種類。基本的に``"cartesian"``(直交座標系)を使います。 |
| ``position`` | ワールド座標系におけるセンサー中心の位置(X, Y, Z)。 |
| ``orientation_mode`` | ``orientation``で指定する3つの角度をどの順番・軸で適用するか(``"xyz"``, ``"zyx"``, ``"zxz"``)。 |
| ``orientation`` | センサーの傾き(オイラー角)。 |
| ``type`` | 検出器の種類を表す文字列(ここでは``"MALTA2"``)。 |
| ``pixel_pitch`` | 1ピクセルのサイズ(column方向, row方向の2成分)。 |
| ``number_of_pixels`` | ピクセル数(column方向, row方向の2成分)。 |
| ``spatial_resolution`` | 検出器の位置分解能(column方向, row方向)。トラック fitting の際の重み付けに使われます。 |
| ``time_resolution`` | 検出器の時間分解能。相対的な時間カットを使う解析で必要になります。 |
| ``role`` | その検出器がセットアップの中でどういう役割を持つか(後述)。 |
| ``material_budget`` | センサー(+支持材)の放射長に対する割合。トラックの多重散乱を計算するのに使われます。 |

ここで、``template_init.conf``の中の空欄になっているパラメータを一つずつ見ていきましょう。

**1. ``position``のZ成分(``MALTA_0``, ``MALTA_1``)**
<br>
``position``はセンサー中心のワールド座標(X, Y, Z)です。``MALTA_2``は既に``0mm, 0mm, 25.4mm``と埋まっています。3枚のMALTAセンサーが実際にビームライン上でどのように並んでいるか(間隔やどこを原点にするか)を考えて、``MALTA_0``と``MALTA_1``のZ座標を埋めてください。X, Yは3枚とも同じ(0mm, 0mm)で構いません。

**2. ``pixel_pitch``(``MALTA_0``, ``MALTA_1``, ``MALTA_2``)**
<br>
先ほど説明した通り、1ピクセルの物理的なサイズです。``column方向の値, row方向の値``の順に、単位付きで2つ書きます(例: ``55um, 55um``)。MALTA2チップの仕様書やデータシートを確認して、正しい値を調べて埋めてください。

**3. ``spatial_resolution``(``MALTA_0``, ``MALTA_1``, ``MALTA_2``)**
<br>
検出器の位置分解能です。これも``pixel_pitch``と同様に2成分で指定します。もし何も指定しなければCorryvreckanは自動的に``pixel_pitch / sqrt(12)``という式(ピクセル内で一様にヒットが分布すると仮定した場合の標準偏差)をデフォルト値として使いますが、今回は``pixel_pitch``を埋めた後に、この式を使って自分で計算した値を明示的に書き込んでみましょう。

**4. ``role``(``MALTA_0``, ``MALTA_1``)**
<br>
``role``は、その検出器がセットアップの中でどんな役割を持つかを指定するパラメータで、以下のいずれかを指定できます。

- ``reference``(または``ref``): アライメントや相関プロットの基準となる検出器。
- ``dut``: Device Under Test。トラッキングには使わず、解析対象として扱う検出器。
- ``auxiliary``(または``aux``): TLUのようにタイミング情報などの補助的な情報のみを提供する検出器。
- ``passive``: 物質(散乱体)としてのみトラッキングに使われ、データは読み込まれない検出器。
- ``none``(デフォルト): 上記のどれでもなく、普通にトラッキングに使われる検出器。

重要なルールとして、**セットアップの中には必ずちょうど1台の``reference``検出器が必要**です。``MALTA_2``にはそもそも``role``の行がありませんが、これは行を省略すると自動的に``none``(デフォルト)として扱われるからです。今回のセットアップで``MALTA_0``と``MALTA_1``のどちらか(あるいは両方)にどの``role``を与えるべきか、上のルールを踏まえて考えて埋めてみてください。

全ての空欄を埋め終わったら、``template_init.conf``を保存してStep 2に進みましょう。

## Step 2 &emsp;Prealignmentの実行

Step 1で作ったgeometryファイルは、あくまで自分たちが測ったり見積もったりした「だいたいの」検出器の位置です。実際には設置誤差などがあるので、データそのものを使ってX, Y方向の位置のズレを補正してあげる必要があります。これを行うのが``Prealignment``モジュールです。

``Prealignment``モジュールは、基準検出器(``role = reference``にした検出器)と他の検出器のヒットクラスターの位置を比較し、そのズレ(相関のピーク位置)を計算して、各検出器の position のX, Yを補正した新しいgeometryファイルを書き出してくれます。回転方向(``orientation``)は補正されず、あくまで平行移動のみです。この後に行う本格的な``Alignment``モジュール(回転も含めた精密なアライメント)の前段階として使われます。

```
cd ~/school/corryvreckan/training/config
```
<br>
で作業場に移動し、``template_prealign.conf``を開きます。

このファイルも空欄だらけなので、一つずつ埋めていきましょう。

**1. ``detectors_file``**
<br>
入力として使うgeometryファイルです。Step 1で埋めた``template_init.conf``へのパスを指定します(例: ``"../geometry/template_init.conf"``)。

**2. ``detectors_file_updated``**
<br>
Prealignmentの結果、位置が補正された新しいgeometryファイルの出力先です。元のファイルを上書きしないように、別の名前(例: ``"../geometry/template_prealign.conf"``)で保存するようにしましょう。

**3. ``output_directory``**
<br>
ヒストグラムなどの解析結果を出力するディレクトリです。``../output``のように、``training/output``ディレクトリを指すパスを指定してください。

**4. ``detector_names``**
<br>
解析に使う検出器の名前を指定します。geometryファイルの``[MALTA_0]``のようなセクション名と一致させる必要があるので、``"MALTA_0", "MALTA_1", "MALTA_2"``を指定します。

**5. ``base_path``**
<br>
生データが置いてあるディレクトリへのパスです。``training/data``は空なので、実際のデータが置いてある共有ディレクトリのパスを指定する必要があります。担当の先生かこのREADME冒頭のメールアドレス宛に、使うべきデータの場所を確認してください。

**6. ``run_number``**
<br>
解析するランの番号です。指定された``base_path``の中にどんなランのデータがあるか確認して、自分が解析するランの番号を書き込んでください。

**7. ``charge_weighting``**(``Clustering4D``)
<br>
クラスタリングの際に、電荷で重み付けした重心を使うか(``true``)、単純な算術平均を使うか(``false``)を指定します。MALTA2から電荷に相当する有効な情報(ToTなど)が得られているかどうかを考えて、どちらが適切か判断してみましょう。

**8. ``method``**(``Prealignment``)
<br>
X, Yのズレをどうやって計算するかを指定するパラメータで、``"mean"``(相関ヒストグラムの平均)、``"maximum"``(ヒストグラムの最大値のbin)、``"gauss_fit"``(ガウシアンフィットの平均)のいずれかを指定できます。今回はこの後ガウシアンフィットの結果を確認するので、``method = "gauss_fit"``としてください。

### 実行して確認する

空欄を埋め終わったら実行してみましょう。

```
corry -c template_prealign.conf
```

``method = "gauss_fit"``にしていると、実行中のログに各検出器(reference以外)について
<br>
```
Move in x by = ...  , and in y by = ...
Detector position after shift in x = ...  , and in y = ...
```
<br>
のような行が表示されます。これが、相関ヒストグラムをガウシアンフィットして得られたX, Y方向のズレ(シフト量)と、それを元のpositionに足した後の新しいpositionです。

次に、実際にガウシアンフィットがうまくいっているかをヒストグラムで確認しましょう。``output_directory``に指定したディレクトリにできた``template_prealign.root``をROOTで開きます。

```
root -l ../output/template_prealign.root
```
<br>
```
new TBrowser
```
<br>
でファイルブラウザを開き、``Prealignment`` → 各検出器名(``MALTA_0``や``MALTA_2``など、reference以外)のフォルダの中にある``correlationX``、``correlationY``というヒストグラムをダブルクリックして表示してください。ヒストグラムが単峰の山型(ガウス分布)になっていて、赤い線(フィット関数)がその山にきちんと重なっていれば、ガウシアンフィットが正しくできていると言えます。もしヒストグラムが平坦だったり、複数の山があったり、フィットの線が山からずれていたりする場合は、``Clustering4D``や``EventLoaderMALTA``の設定(時間カットなど)を見直す必要があるかもしれません。

最後に、フィットがうまくいっていることを確認できたら、先ほどログに表示された``Detector position after shift``の値と、``detectors_file_updated``で指定したファイル(例: ``template_prealign.conf``)の中の各検出器の新しい``position``のX, Y成分を見比べてください。両者が一致していれば、Prealignmentモジュールが相関ヒストグラムのガウシアンフィットの結果を正しくgeometryファイルに反映できていることが確認できたことになります。確認ができたら次のステップ(本格的なAlignment)に進みましょう。

## Step 3 &emsp;Alignmentの実行(AlignmentMillepede)

Prealignmentで補正したのはX, Yの平行移動だけで、しかも「基準検出器との相関のピーク位置を合わせる」という簡易的な方法でした。回転(``orientation``)のズレやZ方向の情報は考慮されていません。そこで、実際に3枚の検出器を貫くトラック(飛跡)を再構成し、そのトラックの残差(residual)が最小になるように位置と角度を同時にフィットするのが``AlignmentMillepede``モジュールです。

```
cd ~/school/corryvreckan/training/config
```
<br>
で作業場に移動し、``template_align.conf``を開きます。Prealignmentのときと比べて、パイプラインに新しいモジュールが3つ増えていることに気づくと思います。

- ``[Correlations]``: Prealignmentのときと同様に、基準検出器との相関ヒストグラムを作るモジュールです。パラメータは全てデフォルトで問題ないので、セクションを書くだけ(中身は空でOK)で有効になります。Alignment前後でこの相関がどう変化するかを見比べるのに使えます。
- ``[Tracking4D]``: クラスターを繋いでまっすぐな飛跡(トラック)を作るモジュールです。``AlignmentMillepede``はこのトラックの情報を使って位置・角度を調整するので、Trackingは必須の前段階になります。
- ``[AlignmentMillepede]``: Trackingで作られたトラックの残差(トラックとクラスターのズレ)が最小になるように、各検出器の位置・角度を反復的にフィットして求めるモジュールです。

モジュールはファイルの上から順番に実行されるので、``EventLoaderMALTA`` → ``Clustering4D`` → ``FilterEvents`` → ``Correlations`` → ``Tracking4D`` → ``AlignmentMillepede``という順序になっていることも確認しておいてください。

それでは空欄を埋めていきましょう。

**1. ``detectors_file``**
<br>
入力のgeometryファイルです。今回はStep 2で作った、Prealignment済みのgeometryファイル(例: ``"../geometry/template_prealign.conf"``)を指定します。生の``template_init.conf``ではなく、既にX, Yを補正した方を使うことに注意してください。

**2. ``detectors_file_updated``**
<br>
Alignment後の最終的なgeometryファイルの出力先です。上書きしないように、また別の名前(例: ``"../geometry/template_align.conf"``)にしましょう。

**3. ``base_path``**
<br>
既に``"..//data"``と書かれていますが、スラッシュが2つ続いているのはおそらくタイプミスです。Prealignmentのときにbase_pathとして指定したのと同じ、実データが置いてある共有ディレクトリのパスに直してください。

**4. ``run_number``**
<br>
Prealignmentのときと同じランを解析するので、同じラン番号を書き込みます。

**5. ``charge_weighting``**(``Clustering4D``)
<br>
Prealignmentのときに決めたのと同じ考え方で、``true``/``false``を決めて書き込んでください(基本的にはStep 2と同じ設定にするのが自然です)。

**6. ``track_model``**(``Tracking4D``)
<br>
トラックのフィットに使うモデルです。散乱を無視した単純な直線フィット``"straightline"``と、多重散乱まで考慮する``"gbl"``(General Broken Lines)が選べます。今回はまず``"straightline"``を使ってみましょう。

**7. ``require_detectors``**(``Tracking4D``)
<br>
ここに名前を指定した検出器は、必ずクラスターを持っていないとそのトラックが採用されなくなります(例: ``"MALTA_0", "MALTA_2"``のように指定すると、その2枚に必ずヒットがあるトラックだけが使われます)。3枚のうちどの検出器を必須にするか(例えば両端の2枚を必須にしてレバーアームを長く保つ、など)を考えて、2つ指定してみてください。

**8. ``min_hits_on_track``**(``Tracking4D``)
<br>
トラックとして採用するために必要な、最低ヒット枚数です。デフォルトは``6``ですが、今回は検出器が``MALTA_0``, ``MALTA_1``, ``MALTA_2``の3枚しかないので、そのままでは条件を満たすトラックが1本もできません。**3枚以下**の値を指定する必要があります。全平面にヒットがあるトラックだけを使うなら``3``、多少緩めて統計を稼ぐなら``2``、というように、どちらを優先するか考えて決めてください。

``[AlignmentMillepede]``の``dofs = true, true, false, true, true, true``は、それぞれTranslation X, Y, Z, Rotation X, Y, Zをフィットするかどうかを表していて、Zの並進(検出器間の距離)以外の5つの自由度をフィットする設定になっています。ここは空欄ではないのでそのままで大丈夫です。

### 実行して確認する

空欄を埋め終わったら実行しましょう。

```
corry -c template_align.conf
```

``AlignmentMillepede``は``iterations = 10``回繰り返しフィットを行い、実行ログに毎回の残差(residual)やコンバージェンス(収束度)の情報が表示されます。反復が進むにつれて残差が小さくなっていき、最終的に収束していれば(値が振動せず小さい値に落ち着いていれば)アライメントがうまくいっていると言えます。

実行が終わったら、``detectors_file_updated``に指定したファイルを開いて、Prealignment後のgeometryファイルと比べてみてください。``position``だけでなく``orientation``(角度)にも値が入るようになっているはずです。また、``output_directory``の``template_align.root``をROOTで開き、``Correlations``フォルダの相関ヒストグラムがPrealignmentのとき以上にシャープなピークになっていることを確認できれば、Alignmentが正しく機能している証拠になります。

## Step 4 &emsp;本番の解析(DUTの性能評価)

ここまででgeometryのアライメントは完了しました。最後に、Alignment済みのgeometryを使って実際にMALTA2の性能(検出効率など)を評価してみましょう。``template_analysis.conf``を開きます。

これまでのステップと違い、新しく``DUTAssociation``、``AnalysisDUT``、``AnalysisEfficiency``という3つのモジュールが登場します。これらは公式マニュアルでは*DUT*タイプのモジュールと呼ばれていて、geometryファイルで``role = "dut"``と指定した検出器に対してのみ動作します。

- ``[DUTAssociation]``: ``Tracking4D``で作られたトラックと、DUT上のクラスターを位置・時間で対応付ける(この track はこの cluster から来たものだ、と紐付ける)モジュールです。
- ``[AnalysisDUT]``: DUTのクラスターサイズ、電荷、トラック残差など、性能を見るための一般的なヒストグラムを作るモジュールです。
- ``[AnalysisEfficiency]``: DUTに割り当てられたトラックのうち、実際にクラスターが対応付けられた割合(検出効率)を計算するモジュールです。

**ここで一度Step 1を振り返ってみましょう。** Step 1で決めたルールは「``reference``は必ず1台」というものだけで、``dut``の割り当てについては特に指定していませんでした。この解析ステップを実行するには、3枚のうちどれか1枚を``dut``として性能評価したいはずです。まだ``role = "dut"``を指定した検出器がなければ、Step 3で作った``template_align.conf``(アライメント後のgeometryファイル)を開いて、評価したい検出器の``role``に``"dut"``を追加(``reference``ではない検出器に対して)してから、``detectors_file``にそのファイルを指定してください。なお、Analysisステップではgeometryを更新しないので、``detectors_file_updated``の行はこのファイルにはありません。

空欄を埋めていきましょう。

**1. ``detectors_file``**
<br>
上で説明した通り、``role = "dut"``を追加したAlignment後のgeometryファイル(例: ``"../geometry/template_align.conf"``)を指定します。

**2. ``detector_names``**(``EventLoaderMALTA``)
<br>
これまでと同様に``"MALTA_0", "MALTA_1", "MALTA_2"``を指定します。

**3. ``run_number``**
<br>
解析したいランの番号を指定します。Alignmentまでと同じランでも、それとは別に用意された解析用のランでも構いません。

**4. ``charge_weighting``**(``Clustering4D``)
<br>
これまでと同じ考え方で決めてください。

**5. ``max_clusters_per_plane``**(``FilterEvents``)
<br>
1つのイベントの中で、1枚の検出器あたり許容するクラスター数の上限です。あまりに多くのクラスターがある(ノイズの多い)イベントは解析から除外するためのカットです。ビームの強度や検出器のノイズレベルを見ながら、妥当な上限値を決めて書き込んでください。

**6. ``track_model``**(``Tracking4D``)
<br>
Step 3のときと同様に、``"straightline"``か``"gbl"``を指定します。

**7. ``require_detectors``**(``Tracking4D``)
<br>
Step 3と同じ考え方ですが、ここではDUTに指定した検出器は``exclude_dut``でトラッキングから除外されるため、DUT自身を必須検出器に含めても意味がないことに注意してください。DUTではない残りの検出器から選んで指定しましょう。

**8. ``exclude_dut``**(``Tracking4D``)
<br>
DUTをトラック生成に使うかどうかのオプションです。今回はDUTの効率を「DUTを使わずに作った独立なトラック」と比較して評価したいので、``true``にしてください。

**9. ``min_hits_on_track``**(``Tracking4D``)
<br>
``exclude_dut = true``にすると、3枚のうち1枚(DUT)はトラック生成に使われなくなるので、トラックに使える検出器は残りの2枚だけになります。つまりStep 3のときとは条件が変わり、指定できる値は**2以下**になります。基本的には残った2枚両方にヒットを要求する``2``にするのが良いでしょう。

**10. ``spatial_cut_abs``**(``DUTAssociation``)
<br>
``um, um``の部分に、トラックとDUTクラスターを対応付ける際の位置の許容範囲(X, Y)を単位付きで書き込みます。あまり小さいと本当は対応するはずのクラスターを取りこぼし、大きすぎると関係のないクラスターまで対応付けてしまいます。目安として、geometryファイルで設定した``pixel_pitch``の数倍程度から試してみるとよいでしょう。

### 実行して確認する

```
corry -c template_analysis.conf
```

実行が終わったら``template_analysis.root``をROOTで開き、``AnalysisEfficiency``フォルダの中にある効率(efficiency)のヒストグラムやグラフを確認してみましょう。DUTの有感領域内でおおむね高い効率(理想的には100%に近い値)が出ていれば、ここまでのgeometry作成・Prealignment・Alignメントがすべて正しくできていた証拠になります。逆に効率が低い場合は、``spatial_cut_abs``などのカット条件や、これまでのステップの設定(特にgeometryやAlignmentの精度)を見直してみてください。

---

お疲れ様でした!これでMALTA2のデータをCorryvreckanで読み込み、geometryの作成からPrealignment、Alignment、そして最後にDUTの効率評価までの一連の流れを一通り体験したことになります。

今回のテンプレートで使ったモジュールはCorryvreckanのごく一部でしかありません。公式マニュアル(特にModulesの章)には、マスキングやROIの設定、タイムウォーク補正、オンラインモニタリングなど、他にもたくさんのモジュールが載っているので、自分のやりたい解析に合わせて探してみてください。

また、既存のモジュールだけで足りない場合は、自分でモジュールを作ってしまうという手もあります。例えば今回使った``EventLoaderMALTA``は、MALTA2の生データをCorryvreckanに読み込ませるために独自に作られたモジュールです。他にも、中間状態のヒストグラムやオブジェクトの中身をその場で覗き見るためのデバッグ用モジュールを自作しておくと、解析がうまくいかないときの原因調査がぐっと楽になります。モジュールの作り方は公式マニュアルのDevelopment/Modulesの章にまとまっているので、興味があれば挑戦してみてください。

分からないことがあれば、最初に書いた通り hnakamura@quark.hiroshima-u.ac.jp まで気軽に連絡してください。