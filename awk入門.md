CSVデータから特定の文字列を含む行のみを抽出したい。

ex. 4行目に住所列があると想定。渋谷区(JISコード：13113）の情報のみをとりだしたいとき

```
awk 'BEGIN{FS = ","} { if ($4 ~ /東京都渋谷区/) print $0 } ' sample_data.csv > sample_data_13113.csv
``