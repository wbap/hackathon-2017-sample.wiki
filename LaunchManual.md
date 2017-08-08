# プログラムの起動手順

## Agent の起動
- Terminal を開く
- git clone したディレクトリへ移動
- `cd agent`
- `ls`: server.py が存在することを確認
- agent サーバを起動: `python server.py`
- 以下のログが表示されるまでまつ
> INFO loading... /Users/sakainaoyuki/projects/lis2017/agent/model/alexnet_feature_extractor.pickle
> INFO done

## Unity タスクの起動
- Unity を起動する
- Open -> git clone したディレクトリ配下の environment を選択
> Mac の場合、"Opening Project in Non-Matching Editor Installation"と言われても、「Continue」を押下
- エディタ上部の「▶︎」ボタンを押下

これで学習が始まるハズ!
