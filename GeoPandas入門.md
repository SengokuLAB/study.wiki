
## GeoPandasのインストール

### version 
0.5 

### install
(201904時点)ソースから直接インストールするのが良い。（gitがインストールされている前提）

```
conda install pandas fiona shapely pyproj rtree
pip install git+git://github.com/geopandas/geopandas.git
```

うまくいかない場合は、GoogleColaboratryを使うことがおすすめ。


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



