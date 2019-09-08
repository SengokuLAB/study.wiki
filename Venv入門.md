## 概要
Pythonによる地理情報データ解析環境（仮想環境）の構築

## 環境
MacOS

## インストール

### Venvで仮想環境構築

ここでは`geoprocessing` というフォルダ名で作成
 
```
python -m venv geoprocessing
```

アクティベート
```
source python-venv/geoprocessing/bin/activate
```

### 上記でvenvコマンドでエラーが出る場合

`--without-pip` をつけて実施
```
python -m venv geoprocessing --without-pip
```

その後、pipを使えるようにするため、`get-pip.py` を実行

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py
```