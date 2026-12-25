# Mitaka version 1.3.1 ソースコード

2016/3/4

加藤恒彦（国立天文台 4次元デジタル宇宙プロジェクト）

> **コピー元:** 本リポジトリのソースコードは、国立天文台 4次元デジタル宇宙プロジェクト（4D2U）の公式サイトで配布されている Mitaka 旧バージョンのソースコードをコピーしたものである。
>
> https://4d2u.nao.ac.jp/mitaka/download/download_old/#list04
>
> 本 README は、同梱の `Readme.txt` を Markdown に書き直したものである。

## ソースコードの利用条件について

ソースコードは MIT ライセンスのもとで配布される（[LICENSE](LICENSE) を参照）。

このソースコードを使用してソフトウェアを作成する場合は、ライセンスに基づいた著作権表記をすること。

また、ソースコードに関するお問い合わせには一切お答えできないので、ご了承いただきたい。

## 開発者

加藤恒彦（国立天文台4次元デジタル宇宙プロジェクト）

## 開発環境

- Windows 7 Ultimate (64bit版)
- Microsoft Visual Studio 2015 Professional (Visual C++)
- Intel C++ Composer XE 2016
- Intel Core i7-2600K (Quad core @ 3.4GHz)

## コンパイルの仕方

以下では、Microsoft Visual Studio 2015 の場合を想定して説明する。他の環境の場合も、以下を参考にして設定すること。

### プリプロセッサの定義

```text
_USE_MATH_DEFINES
```

を定義すること。

### リンクするライブラリ

```text
libcmt.lib
libvcruntime.lib
libucrt.lib
vfw32.lib
wsock32.lib
winmm.lib
opengl32.lib
glu32.lib
mfuuid.lib
dxguid.lib  ...(1)
dinput8.lib   ...(1)
Strmiids.lib  ...(1)
libjpeg.lib   ...(2)
zlib.lib   ...(3)
libpng.lib   ...(4)
glew32s.lib   ...(5)
freetype26MT.lib  ...(6)
```

1. (1) の各ファイルは、DirectX のライブラリである。Microsoft の Web サイトから DirectX SDK (June 2010) を入手し、インストールして使用すること。`strmiids.lib` が無い場合は、別途 Platform SDK を入手してインストールすること。
2. (2) は、Independent JPEG Group (http://www.ijg.org/) から入手すること。
3. (3) は、zlib home page (http://www.zlib.net/) から入手すること。
4. (4) は、libpng home page (http://www.libpng.org/pub/png/libpng.html) から入手すること。
5. (5) は、The OpenGL Extension Wrangler Library (http://glew.sourceforge.net/) から入手すること。
6. (6) は、FreeType 2.6 である。FreeType project (http://www.freetype.org/) から入手すること。

### ランタイムライブラリ

ランタイムライブラリは、マルチスレッド（/MT）を使用すること。

また、「特定のライブラリの無視」で

```text
libc.lib
```

と指定すること。

### 文字セット

マルチバイト文字セットを使用すること。

### コンパイル

すべてのソースコードと上記ライブラリをプロジェクトに追加してコンパイルすること。

## 実行

作成した実行ファイルは、配布しているバイナリ版の中の実行ファイルと差し替えて使うこと。
