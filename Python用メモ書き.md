# サンプルコード
## excelからデータの取得
``` python
import pandas as pd
import csv

df= pd.read_excel('test.xlsx')
```
## csvからデータの取得
``` python
import pandas as pd
import csv

df= pd.read_csv('test.csv')
```

# 2つのカラムをキーにしてグループ化
``` python
test = df_result.groupby(['CharNo','DataName']).count()
test.to_csv('test.csv')
```
集計自体はできる