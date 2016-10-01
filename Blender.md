Mac OS X 10.10.5 で確認しています。

## Blender への pip のインストール

Blender 内部で使用されている python は Mac 版だと `/blender.app/Contents/Resources/2.78/python/bin/python3.5m` にあるようです。pip のインストールは公式ページ (https://pip.pypa.io/en/stable/installing/) の例で特に問題なく動作します。

pip をインストールする場合は Blender が一度起動されている必要があるようです。私の環境の場合、一度も起動しないまま pip のインストールを行い Blender を起動すると `Blender is damaged and can't be opened` というエラーが発生します。おそらく md5 などのハッシュ値を初回起動時にチェックしているのではないかと推測しています。

blender が `~/blender/` にインストールされている場合は、以下のように pip をインストールします。

```sh
$ mkdir ~/blender/misc/
$ cd ~/blender/misc/
$ curl -O https://bootstrap.pypa.io/get-pip.py
$ ~/blender/blender.app/Contents/Resources/2.78/python/bin/python3.5m get-pip.py
Collecting pip
  Downloading pip-8.1.2-py2.py3-none-any.whl (1.2MB)
    100% |████████████████████████████████| 1.2MB 834kB/s 
Collecting setuptools
  Downloading setuptools-28.1.0-py2.py3-none-any.whl (467kB)
    100% |████████████████████████████████| 471kB 1.8MB/s 
Collecting wheel
  Downloading wheel-0.29.0-py2.py3-none-any.whl (66kB)
    100% |████████████████████████████████| 71kB 7.8MB/s 
Installing collected packages: pip, setuptools, wheel
Successfully installed pip-8.1.2 setuptools-28.1.0 wheel-0.29.0
```

インストールが完了すると `~/blender/blender.app/Contents/Resources/2.78/python/bin/` に `pip`, `pip3`, `pip3.5` が追加されます。

> :memo: Memo

> Blender 2.77 の場合以下の問題で pip がインストールできないようでした。Blender 2.78 だと修正されているので Blender 2.78 を使用するのが良いでしょう。

> * Include modules needed for Blenders python to run pip https://developer.blender.org/D1805


## scipy, scikit-learn のインストール

Blender python にはすでに [numpy](http://www.numpy.org/) がインストールされています。pip を使いいろいろなライブラリをインストールしてみましょう。

```sh
$ ~/blender/blender.app/Contents/Resources/2.78/python/bin/pip3.5 install scipy scikit-learn
Collecting scipy
  Using cached scipy-0.18.1-cp35-cp35m-macosx_10_6_intel.macosx_10_9_intel.macosx_10_9_x86_64.macosx_10_10_intel.macosx_10_10_x86_64.whl
Collecting scikit-learn
  Using cached scikit_learn-0.18-cp35-cp35m-macosx_10_6_intel.macosx_10_9_intel.macosx_10_9_x86_64.macosx_10_10_intel.macosx_10_10_x86_64.whl
Requirement already satisfied (use --upgrade to upgrade): numpy>=1.7.1 in /Users/unikko/blender/blender.app/Contents/Resources/2.78/python/lib/python3.5/site-packages (from scipy)
Installing collected packages: scipy, scikit-learn
Successfully installed scikit-learn-0.18 scipy-0.18.1
```

Blender の Python console でライブラリがインポートできれば成功です。



## Freestyle



stub


## Open Sound Control で Blender と通信する


stub

