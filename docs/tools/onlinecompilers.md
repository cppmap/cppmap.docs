description: C++ プログラムのコンパイル・実行ができる Web サイトの紹介

# C++ オンラインコンパイラ

## 主要なオンラインコンパイラ

C++ プログラムのコンパイル、実行、共有ができる Web サイトです。

|                                                               | コンパイラ                                                                                         | 日本語入出力     | インタラクティブ   | 複数ファイル     |
|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------|:------------:|:------------:|:------------:|
| [Wandbox :material-open-in-new:](https://wandbox.org/){:target="_blank"}                               | <li>GCC 6.5.0 - 17.0</li><li>Clang 14.0 - 24.0</li>                               | :material-check: |            | :material-check: |
| [Compiler Explorer :material-open-in-new:](https://godbolt.org/){:target="_blank"}<br>(Compiler モード) | <li>GCC 3.4.6 - 16.2</li><li>Clang 3.0 - 23.1</li><li>MSVC v19.0 - v19.51</li><li>ICC 13.0.1 - 2021.10.0</li> | :material-check: |            | :material-check: |
| [Compiler Explorer :material-open-in-new:](https://godbolt.org/){:target="_blank"}<br>(Execution モード) | <li>GCC 4.7.3 - 16.2</li><li>Clang 3.3 - 23.1</li><li>MSVC v19.20 - v19.51</li><li>ICC 16.0.3 - 2021.10.0</li> | :material-check: |            | :material-check: |
| [C++ Shell :material-open-in-new:](http://cpp.sh/){:target="_blank"}                                   | <li>Clang 16.0.0</li>                                                                            |            | :material-check: |            |
| [paiza.io :material-open-in-new:](https://paiza.io/ja/projects/new?language=cpp){:target="_blank"}     | <li>Clang 18.1.3</li>                                                                          | :material-check: |            | :material-check: |
| [GDB Online :material-open-in-new:](https://www.onlinegdb.com/){:target="_blank"}                      | <li>GCC 16.1.0</li>                                                                            | :material-check: | :material-check: | :material-check: |
| [Ideone :material-open-in-new:](https://ideone.com/){:target="_blank"}                                 | <li>GCC 16.2.0</li>                                                                            | :material-check: |            |            |
| [OnlineCompiler.io :material-open-in-new:](https://onlinecompiler.io/cpp-online-compiler){:target="_blank"} | <li>GCC 15.3.0</li>                                                                    | :material-check: |            |            |

## その他のツール

### Compiler Explorer
[Compiler Explorer :material-open-in-new:](https://godbolt.org/){:target="_blank"} は、C, C++, Rust, Swift などのソースコードをコンパイルしてアセンブリを表示するオンラインコンパイラです。複数タブを使って、GCC, Clang, MSVC, ICC などのコンパイラや、コンパイルオプションを変えたときの結果を比較できます。

入力例
```c++
int square(int num)
{
    return num * num;
}
```

出力
```asm
square(int):
        push    rbp
        mov     rbp, rsp
        mov     DWORD PTR [rbp-4], edi
        mov     eax, DWORD PTR [rbp-4]
        imul    eax, DWORD PTR [rbp-4]
        pop     rbp
        ret
```

Compiler Explorer には、Web 上のファイルを `#include "URL"` でインクルードできる独自拡張機能があります。この機能を使うと、GitHub などに公開されているシングルヘッダライブラリをプログラムの中で簡単に使えます（例: [https://godbolt.org/z/OV-vGQ :material-open-in-new:](https://godbolt.org/z/OV-vGQ){:target="_blank"}）


### Quick Bench
[Quick Bench :material-open-in-new:](http://quick-bench.com/){:target="_blank"} は、[google/benchmark :material-open-in-new:](https://github.com/google/benchmark){:target="_blank"} による C++ プログラムの実行時間の計測と、その結果のビジュアライズができるオンラインコンパイラです。棒グラフによる比較、アセンブリの表示、グラフ画像のダウンロード、URL による結果のシェアなどの機能があります。

例: [http://quick-bench.com/O1QdfCc73docKGKjaYBxWG6a9AU :material-open-in-new:](http://quick-bench.com/O1QdfCc73docKGKjaYBxWG6a9AU){:target="_blank"}

![](images/quick-bench.png)


### C++ Insights
[C++ Insights :material-open-in-new:](https://cppinsights.io/){:target="_blank"} は、ラムダ式、range-based for, 構造化束縛などで何が起こっているのかを、プログラムを単純なソースコードに分解することで可視化するオンラインのツールです。

入力例
```c++
#include <cstdio>

int main()
{
    const char arr[10]{2,4,6,8};

    for(const char& c : arr)
    {
      printf("c=%c\n", c);
    }
}
```
出力
```c++
#include <cstdio>

int main()
{
  const char arr[10] = {2, 4, 6, 8, '\0', '\0', '\0', '\0', '\0', '\0'};
  {
    char const (&__range1)[10] = arr;
    const char * __begin1 = __range1;
    const char * __end1 = __range1 + 10l;
    
    for( ; __begin1 != __end1; ++__begin1 )
    {
      const char & c = *__begin1;
      printf("c=%c\n", static_cast<int>(c));
    }
  }
}
```
