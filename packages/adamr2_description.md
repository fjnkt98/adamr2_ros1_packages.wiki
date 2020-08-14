# `adamr2_description`パッケージについて

## パッケージの目的

このパッケージは，ロボットの構造を記述するためのフォーマットである[URDF](http://wiki.ros.org/urdf)(Unified Robot Description Format)を定義するためのパッケージです．

URDFを直接書くのは面倒なので，[xacro](http://wiki.ros.org/xacro)を使ってプログラマブルに記述しています．

このパッケージの`urdf/`ディレクトリ内にADAMR2の構造を記述したxacroファイルが格納されています．  
`mesh/`ディレクトリにはロボットの見た目を表すためのSTLファイルが格納されています．  
また，ロボットの見た目を確認するためのlaunchファイルが置かれています．  
`rviz/`ディレクトリにはロボットの見た目を確認する際のRVizの設定ファイルが置かれています．

## launchファイルについての説明

URDFの記述が正しいかどうかを確認するために，URDFによって定義されたロボットの見た目をRvizで表示するだけのlaunchファイル`adamr2_display.launch`があります．

`roslaunch`コマンドで実行することで，Rviz上にロボットのモデルが表示されます．

```bash
roslaunch adamr2_description adamr2_display.launch
```
