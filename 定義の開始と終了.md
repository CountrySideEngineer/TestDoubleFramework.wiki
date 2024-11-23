# 定義の開始と終了

ここでは、テストダブルの定義の開始と終了のために使用するマクロについて説明します。

## 定義の開始

テストダブルの定義の開始は、以下のマクロを使用します。
```
BEGIN_DEF_TD(SampleFunctionName)
```
`TestDoubleFunctionName`には、定義したいテストダブルの関数名を設定します。
このとき、関数の戻り値の型や引数の情報は不要です。

## 定義の終了

テストダブルの定義の終了は、以下のマクロを使用します。
```
END_DEF_TD(SampleFunctionName)
```
`TestDoubleFunctionName`には、定義したいテストダブルの関数名を設定します。
`BEGIN_DEF_TD()`マクロで指定した関数名と同じ名前を指定します。

