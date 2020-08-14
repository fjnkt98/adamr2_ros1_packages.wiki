# `adamr2_control`パッケージについて

## パッケージの目的

このパッケージには，ADAMR2を制御するための`ros_control`のコントローラを起動するlaunchファイル，及び`YP-Spur`を起動するためのシェルスクリプトが置かれています．

## launchファイルについて

`launch/`ディレクトリには，2つのlaunchファイルが置かれています．

1つは`adamr2_control.launch`で，これは実機用のlaunchファイルです．

もう1つは`adamr2_control_sim.launch`で，これはGazeboシミュレーションのためのlaunchファイルです．

## YP-Spur起動用シェルスクリプトについて

ADAMR2はモータの制御に[YP-Spur](https://www.roboken.iit.tsukuba.ac.jp/platform/wiki/yp-spur/index)を使用しています．

実際のシステムでは，モータドライバとの通信プログラムである`ypspur-coordinater`を起動し，ROSノード(`adamr2_driver_node`)と通信することでROSからモータを制御しています．

このシェルスクリプトは`ypspur-coordinator`を起動するためのシェルスクリプトです．スクリプトはlaunchファイルから呼び出されます．

## パラメータファイルについて

`config/`ディレクトリには，`ros_control`のコントローラである`diff_driver_controller`のパラメータ設定ファイル(実機・シミュレーションそれぞれ)と，モータドライバに送信するパラメータファイル(`adamr2.param`)が置かれています．

ADAMR2は`ros_control`に対応しているので，実機とシミュレーションの両方を同じコントローラで動かすことができます．それなのに何故パラメータファイルが2つあるのかというと，車輪のトレッドのパラメータ設定の使用が実機とシミュレーション(Gazebo)で異なるからです．

車輪のトレッドは`wheel_separation`というパラメータで指定します．実機では車輪の中心の間隔の距離を指定するのですが，Gazeboでは何故か車輪の外側間の距離を指定する必要があります．
この仕様のせいで，実機とシミュレーションで同じパラメータを適用するとオドメトリがズレてしまいます．
そのため，パラメータファイルを2つ用意し，それぞれで読み込ませています．

尚，2つのファイルで異なる部分は`wheel_separation`の数値のみです．その他のパラメータに大きな差異はありません．
