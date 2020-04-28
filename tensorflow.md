# 環境構築

## rootでの作業

pipを最新バージョンにアップデート
```
python3 -m pip install --upgrade pip
```

virturlenvのインストール
```
pip3 install virtualenv
```

## 通常ユーザーでの作業
仮想環境の作成
```
cd ~/
mkdir tsflow
virtualenv --system-site-packages -p python3 ./tsflow
```
tensorflowのインストール
```
source tsflow/bin/activate
(tsflow)pip install --upgrade tensorflow

# インストールの検証
(tsflow)python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"

# virturlenvの終了
(tsflow)deactivate
```

tensorflowのgit clone
```
cd ~/tsflow
git clone https://github.com/tensorflow/tensorflow.git
```