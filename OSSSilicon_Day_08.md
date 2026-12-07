# [Advent Calendar 2026 オープンソース半導体](https://qiita.com/advent-calendar/2026/osssilicon)の8日目の記事

## [RISC-V Day Tokyo 2026 Autumn の CMOSインバータ設計と半導体チップ製作ワークショップ](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop)を投稿準備が出来ました！
[RISC-V Day Tokyo 2026 Autumn](https://riscv.or.jp/risc-v-day-tokyo-2026-autumn/) で実施予定の [CMOSインバータ設計と半導体チップ製作](https://riscv.or.jp/risc-v-day-tokyo-2026-autumn-tutorials-2/)ワークショップで作成される参加者のインバータ回路を、[Wafer.SpaceのRUN3](https://wafer.space/tag/run3/)投稿用のGDSファイルが完成しました！  

## 投稿したチップ
最終的なアナログ回路部分のチップの構造です。  
空き領域が出来たので、測定会で楽しめそうな特殊構造のインバータ回路やアート作品を載せています。  
今回はピンが取り合いとなっているため、ピンを最小限の消費で楽しめるものを載せています。  

- [フレーム付きチップ](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/GDS/chip_top.zip)
- ![フレーム付きチップ イメージ図](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/chip_image.png)
- ![フレーム付きチップ 場所情報](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/chip_image_map.png)



### 偶数個しかインバータがついてないリングオシレータ
VCO（Voltage-Controlled Oscillator, 電圧制御発振器）の一種であるリングオシレータが載っています  
ただし、回路としては、6個（偶数個）だけ載せて、最後の一つは受講者のインバータ回路に繋げることで、完成する回路となっています。  
インバータ回路の利用法の一つを学ぶための回路となっています。リングオシレータの簡単な解説は「[電子と時間（クロック源）：電圧制御発振器 VCO](https://ishi-kai.org/assets/presentation/event/202605/3years_kotani.pdf)」をご覧ください。  

- ![vco_layout](/images/vco_layout.png)
- ![リングオシレータの動作イメージ](/images/vco_cir.png)



### いろいろなDUT
空きスロット 32 個に、手描きのインバータ DUT を **32 個すべて違うレイアウトパターン**で入れたものが `workshop_inverter_variety.gds` です。  

- トランジスタのモデル・W・L は `https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/docs/dut_params.csv` のとおりです（フィンガー分割したものは合計 W が CSV の値）。
- PCell は使わず、COMP / Poly2 / Contact / Metal1 / インプラント / Nwell（5V 品は Dualgate、一部は Via1 / Metal2）を
  `variety_duts/gen_variety_dut.py` で直接描いています。
- 32 個を並べた画像: `https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/dut_gallery.png`、チップ全体の画像: `https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/workshop_inverter_variety.png`

- ![dut_gallery map](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/dut_gallery.png)
- ![workshop_inverter_variety map](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/workshop_inverter_variety.png)


#### パターンを決める要素

1 つのパターンは「構成・向き・フィンガー数・ゲートコンタクトの位置・タップの種類」の組み合わせです。 

##### 構成

| 構成 | 内容 | 個数 |
|---|---|---|
| 縦積み | NMOS と PMOS を縦に並べ、ドレインをデバイス間の 1 本の Metal1 バーで共通化 | 13 |
| 横並び | NMOS と PMOS を横に並べ、ドレインをデバイスの下の Metal1 でつなぐ。ゲートは上の Poly2 バーで共通 | 11 |
| ガードリング | 縦積みと同じ並びで、NMOS を閉じた P+ タップリング、PMOS を閉じた N+ タップリング（Nwell 内）で囲む。ゲートコンタクトは各リングの中に 1 個ずつ | 8 |

##### 向き

| 向き | 内容 | 個数 |
|---|---|---|
| 通常 | N が下・P が上 | 11 |
| 上下反転（180° 回転） | P が下・N が上。VDD / VSS / A / Q を Metal1 でコアの周りに半周回す | 5 |
| 横倒し 90° / 270° | ゲートが水平になる向き | 5 / 4 |
| 左右ミラー | A がコアの右、Q が左。A と Q を Via1 / Metal2 でコアの上を横切らせる | 4 |
| 上下フリップ | P が下・N が上で A は左のまま。VDD と VSS を Via1 / Metal2 でコアの上を縦に横切らせる | 3 |

##### フィンガー数（P / N）

| P / N | 1 / 1 | 1 / 2 | 2 / 1 | 2 / 2 | 3 / 1 | 3 / 2 | 4 / 2 |
|---|---|---|---|---|---|---|---|
| 個数 | 13 | 2 | 5 | 7 | 3 | 1 | 1 |

隣り合うフィンガーはソースまたはドレインの拡散を共有します。横並びで NMOS を複数フィンガーにしたものは、
NMOS のドレインを上に出してゲートバーの上を通し、2 つのデバイスの間に降ろしています。

##### ゲートコンタクトの位置（縦積みのみ変化）

| 位置 | 内容 | 個数 |
|---|---|---|
| 中央バー | 全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクト 1 個 | 9 |
| 上下 2 か所 | NMOS は下、PMOS は上でコンタクトし、Metal1 でつなぐ | 2 |
| 上（貫通ゲート） | Poly2 が両デバイスをまっすぐ貫通し、PMOS の上でコンタクト | 1 |
| 下（貫通ゲート） | Poly2 が両デバイスをまっすぐ貫通し、NMOS の下でコンタクト | 1 |

##### タップ

| 種類 | 内容 | 個数 |
|---|---|---|
| バー | VSS バーの下に P+ タップ、VDD バーの下（Nwell 内）に N+ タップを別に置く | 16 |
| バッティング | タップを端のソース拡散に直接つなげる（ドレイン側には付けない） | 8 |
| リング | デバイスを囲む閉じたタップリング（ガードリング構成） | 8 |

#### DUT ごとの一覧

| DUT | 電圧 | P W / N W / L [µm] | 構成 | 向き | フィンガー P / N | ゲートコンタクト | タップ | Metal2 |
|---|---|---|---|---|---|---|---|---|
| 000 | 5V | 1.80 / 1.80 / 0.60 | 縦積み | 通常 | 2 / 2 | 中央バー | バー | - |
| 005 | 5V | 10.80 / 5.40 / 0.60 | ガードリング | 通常 | 3 / 1 | リング内に各 1 個 | リング | - |
| 014 | 5V | 16.20 / 5.40 / 1.20 | 縦積み | 上下フリップ | 1 / 1 | 中央バー | バー | 使用 |
| 021 | 3.3V | 5.40 / 2.70 / 0.30 | 横並び | 左右ミラー | 1 / 1 | 上のバー | バッティング | 使用 |
| 023 | 3.3V | 5.40 / 1.80 / 0.30 | ガードリング | 上下反転（180° 回転） | 1 / 1 | リング内に各 1 個 | リング | - |
| 029 | 3.3V | 5.40 / 1.80 / 0.60 | 横並び | 上下フリップ | 2 / 1 | 上のバー | バー | 使用 |
| 031 | 3.3V | 8.10 / 2.70 / 0.90 | 横並び | 上下反転（180° 回転） | 2 / 1 | 上のバー | バー | - |
| 036 | 5V | 7.20 / 3.60 / 0.60 | ガードリング | 左右ミラー | 1 / 1 | リング内に各 1 個 | リング | 使用 |
| 041 | 5V | 3.60 / 1.80 / 1.20 | 横並び | 横倒し 270° | 1 / 2 | 上のバー | バー | - |
| 044 | 5V | 5.40 / 1.80 / 1.20 | 縦積み | 横倒し 270° | 2 / 2 | 中央バー | バー | - |
| 045 | 5V | 10.80 / 3.60 / 1.20 | 横並び | 通常 | 1 / 1 | 上のバー | バー | - |
| 046 | 5V | 16.20 / 5.40 / 1.20 | 縦積み | 横倒し 90° | 4 / 2 | 中央バー | バー | - |
| 048 | 3.3V | 0.90 / 0.90 / 0.30 | 縦積み | 通常 | 2 / 2 | 上（貫通ゲート） | バー | - |
| 052 | 3.3V | 3.60 / 1.80 / 0.30 | ガードリング | 横倒し 90° | 1 / 1 | リング内に各 1 個 | リング | - |
| 054 | 3.3V | 2.70 / 0.90 / 0.30 | ガードリング | 上下フリップ | 2 / 2 | リング内に各 1 個 | リング | 使用 |
| 055 | 3.3V | 5.40 / 1.80 / 0.30 | ガードリング | 通常 | 1 / 1 | リング内に各 1 個 | リング | - |
| 056 | 3.3V | 8.10 / 2.70 / 0.30 | 縦積み | 左右ミラー | 1 / 1 | 中央バー | バー | 使用 |
| 057 | 3.3V | 1.80 / 0.90 / 0.60 | 横並び | 通常 | 1 / 2 | 上のバー | バー | - |
| 059 | 3.3V | 5.40 / 2.70 / 0.60 | 横並び | 横倒し 270° | 2 / 1 | 上のバー | バー | - |
| 063 | 3.3V | 8.10 / 2.70 / 0.90 | 縦積み | 左右ミラー | 2 / 1 | 上下 2 か所 | バッティング | 使用 |
| 082 | 3.3V | 3.60 / 3.60 / 0.30 | 縦積み | 通常 | 1 / 1 | 上下 2 か所 | バッティング | - |
| 085 | 3.3V | 5.40 / 2.70 / 0.30 | 縦積み | 横倒し 90° | 1 / 1 | 中央バー | バー | - |
| 088 | 3.3V | 8.10 / 2.70 / 0.30 | 縦積み | 通常 | 3 / 1 | 中央バー | バー | - |
| 100 | 5V | 7.20 / 3.60 / 0.60 | 横並び | 横倒し 90° | 3 / 1 | 上のバー | バッティング | - |
| 107 | 5V | 10.80 / 5.40 / 1.20 | ガードリング | 通常 | 2 / 2 | リング内に各 1 個 | リング | - |
| 110 | 5V | 16.20 / 5.40 / 1.20 | 横並び | 上下反転（180° 回転） | 1 / 1 | 上のバー | バッティング | - |
| 111 | 5V | 16.20 / 5.40 / 1.80 | 縦積み | 上下反転（180° 回転） | 1 / 1 | 中央バー | バー | - |
| 115 | 3.3V | 1.80 / 0.90 / 0.30 | 横並び | 横倒し 90° | 1 / 1 | 上のバー | バー | - |
| 118 | 3.3V | 2.70 / 0.90 / 0.30 | 横並び | 通常 | 3 / 2 | 上のバー | バッティング | - |
| 120 | 3.3V | 8.10 / 2.70 / 0.30 | 縦積み | 上下反転（180° 回転） | 2 / 2 | 中央バー | バッティング | - |
| 121 | 3.3V | 1.80 / 0.90 / 0.60 | 縦積み | 通常 | 2 / 2 | 下（貫通ゲート） | バッティング | - |
| 127 | 3.3V | 8.10 / 2.70 / 0.90 | ガードリング | 横倒し 270° | 2 / 1 | リング内に各 1 個 | リング | - |

#### DUT ごとの説明

- **inv_dut_000**（5V、P 1.80 / N 1.80 / L 0.60）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。N が下・P が上の通常の向き。
- **inv_dut_005**（5V、P 10.80 / N 5.40 / L 0.60）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。フィンガー分割（P 3 本 / N 1 本、隣り合うフィンガーで拡散を共有）。N が下・P が上の通常の向き。
- **inv_dut_014**（5V、P 16.20 / N 5.40 / L 1.20）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。P が下・N が上（A は左のまま）。VDD と VSS は Metal2 でコアの上を縦に横切る。
- **inv_dut_021**（3.3V、P 5.40 / N 2.70 / L 0.30）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。タップをソース拡散に直接つなげる（バッティングタップ）。左右を反転（A がコアの右、Q が左）。A と Q は Metal2 でコアの上を横切る。
- **inv_dut_023**（3.3V、P 5.40 / N 1.80 / L 0.30）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。P が下・N が上。4 本の配線を Metal1 でコアの周りに半周回す。
- **inv_dut_029**（3.3V、P 5.40 / N 1.80 / L 0.60）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。フィンガー分割（P 2 本 / N 1 本、隣り合うフィンガーで拡散を共有）。P が下・N が上（A は左のまま）。VDD と VSS は Metal2 でコアの上を縦に横切る。
- **inv_dut_031**（3.3V、P 8.10 / N 2.70 / L 0.90）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。フィンガー分割（P 2 本 / N 1 本、隣り合うフィンガーで拡散を共有）。P が下・N が上。4 本の配線を Metal1 でコアの周りに半周回す。
- **inv_dut_036**（5V、P 7.20 / N 3.60 / L 0.60）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。左右を反転（A がコアの右、Q が左）。A と Q は Metal2 でコアの上を横切る。
- **inv_dut_041**（5V、P 3.60 / N 1.80 / L 1.20）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。NMOS を複数フィンガーにし、ドレインはゲートバーの上を通して 2 つのデバイスの間に降ろす。フィンガー分割（P 1 本 / N 2 本、隣り合うフィンガーで拡散を共有）。横倒し（ゲートが水平、90° とは逆向き）。
- **inv_dut_044**（5V、P 5.40 / N 1.80 / L 1.20）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。横倒し（ゲートが水平、90° とは逆向き）。
- **inv_dut_045**（5V、P 10.80 / N 3.60 / L 1.20）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。N が下・P が上の通常の向き。
- **inv_dut_046**（5V、P 16.20 / N 5.40 / L 1.20）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 4 本 / N 2 本、隣り合うフィンガーで拡散を共有）。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。横倒し（ゲートが水平）。
- **inv_dut_048**（3.3V、P 0.90 / N 0.90 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。Poly2 が両デバイスをまっすぐ貫通し、PMOS の上でコンタクト。N が下・P が上の通常の向き。
- **inv_dut_052**（3.3V、P 3.60 / N 1.80 / L 0.30）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。横倒し（ゲートが水平）。
- **inv_dut_054**（3.3V、P 2.70 / N 0.90 / L 0.30）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。P が下・N が上（A は左のまま）。VDD と VSS は Metal2 でコアの上を縦に横切る。
- **inv_dut_055**（3.3V、P 5.40 / N 1.80 / L 0.30）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。N が下・P が上の通常の向き。
- **inv_dut_056**（3.3V、P 8.10 / N 2.70 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。左右を反転（A がコアの右、Q が左）。A と Q は Metal2 でコアの上を横切る。
- **inv_dut_057**（3.3V、P 1.80 / N 0.90 / L 0.60）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。NMOS を複数フィンガーにし、ドレインはゲートバーの上を通して 2 つのデバイスの間に降ろす。フィンガー分割（P 1 本 / N 2 本、隣り合うフィンガーで拡散を共有）。N が下・P が上の通常の向き。
- **inv_dut_059**（3.3V、P 5.40 / N 2.70 / L 0.60）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。フィンガー分割（P 2 本 / N 1 本、隣り合うフィンガーで拡散を共有）。横倒し（ゲートが水平、90° とは逆向き）。
- **inv_dut_063**（3.3V、P 8.10 / N 2.70 / L 0.90）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 1 本、隣り合うフィンガーで拡散を共有）。NMOS のゲートは下、PMOS のゲートは上でコンタクトし、Metal1 でつなぐ。タップをソース拡散に直接つなげる（バッティングタップ）。左右を反転（A がコアの右、Q が左）。A と Q は Metal2 でコアの上を横切る。
- **inv_dut_082**（3.3V、P 3.60 / N 3.60 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。NMOS のゲートは下、PMOS のゲートは上でコンタクトし、Metal1 でつなぐ。タップをソース拡散に直接つなげる（バッティングタップ）。N が下・P が上の通常の向き。
- **inv_dut_085**（3.3V、P 5.40 / N 2.70 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。横倒し（ゲートが水平）。
- **inv_dut_088**（3.3V、P 8.10 / N 2.70 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 3 本 / N 1 本、隣り合うフィンガーで拡散を共有）。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。N が下・P が上の通常の向き。
- **inv_dut_100**（5V、P 7.20 / N 3.60 / L 0.60）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。フィンガー分割（P 3 本 / N 1 本、隣り合うフィンガーで拡散を共有）。タップをソース拡散に直接つなげる（バッティングタップ）。横倒し（ゲートが水平）。
- **inv_dut_107**（5V、P 10.80 / N 5.40 / L 1.20）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。N が下・P が上の通常の向き。
- **inv_dut_110**（5V、P 16.20 / N 5.40 / L 1.20）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。タップをソース拡散に直接つなげる（バッティングタップ）。P が下・N が上。4 本の配線を Metal1 でコアの周りに半周回す。
- **inv_dut_111**（5V、P 16.20 / N 5.40 / L 1.80）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。P が下・N が上。4 本の配線を Metal1 でコアの周りに半周回す。
- **inv_dut_115**（3.3V、P 1.80 / N 0.90 / L 0.30）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。横倒し（ゲートが水平）。
- **inv_dut_118**（3.3V、P 2.70 / N 0.90 / L 0.30）: NMOS と PMOS を横に並べ、ドレインを Metal1 でつなぐ。NMOS を複数フィンガーにし、ドレインはゲートバーの上を通して 2 つのデバイスの間に降ろす。フィンガー分割（P 3 本 / N 2 本、隣り合うフィンガーで拡散を共有）。タップをソース拡散に直接つなげる（バッティングタップ）。N が下・P が上の通常の向き。
- **inv_dut_120**（3.3V、P 8.10 / N 2.70 / L 0.30）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。全ゲートをデバイス間の Poly2 バーでつなぎ、コンタクトは 1 個。タップをソース拡散に直接つなげる（バッティングタップ）。P が下・N が上。4 本の配線を Metal1 でコアの周りに半周回す。
- **inv_dut_121**（3.3V、P 1.80 / N 0.90 / L 0.60）: NMOS と PMOS を縦に並べ、ドレインを 1 本の Metal1 バーで共通化。フィンガー分割（P 2 本 / N 2 本、隣り合うフィンガーで拡散を共有）。Poly2 が両デバイスをまっすぐ貫通し、NMOS の下でコンタクト。タップをソース拡散に直接つなげる（バッティングタップ）。N が下・P が上の通常の向き。
- **inv_dut_127**（3.3V、P 8.10 / N 2.70 / L 0.90）: NMOS を P+ タップのリング、PMOS を Nwell 内の N+ タップのリングで囲む。フィンガー分割（P 2 本 / N 1 本、隣り合うフィンガーで拡散を共有）。横倒し（ゲートが水平、90° とは逆向き）。

#### 特徴ごとの DUT 番号

| 特徴 | DUT |
|---|---|
| フィンガー分割あり | 000, 005, 029, 031, 041, 044, 046, 048, 054, 057, 059, 063, 088, 100, 107, 118, 120, 121, 127 |
| P が下・N が上 | 014, 023, 029, 031, 054, 110, 111, 120 |
| 横倒し | 041, 044, 046, 052, 059, 085, 100, 115, 127 |
| 左右ミラー | 021, 036, 056, 063 |
| Metal2 を使用 | 014, 021, 029, 036, 054, 056, 063 |
| ガードリング | 005, 023, 036, 052, 054, 055, 107, 127 |
| バッティングタップ | 021, 063, 082, 100, 110, 118, 120, 121 |
| ゲートコンタクトが中央バー以外（縦積み） | 048, 063, 082, 121 |
| 横並びで NMOS が複数フィンガー | 041, 057, 118 |


#### GDSファイル

[variety](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/variety/)ディレクトリ内に保存してあります。


#### 注意点

- P と N は拡散の型が違うので、拡散そのものは共有できません。「ドレイン共有」は、フィンガー間の拡散共有と、
  P / N のドレインを Metal1 で共通化する形で実現しています。
- 上下反転・横倒し・ミラー・フリップは、フレームのピン（VDD 上 / VSS 下 / A 左 / Q 右）までの配線が通常配置より長く、
  寄生抵抗・容量が大きくなります。同じ W / L の投稿 DUT と遅延を比べるときは、この差が乗ります。
- ガードリングの、相手デバイス側の辺にはコンタクトと Metal1 がありません（信号の Metal1 を通すため）。リングは拡散でつながっています。



### 構造色アート
各メタルレイヤーのスリットのサイズを調整することで構造色により、いろいろな色を表現したアート作品。本命はほかのことなのだが、今回はスリットのみでどの程度表現できるのか？の試作となっている。  
7色＋超黒を作成した。  
超黒は「超低反射黒色」系でスリットの中に光を閉じ込める（反射させまくって減衰させる）方式を利用している。  


#### ISHI会
一文字ずつを7色に割り当てた文字列。  
上の図が目で見えるはずのイメージ図で下の図がレイアウト。

- ![ishikai_m1_light イメージ図](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/ishikai_m1_light.png)
- ![ishikai_m1_light レイアウト](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/ishikai_m1_light_layout.png)

#### NanoVera
全文字を1色（赤）に割り当てた文字列。  
上の図が目で見えるはずのイメージ図で下の図がレイアウト。

- ![nanovera_red_light_metal5 イメージ図](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/nanovera_red_light_metal5.png)
- ![nanovera_red_light_metal5 レイアウト](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/nanovera_red_light_layout.png)

#### yos9636
超黒を割り当てた文字列。  
上の図が目で見えるはずのイメージ図で下の図がレイアウト。

- ![yos9636_superblack_preview イメージ図](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/yos9636_superblack_preview.png)
- ![yos9636_superblack_preview レイアウト](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/yos9636_superblack_layout.png)


#### GDSファイル
- [ishikai_rainbow_metal5_m1](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/str_art/ishikai_rainbow_metal5_m1.gds)
- [nanovera_red_metal5](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/str_art/nanovera_red_metal5.gds)
- [yos9636_superblack](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/str_art/yos9636_superblack.gds)



### Burning Silicon Accessory：メタル層焼き切りアートアクセサリー
「[Burning Silicon Accessory：メタル層焼き切りアートアクセサリー](https://github.com/noritsuna/Burning_Silicon_Accessory)」で解説しているメタル層に大電圧をかけて、大電流を流して、燃やしたら面白い絵がシリコン（半導体）上に浮かび上がるのではないか？というアート作品。  

- [Burning Silicon Accessory：メタル層焼き切りアートアクセサリー](https://github.com/noritsuna/Burning_Silicon_Accessory)

- ![Burning Silicon](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/burning_ISHI-KAI_M5.png)


#### 工夫ポイント
Wafer.Spaceでは、PadセルにESD対策用のダイオードなどが入っている。  
そのため、そのまま大電圧をかけるとESD用のトランジスタが破損しショートしてしまう可能性がある。  
そうなった場合、電流はそのショートしたところ（Padセル内）に流れてしまうため、このM5レイヤーの文字まで流れない。  
そこで、下記のようにESD素子をすべて削除して、M5レイヤーのみしたPadセル用意した。  

- ![Burning Silicon専用パッド](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/burning_PAD.png)

- ![Burning Siliconフレーム上の図](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/burning_ISHI-KAI_M5_onFrame.png)
- ![Burning Siliconフレーム上の図（M5レイヤーのみ）](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/images/burning_ISHI-KAI_M5_onFrame_M5only.png)


#### GDSファイル
- [Burning Silicon GDS](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/burning_silicon_art/ishikai_m5.gds)
- [Burning Silicon専用パッド GDS](https://github.com/ishi-kai/RISC-V-Day_2611_inverter_workshop/blob/main/burning_silicon_art/pad_noEMC.gds)


#### 問題点
「A」のように一筆書き出来ないものは、電気が流れない部分がある。  
かといって、分岐してしまうと電流は抵抗値が低いところに流れるため、分岐した各線の抵抗値を線の太さと長さを調整して同じ抵抗値にする必要がある。  
しかし、この合わせこみはかなり大変のため、今回は実施していない。  
（抵抗値の偏りが大きくなりすぎると、抵抗値の低い部分だけが焼損してしまい、全体の焼損が起きない可能性を考慮して、この形とした。）
