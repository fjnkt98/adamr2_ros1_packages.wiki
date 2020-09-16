# `adamr2_gazebo`パッケージについて

## このパッケージの目的

このパッケージには，ADAMR2をGazebo上で動かすためのlaunchファイルが格納されています．

## launchファイルについて

`launch/`ディレクトリには，以下のlaunchファイルが置かれています．

- empty.launch
- willowgarage.launch

各launchファイルは，Gazeboの起動，URDFのスポーン，コントローラの起動を行います．
launchファイルを実行することで，制御指令によって動くロボットがスポーンした状態のGazeboを立ち上げることができます．

`empty.launch`は空のワールドでのシミュレーションを行うlaunchファイルです．

`willowgarage.launch`は，[Willow Garage](http://wiki.ros.org/simulator_gazebo/Tutorials/WillowGarageWorld)のワールドでのシミュレーションを行うlaunchファイルです．
とある会社のオフィスを模したワールドで，簡単なSLAMやナビゲーション等の実験を行うのに好都合です．

どちらのファイルを使う場合でも，以下のようなコマンドを実行することによってGazeboシミュレーション内での走行実験を行うことができます．

```bash
roslaunch adamr2_gazebo empty.launch # 空のワールド
roslaunch adamr2_gazebo willowgarage.launch # ウィロウガレージのワールド
```

ゲームパッドによる手動操縦のシミュレーションを行う場合は，`adamr2_bringup`パッケージの`joy.launch`を立ち上げます．

```bash
roslaunch adamr2_bringup joy.launch
```
