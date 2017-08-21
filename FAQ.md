# FAQ

<details>
  <summary>そもそも Unity が起動できない</summary>
  最新のバージョンにアップデートしてください
</details>
<details>
  <summary>エージェントが動かない</summary>
-> Unity実行前にHierarchy タブ(左上)でStartup/GameObjectを選択<br>
-> Inspector(右)のManual Overrideのチェックボックスをクリックしチェックが入っているか確認してください<br>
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
<summary>特定のタスクだけ試したい</summary>
-> Unity実行前にHierarchy タブ(左上)でStartup/GameObjectを選択<br>
-> Inspector(右)のScene Namesで繰り返し行いたいタスクの数を指定<br>
-> Scene NamesのElement nにタスクの名前を入力
</details>
<details>
<summary>StartUpを実行してもエージェントが動かない</summary>
-> Assets/Scenes配下のStarupを選択し、実行してください
</details>