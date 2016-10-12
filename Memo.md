チノちゃんの NPR なイラスト・アニメーションを 3D モデルから生成する手法を検討する。このプロジェクトの目標は、手描きで作成された絵とほぼ同等のクオリティのイラストを3Dモデルから生成するソフトウェアを作成することである。生成に必要なパラメータはユーザが操作したり、あるいは統計的機械学習により獲得し適用する。

ここではイラスト生成において役に立ちそうな論文やソフトウェアを個人的に整理している。筆者のうにっこはペンでマンガやイラストを描く訓練をしたことが無く、また3Dモデリングの経験も治具をいくつか作成した以外ほぼ無い。しかしソフトウェアでどこまで手描きイラストやアニメーションに迫れるかということに今のところ興味がある。

*ざっくばらんに書いているのでうにっこの主観や不正確な記述が含まれています。*


### 背景

昨今 Deep Learning ムーブメントにより [waifu2x](https://github.com/nagadomi/waifu2x) のように高品質なアップコンバーターが発表され活用されたり、[DCGANを使ってコンピュータにイラストを描かせる](https://nico-opendata.jp/ja/index.html)ような試みが行われている。また従来の写実的ではない 3D レンダリング手法 NPR (Non-photorealistic rendering) がオープンソースの3Dソフトウェアである Blender 等で扱えるようになり、[藤原佑介氏](https://sites.google.com/site/ghostbrain3dex/)は商用漫画で積極的に活用したり表現を研究されている。このようにコンピュータをより濃く活用した、従来では考えられなかったアプローチのイラスト・マンガの作成方法の探求が行われている。

# 手順

* [1. キャラクター素体の作成とカメラ配置](#bare)
* [2. 輪郭線の抽出](#contour-extract)
* [3. 輪郭線の編集](#contour-edit)
* [4. 色彩の編集](#color-edit)

## <a name="bare">1. キャラクター素体の作成とカメラ配置</a>

3Dキャラクターモデリングの種々の文献に従って作成・配置する。

キャラクターのポーズについては、現実世界では無理のあるものだったり印象的なものであることが多い。イラストを作成するにあたっては現実の人間よりも広めに可動域をとった方が良いかもしれない。


#### 物体のポーズ推定

[OpenCV: Real Time pose estimation of a textured object](http://docs.opencv.org/3.1.0/dc/d2c/tutorial_real_time_pose.html)

## <a name="contour-extract">2. 輪郭線の抽出</a>

Blender の [Freestyle](https://www.blender.org/manual/en/render/freestyle/index.html) 実装を利用する。その他、必要なモジュールを [Python Scripting Mode](https://www.blender.org/manual/en/render/freestyle/python.html) で作成する。また法線データも（後のフェーズで利用するため）別に保存する。


## <a name="contour-edit">3. 輪郭線の編集</a>

### 二次元の嘘をどうアルゴリズムとして表現するか

パースやデッサンなどはすでに存在する3Dモデルからの投影により正確さが担保されている。どのように輪郭線を崩すかが問題である。

人間が視覚から三次元物体を認知するプロセスは、両眼の視覚情報から三次元オブジェクトを推定する不良設定問題である。そのため人間は太陽光源が頭上に存在するという常識など、視覚情報だけでなく様々な情報を利用して物体を視ている [\[1\]](#ref1)。

3Dソフトウェアでレンダリングされた物体の輪郭線は手描きのイラストとは違う印象を与える。イラストにおけるもっともらしい輪郭線はそれを描くイラストレーターによってそれぞれ異なり、個性が表現されていると言えるだろう。イラストの輪郭線の美しさは、単なる三次元から二次元への投影図の正確さだけではない尺度（ゲシュタルト心理学や文化的コンテクストなど）によって評価されるのではないかと考える。

このような線（ストローク）の個性をソフトウェアで取り扱うのはかなり難しそうだが、いくつかヒントがあるかもしれない。たとえば以下のように3Dキャラクターは画面レイアウトに応じて目などの特徴的な部分が立体的にかなり歪められていることがある。

<blockquote class="twitter-tweet" data-lang="en"><p lang="ja" dir="ltr"><a href="https://twitter.com/kohta0130">@kohta0130</a> 質問がたくさん来たので、こういうことです。顔を変形させなかったら、顎下のシルエットラインの影響で太って見えたり、受け口っぽく見えるんですよね。 <a href="https://t.co/p26F4zJlCb">pic.twitter.com/p26F4zJlCb</a></p>&mdash; 森江康太 Kohta Morie (@kohta0130) <a href="https://twitter.com/kohta0130/status/717962037008044032">April 7, 2016</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

正確な投影だとパーツが潰れてしまうような方向からの場合、審美的側面からパーツが潰れないよう歪めて描かれるのかもしれない（あるいは、そもそもそのような構図でイラストが描かれたりすることは無いのかもしれない）。



### ストロークのシミュレーション

#### ロボティクス的アプローチ

人間の腕と手による経路計画問題 (motion planning) としてストロークを捉える。人間の肩から先は７自由度と言われているが、一般にペンタブや液タブで線を入力する際の時間などを考慮すると、人間が描ける線の種類は自ずと狭まると考えられる。

ただし俊敏さや位置決め精度といったアクチュエータ的視点で見ると、人間はロボットと比べて極めて優れているため留意する必要がある。


#### NN 的アプローチ

[sketch-rnn by hardmaru](https://github.com/hardmaru/sketch-rnn) - RNN と Mixture Density Networks による偽漢字の生成。

このアプローチを使えば、既存のベクター画像から人間の物理的制約や文化的コンテクストを内包したストロークを獲得できるのではないか。

### ストロークのクリーニング

[Learning to Simplify: Fully Convolutional Networks for Rough Sketch Cleanup
Edgar Simo-Serra\*, Satoshi Iizuka\*, Kazuma Sasaki, Hiroshi Ishikawa (* equal contribution)
ACM Transactions on Graphics (SIGGRAPH), 2016](http://hi.cs.waseda.ac.jp/~esimo/ja/research/sketch/) - FCN によるラフスケッチの自動線画化。


### 輪郭線の評価・特徴量抽出

#### Elliptic Fourier descriptors (EFD)

Closed contour の特徴量抽出手法の一つ。

[Learning a Manifold of Fonts. Neill D.F. Campbell and Jan Kautz, SIGGRAPH 2014](http://vecg.cs.ucl.ac.uk/Projects/projects_fonts/projects_fonts.html) - EFD と GPLVM による manifold を用いたフォント間の形状補間。

#### [TODO] open shape の特徴量抽出手法を調べる


### ストロークのベクター形式のデータセット

[How Do Humans Sketch Objects? ACM Transactions on Graphics (Proc. SIGGRAPH 2012)
Mathias Eitz, James Hays and Marc Alexa](http://cybertron.cg.tu-berlin.de/eitz/projects/classifysketch/) - 素人による250カテゴリについてのスケッチのデータセット(20,000枚)。多クラスSVMによるカテゴリ判別の正解率は56%（人間の場合73%）。t-SNE による manifold 生成など。



## <a name="color-edit">4. 色彩の編集</a>

### 水彩レンダリング

[Art-directed Watercolor Rendered Animation, Montesdeoca, Santiago E.; Seah, Hock-Soon; Rall, Hans-Martin, NPAR’16 Proceedings of the Workshop on Non-Photorealistic Animation and Rendering](http://artineering.io/articles/Art-directed-Watercolor-Rendered-Animation/) - 水彩の技法や性質からアルゴリズムを構築しレンダリングパイプラインを作成している。また GPU での高速化も行っている（[Vimeo](https://vimeo.com/166629502)）。

### NN 的アプローチ（Neural Style Transfer）

[jcjohnson/neural-style](https://github.com/jcjohnson/neural-style) - Torch implementation of neural style algorithm

[Artistic style transfer for videos by Manuel Ruder, Alexey Dosovitskiy, Thomas Brox](http://arxiv.org/abs/1604.08610) - アニメーションのような連続したフレームでも一貫性をもってスタイル変換できている（[YouTube](https://www.youtube.com/watch?v=Khuj4ASldmU)）。

# アニメーション

VR などで表現されるキャラクターモーション生成において重要。上記のようなレンダリングパイプラインが構築できれば、アニメーション表現も可能になるだろう。

しかし、60FPS でレンダリングされたスムースなキャラクターモーションが必ずしも求められている表現手法とは限らない。アニメ的な時間表現の方が実際には自然に見える可能性もある。

### 自然な中割りを獲得する

[Style-based inverse kinematics. GROCHOW, K., MARTIN, S. L., HERTZMANN, A., AND POPOVIĆ, Z. ACM Transactions on Graphics 2004.](http://grail.cs.washington.edu/projects/styleik/) - GPLVM によって表現されたモーションを獲得する手法（[YouTube](https://www.youtube.com/watch?v=X5Z7ZJ39zAA)）。

上の研究によりモーションの混合分布が生成できるので、そこからアニメ的に自然な時間表現の経路を考える。もしかしたら、あるフレームでは早く時間を進めたり遅くしたり、あるいはスキップするような easing function を機械学習で獲得し適用することで自然な感じに近づくのかもしれない。既存のキャラクターの動きの抽出は以下の研究が参考になるかもしれない。

[Shih-En Wei, Varun Ramakrishna, Takeo Kanade, Yaser Sheikh, "Convolutional Pose Machines", CVPR 2016.](http://pearl.vasc.ri.cmu.edu/cpm/) - CNN で写真から人体ポーズを推定する。

ただ、マンガのような表現でうまくポーズを推定できるかどうかは分からない。

自然な中割りを生成するには easing function だけでなくアグレッシブな輪郭線の変形操作も必要かもしれない。


### これから読む

* Vector Graphics Animation with Time-Varying Topology: Boris Dalstein, Rémi Ronfard, Michiel van de Panne
* Data-driven Segmentation and Labeling of Freehand Sketches: Zhe Huang Hongbo Fu Rynson W.H. Lau
* Computing Smooth Surface Contours with Accurate Topology: Pierre Bénard, Aaron Hertzmann, Michael Kass
* Active Strokes: Coherent Line Stylization for Animated 3D Models: Pierre Bénard, Jingwan Lu, Forrester Cole, Adam Finkelstein, Joëlle Thollot

# 参考文献

<a name="ref1">[1] Snowden, R. J., Thompson, P., & Troscianko, T. (2006). Basic vision: An introduction to visual perception. Oxford: Oxford University Press.</a>