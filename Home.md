# scpp.pl - SystemC preprocessor

## 概要

scpp は，SystemC の記述性改善を目的とし，以下の機能を持ったプリプロセッサです．

- モジュール接続の自動化
- `SC_METHOD()`, `SC_THREAD()`, `SC_CTHREAD()` 記述分離の抑制
- `sc_trace()` 記述の自動生成
- メンバイニシャライザによる信号名設定の自動生成
- テストベンチ記述の省力化

C++ ソースコードに埋め込まれたディレクティブ (`$ScppInstance` 等) を置換することで，上記のことを実現します．それ以外の記述は一切変更しません．

## コマンドライン

```
scpp.pl [-I<include path>] [-D<name>[=<definition>]] [-o <output file>]
    [-v] [--clean] <input file>
```

- `-I<include path>`: インクルードファイルのサーチパスの末尾に `<include path>` を追加します．
- `[-D<name>[=<definition>]]`: `<name>` をマクロとして `<definition>` に定義します．`<definition>` が省略された場合，1 に定義されます．
- `-o <output file>`: 出力ファイル名を指定します．省略時は `<input file>` が `<input file>.bak` にリネームされた後，`<input file>` に上書きされます．
- `-v`: 自動認識したポートやシグナル等の情報を `<src_file>.list` に出力します．
- `--clean`: scpp.pl が自動生成した記述を削除します．
- `<input file>`: 入力ファイル名を指定します．

## ディレクティブの記述

C++ ソースコードにディレクティブを記述するには，以下のいずれかの形式を使用します．`$ScppSomeDirective` は，具体的には `$ScppInstance` 等を記述します．使用できるディレクティブについては [Directive](Directive) を参照してください．

- 1 行，Begin ～ End なし

```c++
// $ScppSomeDirective( <ディレクティブ引数> ... )
```

- 1 行，Begin ～ End あり

```c++
// $ScppSomeDirective( <ディレクティブ引数> ... ) Begin
    <C++ code> ...
// $ScppEnd
```

- 複数行，Begin ～ End なし

```c++
/* $ScppSomeDirective(
    <ディレクティブ引数> ...
) */
```

- 複数行，Begin ～ End あり

```c++
/* $ScppSomeDirective(
    <ディレクティブ引数> ...
) Begin */
    <C++ code> ...
// $ScppEnd
```

ディレクティブは，C++ コメントとして記述します．

ディレクティブ引数がない，または省略する場合は，( ) ごと省略することができます．

ディレクティブ引数等を複数行に分けて記述する場合は，`/* ... */` 形式のコメントを使用する必要があります．`//` 形式のコメントで複数行に分けることはできません．

scpp は，ディレクティブにより自動生成した C++ コードを `Begin ... $ScppEnd` の間に出力します．scpp 処理前に `Begin ... $ScppEnd` 間に記述されていたコードは一旦削除されます．また `Begin ... $ScppEnd` が記述されていない場合，scpp により自動的に追加されます．

## 内蔵プリプロセッサについての注意点

scpp は **C プリプロセッサ** (cpp) を内蔵しており，scpp は C++ ソースコードを解析時 (例えば，モジュールのポート解析) は，内蔵 cpp を通してから処理されます．したがって以下の制限があります．

- `systemc.h` をインクルード時は `<...>` を使用して `#include <systemc.h>` と記述してください．spcc は，`<...>` を使用した `include` は無視することで，`SC_MODULE` 等のマクロが展開されることを抑制しています．
- 同様に，システムインクルードヘッダ (`stdio.h` 等) は `<...>` で記述してください．
- `#ifdef` 等でソースコードが切り替えられている場合，scpp 実行時の define 状況で処理されます．scpp 処理後に define 状態が変更された場合，scpp により自動生成されたコードと一致しない場合があります．
- 上記のような制限があるため，パラメタライズ設計を行うときは，極力 define による定義ではなく，C++ テンプレート等の cpp マクロ展開されない手法で実施することを推奨します．

## 既知の課題

既知の課題については [こちら](https://github.com/yoshinrt/scpp/issues) を参照してください．

まともな C++ パーザは実装してませんので，ちょっと凝った記述をするだけでまともに動作しません．
