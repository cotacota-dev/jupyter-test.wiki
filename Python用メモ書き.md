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

## 2つのカラムをキーにしてグループ化
``` python
test = df_result.groupby(['CharNo','DataName']).count()
test.to_csv('test.csv')
```
集計自体はできる

## サンプルコード
``` python
import pandas as pd
import csv

# resultテーブル読み込み
df_result = pd.read_excel('Results.xlsx')
# CharNoのユニークキーを取得
char_unique_id = df_result['CharNo'].unique();
# 2つのカラムをキーにしてグループ化(test)
## print(df_result.groupby(['CharNo','DataName']).count())

# charNoをユニークキーとしたデータフレーム作成
df = pd.DataFrame(
data={'CharNo':char_unique_id})
# DataNameのユニークキーを取得
data_unique_name = df_result['DataName'].unique();
# data_nameの数だけカラムを追加
for row in data_unique_name:
    df[row] = 0

# 準備したデータフレームの行数でループ処理
for index, row in df.iterrows():
    df_searched = df_result[df_result['CharNo']==row['CharNo']]
    df_searched_count = df_searched['DataName'].value_counts()
    for data_name, count in df_searched_count.iteritems():
        df.at[index,data_name]=count

print(df)
df.to_csv('data_name_counts.csv')

------------------------------------------
     CharNo  test1  test2  test3  test4
0  CT101250      1      2      2      1
1  RT458762      1      0      0      1
2  RT792356      1      1      0      0
3  RT623147      0      1      1      0
4  LT582546      0      0      1      1
5  LT987654      1      0      0      1
6  LT123785      1      1      0      0
------------------------------------------
```