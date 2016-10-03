うにっこの Freestyle の個人的なメモです。ファイルパス等は Mac OS X 版 Blender 2.78 を参考にしています。

*現在更新中です。記事の内容は不正確な場合があります。*



## Blender manual

* [Freestyle — Blender Manual](https://www.blender.org/manual/render/freestyle/index.html)

## Blender API

Python API のドキュメントは以下に存在する。

* [Blender 2.78.0 0b13b7a - API documentation » Freestyle Module (freestyle)](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.html)




## 論文

stub



## コードガイド

### mathutils

Freestyle では Blender Python API 向け（違うかも）の `mathutils` というモジュールが利用されている。

このモジュールには `Color`, `Euler`, `Matrix`, `Quaternion`, `Vector` というクラスが定義されている（内部は C で実装されている）。

* [Blender 2.78.0 0b13b7a - API documentation » Math Types & Utilities (mathutils)](https://www.blender.org/api/blender_python_api_2_78_release/mathutils.html)


### Freestyle


Freestyle のコードは主に内部処理を担当する C++ とそれを利用するための Python wrapper に分かれる。

Python のスクリプト自体は [type hints](https://www.python.org/dev/peps/pep-0484/) を利用していたりと、Python 3 の比較的新しい機能が使われているようである。


#### 1) [git repository /freestyle](https://git.blender.org/gitweb/gitweb.cgi/blender.git/tree/HEAD:/source/blender/freestyle)  (C++ extension)

これは C++ 拡張としてコンパイルされ Blender 環境で `_freestyle` モジュールとして提供されている。


#### 2) Python wrapper

上記の C++ 拡張の Python wrapper や `style modules` を作成する際に利用する `Operator` が定義されている。

`/blender.app/Contents/Resources/2.78/scripts/freestyle/` に存在する。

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

#### 3) `parameter_editor.py`

`/blender.app/Contents/Resources/2.78/scripts/freestyle/modules/parameter_editor.py`

Blender UI 用のパラメータエディタを提供する Python スクリプト。

#### 4) `render_freestyle_svg.py`

`/blender.app/Contents/Resources/2.78/scripts/addons/render_freestyle_svg.py`

Freestyle から SVG を出力する Python のアドオンである。
