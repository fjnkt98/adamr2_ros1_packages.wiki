# costmap_2dのパラメータ解説

ROS Navigation Stackのパッケージの1つである`costmap_2d`のパラメータについて解説する記事です．

## costmap_2dの概要

`costmap_2d`パッケージとは何かを[PX4 SITL Tutorial/Turtlebotを使ってマップを作る](https://uenota.github.io/dronedoc/slam/turtle_mapping.html#:~:text=costmap_2d%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%81%AF%E3%80%81%E3%83%AD%E3%83%9C%E3%83%83%E3%83%88%E3%81%AE,%E3%83%9E%E3%83%83%E3%83%97%E3%81%8C%E7%94%9F%E6%88%90%E3%81%95%E3%82%8C%E3%81%BE%E3%81%99%E3%80%82)から引用します．

> costmap_2dパッケージは、ロボットのナビゲーションに用いられる占有格子地図を生成するノードを提供するパッケージです。 占有格子地図はセンサ情報をもとに計算された障害物の存在確率を示す地図で、さらにロボットの形状や障害物の情報を考慮することでコストマップが生成されます。

`costmap_2d`パッケージによって提供されるコストマップは，Navigation Stackの親玉である`move_base`パッケージから利用されます．

コストマップはNavigation Stackの3つの主要機能(自己位置推定，経路計画，コストマップ)のうちの1つです．  
`costmap_2d`の設定をしっかり行わないと，うまくナビゲーションをすることができません．

## コストマップの設定仕様

Navigation Stackの親玉である`move_base`は，広域的コストマップ(`global_costmap`)と局所的コストマップ(`local_costmap`)の2つを用いてナビゲーションを行います．

それぞれのコストマップに関するパラメータは，は`move_base`の中で

- 広域的コストマップ：`move_base/global_costmap/*`
- 局所的コストマップ：`move_base/local_costmap/*`

という名前空間のもとでrosparamとして管理されています．両者は異なるものとして管理されていますが，元となるクラスは同一のものです．

`costmap_2d`のパラメータ設定の仕様はROS Hydroから大きく変わっており，Hydro以降はコストマップをレイヤーで管理するようになっています．
それぞれのレイヤーはプラグインの形で追加するようになっています．

プラグインの種類は[ROS Wiki/costmap_2d](http://wiki.ros.org/costmap_2d)に書かれているように，主に以下の4つがあります．

- **Static Map Layer**  
  SLAMによって生成した静的な地図を取り込むレイヤーです．
- **Obstacle Map Layer**  
  LaserScan型やPointCloud2型のデータを使用して，ロボット周囲にある障害物を表示します．
- **Inflation Layer**  
  ロボットが障害物にぶつからないように，障害物と判定されたセルを膨張させるレイヤーです．
- **Other Layers**
  - Social Costmap Layer
  - Range Sensor Layer  
    超音波センサなどで得たデータを取り込むレイヤーです．

ネットの記事や書籍ではHydro以前の設定方法で解説されていることが多いですが，やはりHydro以降の設定方法の方が詳細に設定することができます．

設定方法は[ROS講座115 costmapの設定を書く](https://qiita.com/srs/items/fba2c83b96d17b2680e6)に詳しく記述されています．本記事でもこのページを参考にしています．

## 広域的コストマップ(`global_costmap`)の設定

この節では`global_costmap`の設定について解説します．

`global_costmap`は広域的な障害物の情報を記録するコストマップで，多くの場合SLAMによって得られた事前地図の情報を元に構築します．

`global_costmap`では以下の2つのレイヤーを使用します．

- `static_layer`
- `inflation_layer`

### 設定ファイル(YAML)の例

設定ファイルの例を以下に示します．

```yaml
global_costmap:
  # Plugins
  plugins:
    - {name: static_layer, type: "costmap_2d::StaticLayer"}
    - {name: inflation_layer, type: "costmap_2d::InflationLayer"}
  
  # Coordinate frame and tf parameters
  global_frame: map
  robot_base_frame: base_footprint
  transform_tolerance: 0.2  # default: 0.2
  footprint: [[0.225, 0.3], [0.225, -0.3], [-0.225, -0.3], [-0.225, 0.3]]

  # Rate parameters
  update_frequency: 2.0     # default: 5.0
  publish_frequency: 2.0    # default: 0.0(disable)

  # Map management parameters
  rolling_window: false           # default: false
  always_send_full_costmap: false # default:false

  # parameters of each plugins
  static_layer:
    unknown_cost_value: -1      # default: -1
    lethal_cost_threshold: 100  # default: 100
    map_topic: map              # default: map
    first_map_only: false       # default: false
    subscribe_to_updates: true  # default: false
    track_unknown_space: false  # default: true
    use_maximum: false          # default: false
    trinary_costmap: true       # default: true

  inflation_layer:
    inflation_radius: 0.55      # default: 0.55
    cost_scaling_factor: 10.0   # default: 10.0
```

### 各項目についての解説

**global_costmap**(namespace)  
`move_base`では`move_base/global_costmap/*`という名前空間でパラメータの管理を行っているため，パラメータファイルのトップには`global_costmap`という名前で記述していきます．

**plugins**  
使用するプラグインをリストアップします．

**global_frame**  
tfのフレーム名を入れます．広域的コストマップでは`map`フレームが一般的に使われるので，それに値するフレームを設定します．

**robot_base_frame**  
ロボットのベースとなるtfフレームを設定します．一般的には`base_link`が使われますが，ADAMR2では`base_footprint`がそれに値するのでこれを設定しています．

**transform_tolerance**  
tfの遅延時間の最大許容量を秒単位で指定します．このパラメータは，システム内に存在しても問題ない程度の遅延を許容しつつ，tfツリーのリンクの喪失を防ぐための安全策として機能します．

`global_frame`で指定したリンクと，`robot_base_frame`で指定したリンクの間のtf変換が，`ros::Time::now()`の時刻よりも`transform_tolerance`秒だけ古くなったとき，ナビゲーションスタックはロボットを停止します．

**footprint**  
ロボットの外形線をこのパラメータで指定します．ロボットの基準フレームを原点として，外形線を座標のリストで指定します．

多くの場合，実際の外形線よりも大きめに設定しておきます．

**update_frequency**  
コストマップの更新の頻度です．Hzで指定します．
更新頻度が高いほど正確ですが，計算量が大きくなります．

**publish_frequency**  
コストマップの更新をトピックとして配信する頻度です．Hzで指定します．
0.0に設定すると可視化がうまくいきません．

**rolling_window**  
ロボットの周辺の一部だけのコストマップを使用するオプションです．詳しい説明は[What is "Rolling Window" used for?](https://answers.ros.org/question/223880/what-is-rolling-window-used-for/)でされています．

主に局所的コストマップで使用されるオプションなので，`global_costmap`ではfalseでよいでしょう．

**always_send_full_costmap**  
このパラメータをtrueにすると，コストマップの更新があった際，更新分を含めたコストマップ全体(`*/costmap`トピック)が更新されるようになります．
falseにすると，更新された部分だけが`*/costmap_update`トピックで配信されるようになります．

**static_layer/unknown_cost_value**  
`map_server`から渡された地図を読み込んだ際に，このパラメータで指定した値を持つセルをunknown領域と見なします
`static_layer/track_unknown_space`がfalseの場合，このパラメータで指定した値を持つセルは占有されていると見なされます．
値が-1に設定された場合，このパラメータは使用されません．0に設定された際も同様に使用されません．

**static_layer/lethal_cost_threshold**  
`map_server`から渡された地図を読み込んだ際に，リーサルコストとして見なす値を指定します．
リーサルコストについての詳しい解説は，[ROS Wiki/Inflation Costmap Plugin](http://wiki.ros.org/costmap_2d/hydro/inflation)などに記載されています．

**static_layer/map_topic**  
入力として使用する地図のトピック名です．

**static_layer/first_map_only**  
trueに設定すると，`map`トピックの最初のメッセージのみを読み取り，後のメッセージはすべて無視するようになります．

**static_layer/subscribe_to_updates**  
`map`トピックだけでなく，`map_update`トピックを購読するかを指定します．trueにしておくと良いでしょう．

**static_layer/track_unknown_space**  
unknown領域の扱い方を指定します．
trueにするとそのままunknown領域として扱います．
falseにするとfree領域として扱います．

広域的プランナはunknown領域を通るパスを生成しないので，unkown領域を通るパスを生成したい場合はこのパラメータをfalseに設定します．

**static_layer/use_maximum**  
static_layerが最下層でない場合にのみこのパラメータが取り扱われます．
このパラメータがtrueのとき，最大値のみがマスターコストマップに書き込まれるようになります．

**static_layer/trinary_costmap**  
このパラメータがtrueのとき，すべての`map`メッセージの値を，`NO_INFORMATION`/`FREE_SPACE`/`LETHAL_OBSTACLE`の3つの値に変換します．
falseに設定したときは，中間値のフルスペクトルが可能になります．

**inflation_layer/inflation_radius**  
コストマップを膨張させる距離です．
この値を大きくすることで，ロボットが障害物に接触または近接する可能性を減らすことができますが，大きくしすぎるとロボットが通れる道が塞がり，適切なナビゲーションができなくなる場合があります．

**inflation_layer/cost_scaling_factor**  
コストマップを膨張させる際の計算に使用されるスケーリング係数です．
このパラメータを大きくすると，コストの膨張の減衰カーブが急になります．

## 局所的コストマップ(`local_costmap`)の設定

この節では`local_costmap`の設定について解説します．

`local_costmap`はロボット周辺の障害物の情報を記録するコストマップで，既存の地図に無い障害物(例えば人など)を距離センサなどで検知した際に，その情報がここに記録されます．

`local_costmap`では以下の2つのレイヤーを使用します．

- `obstacle_layer`
- `inflation_layer`

ロボットが超音波センサなどを搭載している場合には，`range_sensor_layer`を使用することもあります．

### 設定ファイル(YAML)の例

設定ファイルの例を以下に示します．

```yaml
local_costmap:
  # Plugins
  plugins:
    - {name: obstacle_layer, type: "costmap_2d::ObstacleLayer"}
    - {name: inflation_layer, type: "costmap_2d::InflationLayer"}

  # Coordinate frame and tf parameters
  global_frame: odom
  robot_base_frame: base_footprint
  transform_tolerance: 0.2
  footprint: [[0.225, 0.3], [0.225, -0.3], [-0.225, -0.3], [-0.225, 0.3]]

  #  Rate parameters
  update_frequency: 10.0
  publish_frequency: 10.0

  # Map management parameters
  rolling_window: true
  always_send_full_costmap: false
  width: 3.5
  height: 3.5
  resolution: 0.05

  # parameters of each plugins
  obstacle_layer:
    observation_sources: laser_scan
    laser_scan:
      topic: /scan
      sensor_frame: lidar_link
      observation_persistence: 0.0  # default: 0.0
      expected_update_rate: 0.0     # default: 0.0
      data_type: LaserScan
      clearing: true        # default: false
      marking: true         # default: true
      obstacle_range: 2.5   # default: 2.5
      raytrace_range: 3.0   # default: 3.0
      inf_is_valid: false   # default: false

  inflation_layer:
    inflation_radius: 0.5     # default: 0.55
    cost_scaling_factor: 10.0 # default: 10.0
```

### 各項目についての解説

いくつかのパラメータは`global_costmap`と同じですので，それについての説明は割愛します．

**global_frame**  
`local_costmap`ではオドメトリのtfフレームを指定します．

**rolling_window**  
`local_costmap`ではこのパラメータをtrueに設定します．

**width**, **height**, **resolution**  
これらのパラメータは，**rolling_window**で使用するウィンドウの幅，高さ，解像度を指定します．
使用するセンサの仕様に合わせて設定してください．

**obstacle_layer/observation_sources**  
obstacle_layerでは，LaserScan，PointCloud，PointCloud2の3つの型のデータを受け取ることができます．
このパラメータでは，受けるデータの名前を空白区切りのリストで書き込みます．
データには名前を付けることができ，名前毎にデータの仕様等を設定することができます．
上の例では，ロボットに搭載した1つのLiDARからのデータを使用する設定を行っています．データには`laser_scan`という名前を付けています．

**obstacle_layer/\*/topic**  
受け取るセンサデータのトピック名を指定します．
アスタリスクには，observation_sourcesで付けた名前が入ります．

**obstacle_layer/\*/sensor_frame**  
受け取るセンサデータのリンク名を指定します．

**obstacle_layer/\*/observation_persistence**  
受け取ったセンサデータの値を秒単位で保持する時間を指定します．
0.0を設定すると，最新の読み取り値のみを保持します．

**obstacle_layer/\*/expected_update_rate**  
センサからの読み取り値を秒単位で期待する頻度を指定します．
0.0を設定すると，データを読み取る間隔は無限になります．

このパラメータは，センサが故障した等でデータが正常な周期で送られてこなくなった際に，Navigation Stackがロボットに指定を出さないようにするためのフェイルセーフとして使用されます．
この値は，センサが実際にデータを配信するレートよりも寛容な値に設定する必要があります．
例えば，0.05秒おきにデータを配信するセンサがあった際は，このパラメータの値を0.1秒に設定することで，バッファを十分に確保し，システムのレイテンシをある程度考慮することができます．

**obstacle_layer/\*/data_type**  
受け取るセンサデータの型を指定します．LaserScan，PointCloud，PointCloud2の3種類を指定することができます．

**obstacle_layer/\*/clearing**  
センサデータを地図のクリアに使用するか否かを指定します．
trueにすると，センサデータをもとに地図のfree領域を更新するようになります．

**obstacle_layer/\*/marking**  
センサデータを地図のマーキングに使用するか否かを指定します．
trueにすると，センサデータをもとに地図の障害物領域を更新するようになります．

**obstacle_layer/\*/obstacle_range**  
センサデータを使用して，コストマップに障害物を挿入する最大範囲をメートル単位で指定します．

**obstacle_layer/\*/raytrace_range**  
センサデータを使用して，地図から障害物をレイトレーシングする最大範囲をメートル単位で指定します．

**obstacle_layer/\*/inf_is_valid**  
LaserScan型メッセージにinf値を設定できるように許可します．
inf値はレーザーの最大範囲に変換されます．

**inflation_layer/inflation_radius**  
**inflation_layer/cost_scaling_factor**  
local_costmapでの膨張範囲は，global_costmapでのそれよりも**小さく**する必要があります．

local_costmapでの膨張範囲の方が大きいと，グローバルパスで走行した際にロボットが障害物にぶつかる判定になってしまいます．

## パラメータのチューニング

実機のロボットを上手くナビゲーションするには，パラメータを適切にチューニングする必要があります．

Navigation Stack全体のパラメータのチューニング方法は，[ROS Navigation Tuning Guide](http://kaiyuzheng.me/documents/navguide.pdf)で説明されています．
