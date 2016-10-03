うにっこの Freestyle の個人的なメモです。ファイルパス等は Mac OS X 版 Blender 2.78 を参考にしています。

*現在更新中です。記事の内容は不正確な場合があります。*

### 論文

stub

### Blender API

Freestyle の Python API のドキュメントは以下に存在する。

* [Blender 2.78.0 0b13b7a - API documentation » Freestyle Module (freestyle)](https://www.blender.org/api/blender_python_api_2_78_release/freestyle.html)


### コードガイド

#### mathutils

Freestyle では Blender Python API 向け（違うかも）の `mathutils` というモジュールが利用されている。このモジュールには `Color`, `Euler`, `Matrix`, `Quaternion`, `Vector` というクラスが定義されている。

* [Blender 2.78.0 0b13b7a - API documentation » Math Types & Utilities (mathutils)](https://www.blender.org/api/blender_python_api_2_78_release/mathutils.html)


#### Freestyle


Freestyle のコードは主に C++ と Python 用のコードに分かれている模様。


1) [git repository /freestyle]


(https://git.blender.org/gitweb/gitweb.cgi/blender.git/tree/HEAD:/source/blender/freestyle)  (C++ extension)

これは C++ 拡張としてコンパイルされ Blender 環境で _freestyle モジュールとして提供されている。

```python

>>> import _freestyle
>>> dir(_freestyle)
['AdjacencyIterator', 'BBox', 'BackboneStretcherShader', 'BezierCurveShader', 'BinaryPredicate0D', 'BinaryPredicate1D', 'BlenderTextureShader', 'CalligraphicShader', 'Chain', 'ChainPredicateIterator', 'ChainSilhouetteIterator', 'ChainingIterator', 'ChainingTimeStampF1D', 'ColorNoiseShader', 'ConstantColorShader', 'ConstantThicknessShader', 'ConstrainedIncreasingThicknessShader', 'ContextFunctions', 'ContourUP1D', 'Curvature2DAngleF0D', 'Curvature2DAngleF1D', 'Curve', 'CurveNatureF0D', 'CurveNatureF1D', 'CurvePoint', 'CurvePointIterator', 'DensityF0D', 'DensityF1D', 'DensityLowerThanUP1D', 'EqualToChainingTimeStampUP1D', 'EqualToTimeStampUP1D', 'ExternalContourUP1D', 'FEdge', 'FEdgeSharp', 'FEdgeSmooth', 'FalseBP1D', 'FalseUP0D', 'FalseUP1D', 'GetCompleteViewMapDensityF1D', 'GetCurvilinearAbscissaF0D', 'GetDirectionalViewMapDensityF1D', 'GetOccludeeF0D', 'GetOccludeeF1D', 'GetOccludersF0D', 'GetOccludersF1D', 'GetParameterF0D', 'GetProjectedXF0D', 'GetProjectedXF1D', 'GetProjectedYF0D', 'GetProjectedYF1D', 'GetProjectedZF0D', 'GetProjectedZF1D', 'GetShapeF0D', 'GetShapeF1D', 'GetSteerableViewMapDensityF1D', 'GetViewMapGradientNormF0D', 'GetViewMapGradientNormF1D', 'GetXF0D', 'GetXF1D', 'GetYF0D', 'GetYF1D', 'GetZF0D', 'GetZF1D', 'GuidingLinesShader', 'Id', 'IncreasingColorShader', 'IncreasingThicknessShader', 'IncrementChainingTimeStampF1D', 'IntegrationType', 'Integrator', 'Interface0D', 'Interface0DIterator', 'Interface1D', 'Iterator', 'Length2DBP1D', 'LocalAverageDepthF0D', 'LocalAverageDepthF1D', 'Material', 'MaterialF0D', 'MediumType', 'Nature', 'Noise', 'NonTVertex', 'Normal2DF0D', 'Normal2DF1D', 'Operators', 'Orientation2DF1D', 'Orientation3DF1D', 'PolygonalizationShader', 'QuantitativeInvisibilityF0D', 'QuantitativeInvisibilityF1D', 'QuantitativeInvisibilityUP1D', 'ReadCompleteViewMapPixelF0D', 'ReadMapPixelF0D', 'ReadSteerableViewMapPixelF0D', 'SShape', 'SVertex', 'SVertexIterator', 'SameShapeIdBP1D', 'SamplingShader', 'ShapeIdF0D', 'ShapeUP1D', 'SmoothingShader', 'SpatialNoiseShader', 'Stroke', 'StrokeAttribute', 'StrokeShader', 'StrokeTextureStepShader', 'StrokeVertex', 'StrokeVertexIterator', 'TVertex', 'ThicknessNoiseShader', 'TimeStampF1D', 'TipRemoverShader', 'TrueBP1D', 'TrueUP0D', 'TrueUP1D', 'UnaryFunction0D', 'UnaryFunction0DDouble', 'UnaryFunction0DEdgeNature', 'UnaryFunction0DFloat', 'UnaryFunction0DId', 'UnaryFunction0DMaterial', 'UnaryFunction0DUnsigned', 'UnaryFunction0DVec2f', 'UnaryFunction0DVec3f', 'UnaryFunction0DVectorViewShape', 'UnaryFunction0DViewShape', 'UnaryFunction1D', 'UnaryFunction1DDouble', 'UnaryFunction1DEdgeNature', 'UnaryFunction1DFloat', 'UnaryFunction1DUnsigned', 'UnaryFunction1DVec2f', 'UnaryFunction1DVec3f', 'UnaryFunction1DVectorViewShape', 'UnaryFunction1DVoid', 'UnaryPredicate0D', 'UnaryPredicate1D', 'VertexOrientation2DF0D', 'VertexOrientation3DF0D', 'ViewEdge', 'ViewEdgeIterator', 'ViewMap', 'ViewMapGradientNormBP1D', 'ViewShape', 'ViewVertex', 'WithinImageBoundaryUP1D', 'ZDiscontinuityF0D', 'ZDiscontinuityF1D', '__doc__', '__loader__', '__name__', '__package__', '__spec__', 'blendRamp', 'evaluateColorRamp', 'evaluateCurveMappingF', 'getCurrentScene', 'integrate', 'orientedViewEdgeIterator']
```


2) `/blender.app/Contents/Resources/2.78/scripts/freestyle/`   (Python)


主に上記の C++ 拡張の Python wrapper API と、Blender UI 用のパラメータエディタが用意されている。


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
['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__', 'chainingiterators', 'functions', 'predicates', 'shaders', 'types', 'utils']
```


また、これらとは別に Freestyle に関係するプログラムとして SVG 出力用のアドオンである `render_freestyle_svg.py` が以下のディレクトリに存在する。


* `/blender.app/Contents/Resources/2.78/scripts/addons/render_freestyle_svg.py`


Python のスクリプト自体は [type hints](https://www.python.org/dev/peps/pep-0484/) を利用していたりと、Python 3 の比較的新しい機能が使われているようである。

