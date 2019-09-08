
## GeoPandasのインストール

### version 
0.5 

### install
(201904時点)ソースから直接インストールするのが良い。（gitがインストールされている前提）

MacOSの場合、brewで下記をインストール（GeoPandasはver0.5以上では空間インデックスがデフォルトで読み込まれるようになっているため）
```
brew install spatialindex
```

pipでインストール
```
pip install pandas fiona shapely pyproj rtree
pip install git+git://github.com/geopandas/geopandas.git
```

うまくいかない場合は、GoogleColaboratryを使うことがおすすめ。

参考までに[サンプルコード](https://colab.research.google.com/drive/1CAJxe7g0o38t8VbDtKUxyCZOubutipKd#scrollTo=ARYT-oZ-_0af) を共有します。

## GeoDataFrame(ジオデータフレーム)化　

```
import pandas as pd
import geopandas as gpd
from shapely.geometry import Point

name_values = ["三軒茶屋駅", "二子玉川駅"]
lat_values = [35.644111, 35.6115]
lon_values = [139.668972, 139.626611]
dict = {"name": name_values, "lat": lat_values, "lon": lon_values}
df = pd.DataFrame.from_dict(dict)
gdf = gpd.GeoDataFrame(
    df, geometry=gpd.points_from_xy(df.lon, df.lat))
gdf
```

## 追記
* condaとpipを一緒に使わない方が良いです。anacondaを推奨していません。
* venvなどで仮想環境上での実施をお願いします。
