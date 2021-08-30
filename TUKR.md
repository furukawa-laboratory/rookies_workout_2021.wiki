### 資料

- 広渡のTUKR説明資料は[こちら](https://www.dropbox.com/work/fLab-Users/20_hirowatari/TUKR%20%E8%AA%AC%E6%98%8E%E8%B3%87%E6%96%99?preview=TUKR.pptx)<br>
  テンソル型のTUKRの説明資料になってます．スライドの最後に数式をまとめてるので組むときの参考になるかと思います．
- 7/27日実施の宮崎さんのレクチャー[ScrapBox](https://scrapbox.io/furukawa-lab/2021%2F07%2F27_After_TUKR_Lecture)<br>
  関係データの表現の仕方としてテンソル型とレコード型の表し方と自動微分についてご説明いただいてます．<br>
この資料を参考にしてまずUKRの自動微分を実装するといいです．<br>
関係データのご説明に使用されていた資料は[こちら](https://www.dropbox.com/s/65nb962xcyxqag2/%E7%B4%A0%E6%9D%90.pptx?dl=0)

もっとこんな資料ほしいなどあったら言ってください．

### 進め方
1. 岩崎さんの[コード](https://github.com/furukawa-laboratory/KSE/blob/master/lib/models/iwasaki/simplified/ukr_tf.py)を写経して，自動微分(Tensorflow)でUKRの自動微分を組む．
2. TUKRを組む．組む際は上のUKRの自動微分のコードを基にするといいかも．
3. 人工データを用いた検証<br>
入力に鞍型の関係データ用いた検証を行う．鞍型の関係データは[somfのコード](https://github.com/furukawa-laboratory/somf/blob/master/libs/datasets/artificial/kura_tsom.py)のまずは5行目～22行目（欠損なしの場合）を参考に作るといい．これは理解できた方がいいと思うので，サポート必要だったら言ってください．
4. 描画は観測空間と潜在空間2つは最低してください．余力があれば目的関数も．<br>
出力例：左上観測空間，右側潜在空間(1次元)，左下データ点を第2軸に沿ってグラデーションしたもの（なくていいです）．<br>
これは2行ですが1行で観測空間と潜在空間を描画してよいです．
<img src="https://user-images.githubusercontent.com/63096349/131300768-3159e0c2-c3a4-486b-ae60-871a766e5118.gif" width="650">

5. クロステストを行う．<br>
自身で組んだ手動微分と自動微分でしたり，[岩崎さんのコード](https://github.com/furukawa-laboratory/KSE/blob/master/lib/models/iwasaki/simplified/tukr_tf.py)とするといい．
（広渡もTensorflowで組んでみたいと思いますが．．）
6. (extra)実データで遊んでみる，<br>
動物データや寿司データ，Nipsの文書単語データなど好きなデータを選ぶ.
ポチポチできるviewr（[こんなの](http://www.brain.kyutech.ac.jp/~furukawa/tsom/multilevel/)）は[somfのtsom2_viewer](https://github.com/furukawa-laboratory/somf/blob/master/libs/visualization/tsom/tsom2_viewer.py)を参考にtukrに拡張するといい．<br>
説明が必要だと思うので，viewer組むときになったら広渡に言ってください．


