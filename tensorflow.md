# 環境構築

## rootでの作業

### pipを最新バージョンにアップデート
python3 -m pip install --upgrade pip
### virturlenvのインストール
pip3 install virtualenv

## 通常ユーザーでの作業
### 仮想環境の作成
cd ~/
mkdir tsflow
virtualenv --system-site-packages -p python3 ./tsflow
