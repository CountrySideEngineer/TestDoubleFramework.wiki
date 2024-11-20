# TestDoubleFramework の使い方

TestDoubleFramework は、C言語向けの単体テストで使用可能なテストダブルを定義/宣言するためのフレームワークです。
このフレームワークを使用することで、テストダブルを簡単に定義/宣言できるようになり、テストダブルの実装にかかる工数を短縮することができます。

## TestDoubleFrameworkの基本
TestDoubleFrameworkは、複数のマクロから構成されており、そのすべては`tdf.h`に定義されています。
そのためTestDoubleFrameworkを使用するためには、`tdf.h`をincludeするのみでよく、ライブラリのリンクは必要としません。
TestDoubleFrameworkを使用してテストダブルを定義/宣言することで、テストダブルの作成に集中することができます。

## テストダブルの定義

テストダブルの定義は、以下の書式に従います。
```
// テストダブルの定義開始
BEGIN_DEF_TD(TestDoubleFunctionName)
// 引数の登録(省略可能)
REG_VAL_ARG(TestDoubleFunctionName, ArgumentType, ArgumentName)
// テストダブル本体の定義
DEF_VOID_FUNC(SampleSubFunction, TestDoubleFunctionName, ArgumentType, ArgumentName)
// テストダブルの定義終了
END_DEF_TD(SampleSubFunction)
```
テストダブルの定義は、ソースファイル(.c)に実装します。
各部分で使用する、使用できるマクロは、それぞれ以下を参照してください。

[[[定義の開始と終了](https://github.com/CountrySideEngineer/TestDoubleFramework/wiki/BEGIN_AND_END_DEF)]]

## テストダブルの宣言

テストダブルの宣言は、以下の書式に従います。
```
// テストダブルの宣言開始
BEGIN_DEC_TD(TestDoubleFunctionName)
// 引数の宣言(省略可能)
DEC_VAL_ARG(TestDoubleFunctionName, ArgumentType, ArgumentName)
// テストダブル本体の宣言
DEC_VOID_FUNC(SampleSubFunction, TestDoubleFunctionName, ArgumentType, ArgumentName)
// テストダブルの宣言終了
END_DEC_TD(SampleSubFunction)
```
テストダブルの宣言は、ヘッダーファイル(.h)に実装します。
各部分で使用する、使用できるマクロは、それぞれ以下を参照してください。
