v1.0.0 以降の方向性についてのブレインなんとか

表記: 
* 現・・・ 現在の状態
* 新・・・ 次のバージョン以降で実現するための案

何でも書いてよい


* 自走させる ([issue#4](/arigato-java/RealJavaButton/issues/4))
* 回転する砲塔とコイルガンを付ける
* 外見のリフォーム ([issue#1](/arigato-java/RealJavaButton/issues/1))
    * 参考: Apple Mouse Pro (ボタンがないマウス)

        ![](https://farm4.staticflickr.com/3204/3128121168_5582edab0f_z.jpg)
    * ノットジャバ
        * 「ルビー」の文字と、gopher(golangのマスコット)が描かれている。筐体の色は金色。 
* 押下感覚の向上:
    * 現: [オムロン D2FCマイクロスイッチ](https://www.zeecrear.com/?p=14832)
    * 新: CHERRY MX 互換の メカニカルスイッチ
* 小型化
    * 筐体
        * 現: 126 x 37 x 20 mm
    * バッテリー(4.5v) 小型化 
        * 現 `単5電池(N, LR1)` 3本 → Li-Ion(Po) 等
            * Li-Po 
    * スピーカーの小型化
        * 現: [100均のピアノ](https://www.youtube.com/watch?v=u1ls8vt2icA) から流用
            * ？ ⌀26 x 9 mm, 8ohm, 0.25W あたり 
        * 新: [基板取付用小型ダイナミックスピーカ](http://akizukidenshi.com/catalog/g/gP-10129/) 9x5mm
        * 新: 長方形のやつ
* 大型化
    * 身の回りにある大きいものの例 CVN-65 342 m × 40 m × 12 m
    * スピーカ部分の大型化
         * 例えば3Dプリンタを活かしてバックロードホーン方式を取り入れる <br> ![](http://www.hasehiro.co.jp/index/mm-141s.jpg)
* DJジャバ
    * 外部スピーカーで大音量ジャバ音
        * オーディオ端子
    * ふれふれジャバ機能: ジャイロセンサーによる音程変化
    * DJジャバ機能: タッチセンサーによる音程変化 
    * MIDI対応
    * シーケンサ化
    * サンプラ化(ジャバドラム)
    * オーディオ入出力端子 (+ 既存のスマホアプリ)
        * 参考: オタマトーンテクノ( https://www.youtube.com/watch?v=eAMuO3R8Eqo )
    * ジャバマシーン:
        * サーキットベンディング的なプラグが付いていて、回すとアレする
        * 参考: [Circuit Bent Buddha Machine](https://www.youtube.com/watch?v=Bwm2RuMw_Cw)
* 高速連打を可能に
    * 問題: ボタン押下時の再生反応が遅い。連打が難しい
         * 現在の音声マイコン直結では、押下でなく押上のタイミングで再生される
         * 長押しで「リピート再生モード」になる機能が邪魔
         * 再生負荷がある？
    * 別途、音声マイコンを制御するマイコンを組み込む
        * Arduino互換
            * Arduino Pro Mini(ATMEGA 328)
            * 小さい: Digispark(ATTINY85)
            * 小さい: [Trinket](https://www.switch-science.com/catalog/1500/) (ATTINY85)
            * 超小さい: 8mm幅 [8pino](https://www.switch-science.com/catalog/2108/) (ATTINY85)
        * 等
* トレードオフを作る
    * ボタンを押すとジャバできて嬉しいが、何かのトレードオフが必要
        * 例えば押しすぎるとしばらくノットジャバになるなど
    * プレイヤーが「主体的」に操作している感覚　⇒　没入感
    * 脱衣KO
* 消費電力が不明な点？？ 何時間くらい持つのか
    * 測定するには？
* 量産化
* 塗装の簡易化
    * 問題: 文字列のマスキング切り抜き作業は、作業者の意欲をいちじるしく低下させる。また、誰しもが暇人ではなく塗装設備などを用意できるわけではない。つまり再現性に難がある。 ([issue#3](/arigato-java/RealJavaButton/issues/3))
    * 別々に色を塗り、組み立てるような仕組みにできないか
* ジャバ・ダウンロード機能
    * USB接続し、押下するとジャバをダウンロードする
    * `Plug Once Download Anyware` 

要制御のものは、マイコンの組み込みが必要かと思われる。