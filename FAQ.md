# FAQ

<details>
  <summary>そもそも Unity が起動できない</summary>
  最新のバージョンにアップデートしてください
</details>
<details>
  <summary>エージェントが動かない</summary>
Assets/Scene 配下で、起動中のタスクをクリック<br>
-> Hierarchy タブ(左上)で Environment/Agent を選択<br> 
-> Inspector(右) の AgentController にて ManualOverride のチェックを外してください。
</details>
<details>
  <summary>検証のために、自分の好きなタスクから起動したい</summary>
TODO: 書く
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