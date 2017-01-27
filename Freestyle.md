Freestyle の個人的なメモです。ファイルパス等は Mac OS X 版 Blender 2.78 を参考にしています。

*現在更新中です。記事の内容は不正確な場合があります。*



## Blender manual

* [Freestyle — Blender Manual](https://www.blender.org/manual/render/freestyle/index.html)

## Python API

* [Blender 2.78.0 0b13b7a - API documentation » Freestyle Module (freestyle)](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.html)


* [Style Module Documentation](http://freestyle.sourceforge.net/doc/html/StyleModuleDocumentation.html) - SourceForge 版の Style Module のドキュメントである。Freestyle の開発は Blender へ移行したので十年近くメンテナンスされていないが、現行のものと比較してみても良いかもしれない。

## 論文

* [Stéphane Grabli, Emmanuel Turquin, Frédo Durand, François Sillion: "Programmable rendering of line drawing from 3D scenes", ACM Transaction on Graphics, Volume 29, Issue 2, Article 18 - March 2010](http://sgrabli.net/research/linedrawing-tog2010-final.pdf) - Freestyle の実装が述べられている


## Integration into Blender 

Freestyle はもともと NPR 研究のために開発された独立したソフトウェアであり、このバージョンは [SourceForge](http://freestyle.sourceforge.net/doc/html/index.html) からダウンロードすることができる。このソフトウェアは 3DS 形式を入力としている。その後、[Tamito Kajiyama (T.K.) 氏](https://developer.blender.org/p/kjym3/) を中心に Blender へのインテグレーションが行われた。現在も開発が続けられている。

* [Freestyle integration into Blender](https://freestyleintegration.wordpress.com/) - 主に Freestyle の Blender へのインテグレーションの進捗等が掲載されている。
* [Blenderyard](https://blenderyard.wordpress.com/) - Freestyle 以外も含まれるが、様々な実験などが掲載されている。
* [Development of Blender's Non-Photorealistic Rendering Capabilities](https://wiki.blender.org/index.php/User:Kjym3/DevFundProject) - こちらにプロジェクトのプロポーサルとレポートが掲載されている。
* [Interview: Tamito Kajiyama from Freestyle](http://blenderdiplom.com/en/interviews/562-interview-tamito-kajiyama-from-freestyle.html) - Tamito Kajiyama 氏のインタビュー。もともと研究のために開発された Freestyle をいかに実践的なソフトウェアとして Blender にインテーグレーションしていったのか、またぶつかった困難等が語られている。Freestyle のインターフェースについて、ノードベースで実現するという選択肢も最初はあったらしい。


## コード

### mathutils

Freestyle では Blender Python API 向けの `mathutils` というモジュールが利用されている。

このモジュールには `Color`, `Euler`, `Matrix`, `Quaternion`, `Vector` というクラスが定義されている（内部は C 実装）。

* [Blender 2.78.0 0b13b7a - API documentation » Math Types & Utilities (mathutils)](https://www.blender.org/api/blender_python_api_2_78_release/mathutils.html)


### Freestyle


Freestyle のコードは主に内部処理を担当する C++ とそれを利用するための Python wrapper 、SVG 出力アドオンに分かれる。

Python のスクリプト自体は [type hints](https://www.python.org/dev/peps/pep-0484/) を利用していたりと、Python 3 の比較的新しい機能が使われているようである。


#### 1) [git repository /freestyle](https://git.blender.org/gitweb/gitweb.cgi/blender.git/tree/HEAD:/source/blender/freestyle) 

これは Freestyle 本体 (C++) と Python 用の C 拡張が含まれている。Blender Python 環境からは C 拡張は `_freestyle` モジュールとしてアクセスできる。

C 拡張のオブジェクトは Python API の [`freestyle.types` の docs](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#module-freestyle.types) が詳しい。


#### 2) Python wrapper

上記の C 拡張の Python wrapper やスタイルモジュールを作成する際に利用する複数の演算子 (`Operator`), さらに `styles/` にいくつかのスタイルモジュールの例が用意されている。

Mac 版の場合 `/blender.app/Contents/Resources/2.78/scripts/freestyle/` に配置されている。

```
│       ├── freestyle
│       │   ├── modules
│       │   │   ├── freestyle
│       │   │   │   ├── __init__.py
│       │   │   │   ├── chainingiterators.py
│       │   │   │   ├── functions.py
│       │   │   │   ├── predicates.py
│       │   │   │   ├── shaders.py
│       │   │   │   ├── types.py
│       │   │   │   └── utils.py
│       │   │   └── parameter_editor.py
│       │   └── styles
│       │       ├── anisotropic_diffusion.py
│       │       ├── apriori_and_causal_density.py
│       │       ├── ...

```

```python
>>> dir(freestyle)
['__builtins__',
 ...
 'chainingiterators',
 'functions',
 'predicates',
 'shaders',
 'types',
 'utils']
```

`parameter_editor.py` は Blender UI 用のパラメータエディタを提供する Python スクリプト。

#### 3) SVG 出力アドオン

Mac 版の場合 `/blender.app/Contents/Resources/2.78/scripts/addons/render_freestyle_svg.py` に配置されている。

Freestyle から SVG を出力する Python のアドオン [Freestyle SVG Exporter](https://www.blender.org/manual/render/freestyle/export_svg.html) である。

Blender の本家リポジトリ以外に GitHub にもリポジトリがある。しかし微妙にバージョンが古いような気がする。

* [folkertdev/freestyle-svg-exporter](https://github.com/folkertdev/freestyle-svg-exporter)

SVG レンダリングを主に担当しているのは `SVGPathShader` と `SVGFillBuilder` というクラスである。

アドオンを改造する場合は、以下のようにテスト用の blender ファイルを作成しコマンドラインでレンダリングするという手があるようだ。

```sh
$ ~/blender/blender.app/Contents/MacOS/blender -b ~/Desktop/blender/fs_test.blend -x 1 -o //render -f 1 | grep -v "^Fra"
Read new prefs: /Users/unikko/Library/Application Support/Blender/2.78/config/userpref.blend
found bundled python: /Users/unikko/blender/blender.app/Contents/MacOS/../Resources/2.78/python
read blend: /Users/unikko/Desktop/blender/fs_test.blend
Saved: '/Users/unikko/Desktop/blender/render0001.png'
 Time: 00:00.16 (Saving: 00:00.07)

SVG Export: writing to /Users/unikko/Desktop/blender/render0001.svg

Blender quit
$
```

Blender のアドオン開発については nutti 氏の[はじめてのBlenderアドオン開発](https://www.gitbook.com/book/nutti/introduction-to-add-on-development-in-blender/details)で詳細に解説されている。


## Misc

### Interface0D, Interface1D

Freestyle では操作対象が 0D と 1D と区別されており、それぞれについて演算 (Operators) が用意されている。0D はゼロ次元のエレメントである vertex など、1D は１次元のエレメントである stroke などを扱うようだ。

### Unary と Binary

Unary function は１つの入力で定義される関数。たとえば `++a` や `-b` など。一方 Binary function は２つの入力で定義される関数。Freestyle だと２つの stroke を比較する関数などが用意されているようである。



### Python objects

Python 用のオブジェクトは [`freestyle.types`](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#module-freestyle.types) モジュールに含まれている。


```python
>>> from freestyle.types import FEdge
>>> help(FEdge)
Help on class FEdge in module builtins:

class FEdge(Interface1D)
 |  Class hierarchy: :class:`Interface1D` > :class:`FEdge`
 |
 |  Base Class for feature edges.  This FEdge can represent a silhouette,
 |  a crease, a ridge/valley, a border or a suggestive contour.  For
 |  silhouettes, the FEdge is oriented so that the visible face lies on
```


#### [FEdge (fedge)](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#freestyle.types.FEdge)

[`/freestyle/intern/python/Interface1D/BPy_FEdge.h`](https://git.blender.org/gitweb/gitweb.cgi/blender.git/blob/HEAD:/source/blender/freestyle/intern/python/Interface1D/BPy_FEdge.h)

feature edge のこと。辺のため２つの頂点 (vertex) で構築される。

ポリゴン (shape) には様々な辺 (edge) が含まれているが、NPR で最終的にレンダリングされるのはそのうちの一部だけである。代表的なものに `silhouette`, `border`, `crease`, `ridge`, `valley`, `suggestive contour` があり、Freestyle では辺をこれらに分類するためにこのクラスを用意しているようだ。Freestyle で使用される線は [`Nature.h`](https://git.blender.org/gitweb/gitweb.cgi/blender.git/blob/HEAD:/source/blender/freestyle/intern/winged_edge/Nature.h) で定義されており、この他にも `MATERIAL_BOUNDARY` やユーザで辺を直接指定できる `EDGE_MARK` も定義されているようである。


#### [ViewEdge](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#freestyle.types.ViewEdge)

[`/freestyle/intern/python/Interface1D/BPy_ViewEdge.h`](https://git.blender.org/gitweb/gitweb.cgi/blender.git/blob/HEAD:/source/blender/freestyle/intern/python/Interface1D/BPy_ViewEdge.h)

> [TODO] おそらく複数の fedge がつながったものが view edge を構成するのだと思うけど、よくわからないので調べる

以下のように fedge から view edge にアクセスすることができる。


`/freestyle/utils.py`

```python
def get_object_name(stroke):
    """Returns the name of the object that this stroke is drawn on."""
    fedge = stroke[0].fedge
    if fedge is None:
        return None
    return fedge.viewedge.viewshape.name
```


#### [Stroke](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#freestyle.types.Stroke)

[`/freestyle/intern/stroke/Stroke.h`](https://git.blender.org/gitweb/gitweb.cgi/blender.git/blob/HEAD:/source/blender/freestyle/intern/stroke/Stroke.h)

以下のようにストロークの素材 `MediumType` がいくつか定義されているようである。

```C
	/*! The different blending modes available to similate the interaction media-medium. */
	typedef enum {
		DRY_MEDIUM,     /*!< To simulate a dry medium such as Pencil or Charcoal.*/
		HUMID_MEDIUM,   /*!< To simulate ink painting (color substraction blending).*/
		OPAQUE_MEDIUM,  /*!< To simulate an opaque medium (oil, spray...).*/
	} MediumType;
```

stub


#### [ViewShape](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.types.html#freestyle.types.ViewShape)

[`/freestyle/intern/python/BPy_ViewShape.h`](https://git.blender.org/gitweb/gitweb.cgi/blender.git/blob/HEAD:/source/blender/freestyle/intern/python/BPy_ViewShape.cpp)

freestyle へ入力された立体 (shape) について view vertex や view edge の情報を集約するクラスのようである。




## 参考文献

* Non-Photorealistic Rendering (NPR) については15年以上前で古いがこちらがまとまっている - [SIGGRAPH 99 Full Day Course: Non-Photorealistic Rendering](http://www.mrl.nyu.edu/publications/npr-course1999/)

* [Blender NPR – Dedicated to Non-Photorealistic and Expressive Rendering](http://blendernpr.org/)