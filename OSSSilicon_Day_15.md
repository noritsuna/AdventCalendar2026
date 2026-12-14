# [Advent Calendar 2026 オープンソース半導体](https://qiita.com/advent-calendar/2026/osssilicon)の15日目の記事

## 個人で後工程（ワイヤーボンディングとパッケージング）をオーダーした話
2年ほど前に「[iHPシャトル募集開始！！！](https://ishi-kai.org/shuttle/ihp/2024/12/28/shuttle_iHP_2025Mar_call.html)」で紹介した[iHP 130nm](https://www.ihp-microelectronics.com/services/research-services/mpw-prototyping-service)のフリーシャトルで作成したチップが届きました。  
設計したものは、[GPS用のLNA](https://github.com/noritsuna/GPS_LNA)となります。設計内容は、[こちら](https://github.com/noritsuna/GPS_LNA/blob/main/GPS_LNA/doc/source/designdata.rst)にあります。

### 設計したLNA
- ![LNA_Cir](https://github.com/noritsuna/GPS_LNA/blob/main/GPS_LNA/doc/source/_static/cir_lna_full_pad.png)
- ![LNA_Layout](https://github.com/noritsuna/GPS_LNA/blob/main/GPS_LNA/doc/source/_static/gds_gps_lna.png)


### 届いたチップ
- ![IHP チップ](/images/IHP_01.jpg)
- ![IHP チップ](/images/IHP_02.jpg)

しかし、ご覧の通りベアダイのみです。そうです、自分でワイヤーボンディングとパッケージングをするか、プローバーによるベアダイ直接測定をする必要があります。  
そこで、個人からの後工程作業を請け負ってくれる[ODT社（大分デバイステクノロジー社）](https://www.odt.co.jp/)にワイヤーボンディングとパッケージングをお願いしました。  


### 後工程されたチップ
[ODT社](https://www.odt.co.jp/)では、1チップ（1個）から様々な後工程に対応していただけます。さらに、どのような方式が良いのかの相談などにも乗ってくれますので、  
そして、今回は、ワイヤーボンディングとパッケージングをお願いすることになるわけですが、問題点は「一番安くパッケージングできるセラミックパッケージの納期は半年待ち」というところでした。  
どうしようか迷っていたところ、[ODT社](https://www.odt.co.jp/)より秋月電子で販売している「[32ピンQFP変換基板 金フラッシュ](https://akizukidenshi.com/catalog/g/g109581/)」でのボンディングとパッケージング（ポッティング）の実績があるという提案をいただきました。ただの変換基板へのポッティングなので、耐久性などは非常に低いですが、今回は性能測定がメインのためこちらでお願いすることにしました。  

価格は1チップ約2万円ほど（多くなれば安くなっていく）で、納期は現在ラインが混んでいるとのことで約一か月くらいでした。  
そして、ついに昨日、ワイヤーボンディングとパッケージング（ポッティング）された基板が届いたので、年末に実家に帰って、RF測定器を用いて測定してこようと思います。  

- ![ODT チップ](/images/bonding_01.jpg)
- ![ODT チップ](/images/bonding_02.jpg)
- ![ODT チップ](/images/bonding_03.jpg)



### おまけ
[東京都立産業技術研究センター](https://www.iri-tokyo.jp/)などで[ボンディングするマシンを1時間数百円で時間貸し](https://www.iri-tokyo.jp/service/search/ele-h22-bollwaiyabonda/)していますので、腕に自信がある方はこちらの手法も可能です。  
[ISHI会でも以前に挑戦しました](https://github.com/ishi-kai/ISHI-KAI_Multiple_Projects_OpenMPW_TR10-1#%E3%83%9C%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)が、なかなか、悪戦苦闘して連続成功は5ピンくらいまでが限界であったので、今回は素直に外注しました。  

