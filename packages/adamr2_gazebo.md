# `adamr2_gazebo`パッケージについて

## このパッケージの目的

このパッケージには，ADAMR2をGazebo上で動かすためのlaunchファイルが格納されています．

## launchファイルについて

`launch/`ディレクトリには，以下のlaunchファイルが置かれています．

- adamr2_empty.launch
- adamr2_empty_teleop.launch
- adamr2_willowgarage.launch
- adamr2_willowgarage_teleop.launch

各launchファイルは，Gazeboの起動，URDFのスポーン，コントローラの起動を行います．
launchファイルを実行することで，制御指令によって動くロボットがスポーンした状態のGazeboを立ち上げることができます．

`adamr2_empty.launch`は空のワールドでのシミュレーションを行うlaunchファイルです．

`adamr2_empty_teleop.launch`は，`adamr2_empty.launch`と`joy.launch`を一気に起動するだけのlaunchファイルです．
動作確認を楽に行うためだけのlaunchファイルなので，使用する必要はありません．

`adamr2_willowgarage.launch`は，[Willow Garage](http://wiki.ros.org/simulator_gazebo/Tutorials/WillowGarageWorld)のワールドでのシミュレーションを行うlaunchファイルです．
とある会社のオフィスを模したワールドで，簡単なSLAMやナビゲーション等の実験を行うのに好都合です．

`admar2_willowgarage_teleop.launch`は，`adamr2_willowgarage.launch`と`joy.launch`を一気に起動するだけのlaunchファイルです．
こちらも動作確認用のlaunchファイルです．

---

Gazeboシミュレーションで自律移動の実験を行う際は，`*_teleop.launch`ファイルは使わないようにしましょう．
自律移動では速度指令がナビゲーションパッケージから送られ，それに従ってロボットが動きます．
ジョイスティックによる速度指令が混入すると，ロボットが誤作動を起こす恐れがあります．
`joy.launch`を同時に起動する`*_teleop.launch`ファイルは使わないようにしてください．
