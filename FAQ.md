<details>
  <summary>そもそも Unity が起動できない</summary>
  最新のバージョンにアップデートしてください
</details>
<details>
  <summary>エージェントが動かない</summary>
-> Unity実行前にHierarchy タブ(左上)でStartup/GameObjectを選択<br>
-> Inspector(右)のManual Overrideのチェックボックスにチェックが入っているか確認してください<br>
※Manual Overrideにチェックが入っているとエージェントはサーバーと通信せず動きません
</details>
<details>
<summary>手動でエージェントを動かしたい</summary>
-> Unity実行前にHierarchy タブ(左上)でStartup/GameObjectを選択<br>
-> Inspector(右)のManual Overrideのチェックボックスをクリックしチェックを入れる<br>
</details>
<details>
<summary>エラーが出た</summary>
ログを確認してください。エラーが発生した箇所から原因を特定してください。
</details>
<details>
<summary>特定のタスクを試したい</summary>
-> Unity実行前にHierarchy タブ(左上)でStartup/GameObjectを選択<br>
-> Inspector(右)のScene Namesで試したいタスクの数を指定<br>
-> Scene NamesのElement nに試したいタスクの名前を入力
</details>
<details>
<summary>StartUpを実行してもエージェントが動かない</summary>
-> Assets/Scenes配下のStarupを選択し、実行してください
</details>
<details>
  <summary>Chainer をバージョンアップすると、起動時に CNN_FEATURE_EXTRACTOR 読込でエラーになる</summary>
  CnnFeatureExtractor は chainer.links.caffe.caffe_function.CaffeFunction のラッパークラスです。
　agent/model 配下の alexnet_feature_extractor.pickle を削除してください。
</details>
<details>
  <summary>１次元迷路のタスク7〜8.dで Game を選択し、display2 を表示したが、仕様とちがうように見える</summary>
　実際にエージェントに送られる画像は Scene -> Agent -> EyeCamera -> RgbCamera を選択し、Scene 上で再生してください。
　Camera Preview でエージェントが見る画像が表示されます。
</details>