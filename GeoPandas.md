
## GeoDataFrame(ジオデータフレーム)化　

```
import pandas as pd
import geopandas as gpd
from shapely.geometry import Point

data = [
    [1, '東京都世田谷区'], [2, '三軒茶屋駅']
]
columns = ['id', 'addr']
df = pd.DataFrame(data=data, columns=columns)
gdf = gpd.tools.geocode(df['addr'], provider='nominatim', user_agent="my-application")
```

