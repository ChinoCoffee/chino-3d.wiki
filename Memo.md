チノちゃんの NPR (Non-photorealistic rendering) なイラスト・アニメーションを 3D モデルから生成する手法を素人なりに検討する。

Blender の FreeStyle 実装を参照する。必要なモジュールを Python で作成する。

## マンガ的誇張表現をどこまで求めるか

ある程度おとなしく、でも 3D で作成されたことが分からないくらいまで。人間によって作成された絵だと判定されれば成功と見なす。


## レンダリング用パイプラインの構築

大別して、

1. 輪郭線を崩すステップ
2. 色彩に風味 (scent) をつけるステップ
3. アニメーション


## 輪郭線

### 二次元の嘘をどう表現するか

アタリはすでに存在する3Dモデルからのレンダリングにより担保されている。問題はどのように崩すか。

人間が三次元物体を知覚するプロセスは、両眼の視覚情報から三次元オブジェクトを推定する不良設定問題である。

三次元でレンダリングされた物体の輪郭線は、二次元イラストでのもっともらしい輪郭線とは違う。おそらく二次元イラストでの輪郭線の美しさは、人間の中に存在する単なる三次元的ではない別の尺度（2D or 2D-3D mixed. さらに文化的コンテクスト）によって評価されている

また、キャラクターのとる体勢についても現実世界とは若干ズレており、人間にとって「印象的 or 刺激的」なものであることが多い。

### Elliptic Fourier Descriptor

Closed contour (閉曲線?) の特徴抽出手法の一つ。

[Learning a Manifold of Fonts](http://vecg.cs.ucl.ac.uk/Projects/projects_fonts/projects_fonts.html) - GPLVM による manifold を用いたフォント間の形状補間

### ストロークのシミュレーション

#### RNN 的アプローチ

[sketch-rnn by hardmaru](https://github.com/hardmaru/sketch-rnn) - RNN + Mixture Density Networks による偽漢字の生成。人間の物理的制約や文化的コンテクストを内包したストロークの manifold を獲得できると考えられる

#### ロボティクス的アプローチ

人間の手と腕の経路計画問題。自由度と制限時間を考慮すると、人間が描ける線の種類は自ずと決定される（次元圧縮できる）と考えられる。


#### データセット

スケッチのデータセット(20,000枚)

[How Do Humans Sketch Objects? ACM Transactions on Graphics (Proc. SIGGRAPH 2012)
Mathias Eitz, James Hays and Marc Alexa](http://cybertron.cg.tu-berlin.de/eitz/projects/classifysketch/)

## 色彩

### 水彩レンダリング

[Art-directed Watercolor Rendered Animation](http://artineering.io/articles/Art-directed-Watercolor-Rendered-Animation/)

### DNN を用いた手法

[neural style](https://github.com/jcjohnson/neural-style)

## アニメーション

当分先の話になるが VR などで表現されるキャラクターの構築に重要

60FPS でレンダリングされたスムースなキャラクターモーションが必ずしも求められている表現手法とは限らない。
アニメ的なタイムステップ表現の方が自然な場合もあるのではないか。

### 自然な中割りを獲得する

ただ等間隔なタイムステップでレンダリングしても不自然さが発生する

問題は、人間にとって特徴的？（印象的？）な量子化手法

[Style-based Inverse Kinematics](http://grail.cs.washington.edu/projects/styleik/) - PDF によって表現されたキャラクターモーションを獲得する手法。

PDF からもっとも特徴的な（人間にとって印象的な）タイムステップを獲得する手法を考える