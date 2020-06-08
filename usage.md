# パッケージの使い方

各パッケージに含まれる`launch`ファイルを実行することで各種機能を利用できます．

## シミュレータ編

### シミュレーションワールドの立ち上げ

**adamr2_gazebo**パッケージには，Gazeboシミュレータを起動し，シミュレータ内にロボットをスポーンさせる`launch`ファイルが用意されています．  
この`launch`ファイルは他の`launch`ファイルからも利用される最も基本的な`launch`ファイルです．

現在，2種類のワールドを用意しています．空のワールドとWillow Garageワールドです．
`launch`ファイルは以下の2つです．

- `adamr2_empty.launch`
- `adamr2_willowgarage.launch`

`roslaunch`コマンドで呼び出すことで，Gazeboアプリケーションを立ち上げ，ワールドを読み込み，ロボットをスポーンさせることができます．

```bash
$ roslaunch adamr2_gazebo adamr2_empty.launch # 空のワールドの場合
$ roslaunch adamr2_gazebo adamr2_willowgarage.launch # Willow Garageワールドの場合
```

#### Tips: Gazeboの起動に失敗したときは

コンピュータを起動してから初めてGazeboを起動するとき，Gazeboの起動に失敗する場合があります．
その場合は，一度Gazeboを単体で起動し，終了してから`launch`ファイルを起動することで対処可能です．

以下のコマンドでGazeboを単体で起動することができます．

```bash
$ gazebo
```

### シミュレータ内で手動操縦

ワールドの立ち上げと，ゲームパッドによる手動操縦のためのノードを立ち上げる`launch`ファイルも用意されています．

こちらも2種類のワールドを用意しています．

```bash
$ roslaunch adamr2_gazebo adamr2_empty_teleop.launch # 空のワールドの場合
$ roslaunch adamr2_gazebo adamr2_willowgarage_teleop.launch # Willow Garageワールドの場合
```

この`launch`ファイルは，先節で説明した`adamr2_empty.launch`または`adamr2_willowgarage.launch`と，ゲームパッドを起動する`launch`ファイル(**adamr2_bringup**内の`joy.launch`)を呼び出しているだけです．
なので，これらの`launch`ファイルを別々に呼び出しても同様のことが実現可能です．あくまで動作テストを楽に行うための`launch`ファイルです．

### シミュレータ内でSLAM



### シミュレータ内でNavigation

TODO: Navigationの手順

## 実機編