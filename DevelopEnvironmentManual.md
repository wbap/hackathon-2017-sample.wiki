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
- 自分のリポジトリから git clone https://github.com/XXXXXX/lis2017.git

## Python 環境の構築

### Docker編

- 下記ページから Docker をダウンロードし、インストール
- Terminal を開く
- docker run で起動: TODO もっと調べる
- GitHub より clone した agent ディレクトリへ移動
- 必要なライブラリをインストール 
`pip install -r requirements.txt`

### PyCharm編

- PyCharm を開く
- GitHub からダウンロードしたディレクトリを開く
- agent ディレクトリを右クリック->Mark Directory As を選択->Source Root をクリック

- PyCharm->Preferenceを選択
- Project: xxx -> Project Interpreter を押下
- 「...」ボタンを押下

- Create Virtual Env を押下
- Python 2.7 から「wbai2017」環境を作成

- Terminal を開く
- workon wbai2017 で環境を切り替える
> うまくいかなかったら virtualenv をインストール
`sudo easy_install virtualenv`
- GitHub より clone した agent ディレクトリへ移動
- 必要なライブラリをインストール 
`pip install -r requirements.txt`