# 開発環境の構築手順

## Unity 実行環境の構築

- 以下の URL を開く
https://unity3d.com/jp/get-unity/download
- Unity を選択・ダウンロードを押下
- Personal Free セクションの「Try Free」を押下
- 利用規約にかんする宣言をチェックし、自分の OS のイメージをダウンロード
- ダウンロードしたファイルをクリックしてインストール

## Python IDE の準備

**すでに自分が利用しているIDEにこだわりがある人はスキップ**

- 以下の URL を開き、ダウンロード
https://www.jetbrains.com/pycharm/
- ダウンロードしたファイルを実行してインストール

## GitHub からサンプルコードを取得

### 自分のGitHubアカウントへフォーク
- ブラウザにて下記を押下
https://github.com/wbap/lis2017
- 右上の Fork ボタンを押下
- 自分のアカウントを押下

### ローカル PC へ clone
- Terminal を開く
- ダウンロードしたいディレクトリへ変更
- 自分のリポジトリから git clone  `git clone https://github.com/{自分のアカウント}/lis2017.git`

## Python 環境の構築

### PyCharm を使う場合

**PyCharm から仮想環境を作成**

- PyCharm を開く
- GitHub からダウンロードしたディレクトリを開く
- agent ディレクトリを右クリック->Mark Directory As を選択->Source Root をクリック

- PyCharm->Preferenceを選択
- Project: xxx -> Project Interpreter を押下
- 「...」ボタンを押下

- Create Virtual Env を押下
- Python 2.7 から「wbai2017」環境を作成

**仮想環境でライブラリをインストール**

- Terminal を開く
- workon wbai2017 で環境を切り替える
> うまくいかなかったら virtualenv をインストール
`sudo easy_install virtualenv`
- GitHub より clone した agent ディレクトリへ移動
- 必要なライブラリをインストール 
`pip install -r requirements.txt`

- BriCA をインストールするためのディレクトリに移動
- BriCA devel ブランチを git clone `git clone -b devel https://github.com/wbap/BriCA1.git`
- クローンしたディレクトリに移動
- `ls` コマンドで `setup.py` が存在することを確認
- `pip install .` で BriCA をインストール

### Docker を使う場合

- 下記ページから Docker をダウンロードし、インストール
https://www.docker.com/community-edition#/download
- Terminal を開く
- 適当なディレクトリに下記のような Dockerfile を作成。**自分の github にフォークしたレポジトリにあわせて編集すること**。

```
FROM gcr.io/tensorflow/tensorflow

RUN apt update && apt install -y wget && apt install -y git && cd ~ && \
    git clone https://github.com/{自分のリポジトリ}/lis2017.git && \
    pip install -r lis2017/agent/requirements.txt && \
    git clone https://github.com/kiyomaro927/bicamon.git && \
    pip install -r bicamon/requirements.txt && \
    wget https://github.com/wbap/BriCA1/archive/devel.zip && devel.zip && rm devel.zip && \
    pip install BriCA1-devel/python/ 
```
- `docker login` を実行。
- `docker build -t wbaihackthon2017 {Dockerfileを配置したディレクトリ}` を実行。
- `docker images` で wbaihackathon2017 イメージが作成されたことを確認。
- `docker ps -a` でまだコンテナが作成されていないことを確認。
- `docker run -d -it -v {ホストでgit clone したディレクトリ}:/root/lis2017 wbaihackthon2017:latest bash` コマンドを実行。環境にログインすることを確認。
- `pip freeze` で Chainer などライブラリがインストールされていることを確認。
- `exit` でコンテナからログアウト。
- `docker ps -a` でまだコンテナが作成されたことを確認。
- もう一度ログインする場合は `docker exec -it {コンテナID} bash`

参考文献はこちら

https://www.slideshare.net/zembutsu/introduction-to-docker-management-and-operations-basic