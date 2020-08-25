<!-- omit in toc -->
# base_local_plannerのパラメータ解説

move_baseから利用できるROSのローカルプランナの1つであるbase_local_plannerのパラメータを解説する記事です．

<!-- omit in toc -->
## 目次

- [使用できるローカルプランナ](#使用できるローカルプランナ)
- [各種パラメータの解説](#各種パラメータの解説)
  - [ロボット本体に関するパラメータ](#ロボット本体に関するパラメータ)
  - [ゴールとの許容値のパラメータ](#ゴールとの許容値のパラメータ)
  - [パスシミュレーションのパラメータ](#パスシミュレーションのパラメータ)
  - [軌道スコアに関するパラメータ](#軌道スコアに関するパラメータ)
  - [振動抑制に関するパラメータ](#振動抑制に関するパラメータ)
  - [退避行動に関するパラメータ](#退避行動に関するパラメータ)
  - [広域計画に関するパラメータ](#広域計画に関するパラメータ)
- [参考サイト](#参考サイト)

## 使用できるローカルプランナ

move_baseから使用できる主要なローカルプランナは以下があります．

- [base_local_planner/TrajectoryPlannerROS](http://wiki.ros.org/base_local_planner?distro=melodic)
- [dwa_local_planner/DWAPlannerROS](http://wiki.ros.org/dwa_local_planner?distro=melodic)
- [eband_local_planner/EBandPlannerROS](http://wiki.ros.org/eband_local_planner)
- [teb_local_planner/TebLocalPlannerROS](http://wiki.ros.org/teb_local_planner)

これらのプランナはpluginlibの機能を使って実装されており，move_baseの`base_local_planner`パラメータの設定によって動的に変更することができます．

これらのプランナは，nav_coreパッケージに実装されている`BaseLocalPlanner`クラスインターフェースに沿って実装されています．
ローカルプランナのパラメータは，使用するプランナ毎に設定する必要があります．

ここでは，デフォルトのローカルプランナであるbase_local_planner/TrajectoryPlannerROSで使われるパラメータについて解説します．

## 各種パラメータの解説

全てのパラメータは名前空間`TrajectoryPlannerROS`の下に置かれる必要があります．

パラメータの説明は[ROS Wiki](http://wiki.ros.org/base_local_planner?distro=melodic#Parameters)および[ソースコード中](https://github.com/ros-planning/navigation/blob/melodic-devel/base_local_planner/include/base_local_planner/trajectory_planner.h#L70)に書かれています．ROS Wikiの情報は一部古いものや欠けているものがあるようです．

### ロボット本体に関するパラメータ

**acc_lim_x [double:2.5]**  
X軸方向の加速度の最大値を指定します．

**acc_lim_y [double:2.5]**  
Y軸方向の加速度の最大値を指定します．

**acc_lim_theta [double:3.2]**  
角加速度の最大値を指定します．

**max_vel_x [double:0.5]**  
ロボットの前進速度の最大値を指定します．

**min_vel_x [double:0.1]**  
ロボットの前進速度の最小値を指定します．
このパラメータは，ロボットに搭載しているモータが摩擦力に打ち勝って前進することのできる最小の速度を設定するのに使います．

~~max_vel_theta [double:1.0]~~  
~~ロボットが反時計回りに旋回するときの旋回速度の最大値を指定します．~~

~~min_vel_theta [double:-1.0]~~  
~~ロボットが時計回りに旋回するときの旋回速度の最大値を指定します．~~

**max_rotational_vel [double: 1.0]**  
ロボットが旋回するときの最大角速度の絶対値を指定します．

絶対値としてパラメータを受け取り，この値をもとに[ソースコード中](https://github.com/ros-planning/navigation/blob/b496f6891bfa8c6f471773bacb9b327e41bd36bb/base_local_planner/src/trajectory_planner_ros.cpp#L215)で`max_vel_th_`と`min_vel_th_`を初期化しています．

**min_in_place_vel_theta [double:0.4]**  
ロボットが超信地旋回をするときの旋回速度の最小値を絶対値で指定します．

**escape_vel [double:-0.1]**  
ロボットが後退するときの移動速度を指定します．
このパラメータは必ず負の値に設定する必要があります．
正の値を設定すると，ロボットが後退しようとしても前進してしまうことになります．

**holonomic_robot [bool:true]**  
ロボットがホロノミック系か否かを指定します．

**y_vels [list:[-0.3, -0.1, 0.1, 0.3]]**  
このパラメータは`holonomic_robot`パラメータがtrueの時のみ使用されます．
ロボットに与えるY軸方向の速度指令の値を指定します．パラメータはリストとして与えられ，恐らく最大値と最小値の組だと思われます．

### ゴールとの許容値のパラメータ

**yaw_goal_tolerance [double:0.05]**  
ゴールに到達したときのヨー方向の許容誤差です．この値を小さくしすぎるとゴールに到達することができなくなることがあります．

**xy_goal_tolerance [double:0.10]**  
ゴールに到達したときのX軸方向及びY軸方向の許容誤差です．この値を小さくしすぎるとゴールに到達することができなくなることがあります．

**latch_xy_goal_tolerance [bool:false]**  
このパラメータがtrueに設定されていると，ロボットがゴールのxy位置に到達してヨー方向を合わせようとするとき，回転によってxy位置がゴール許容範囲外になったとしても，ロボットは単純に回転するようになります．

### パスシミュレーションのパラメータ

**sim_time [double:1.0]**  
サンプリングした速度の組(v, ω)を使って軌跡を予測する際に，どれくらいの長さの軌跡を予測するかを指定します．単位は秒です．
この時間が短すぎるとシミュレーションが上手くいかない可能性が高まりますが，長くした分だけ計算量が増加します．

**sim_granularity [double:0.025]**  
シミュレートした軌跡上に置く点の間隔を指定します．
この点はシミュレートした軌跡が障害物にぶつかるかどうかの判定に使われます．
このパラメータを小さく設定すると点の数が増えるので，計算量は増加します．

デフォルト値である0.025は，Turtlebotサイズのロボットに丁度いい値であるとされます．

**angular_sim_granularity [double:0.025]**  
シミュレートした軌跡上に置く点の間隔をラジアンで指定します．
デフォルトでは`sim_granularity`と同じ値が使われます．

この値が何に使われるのかは不明ですが，シミュレートされる軌跡が円弧であることが関係していると思われます．

**vx_samples [integer:3]**  
X軸方向の速度空間を探索する際に使われるサンプル数を指定します．
大きくすればシミュレートされる軌跡の数が増えます．

**vtheta_samples [integer:20]**  
ヨー方向の速度空間を探索する際に使われるサンプル数を指定します．
大きくすればシミュレートされる軌跡の数が増えます．

一般的に，`vtheta_samples`の値は`vx_samples`の値よりも大きくする必要があります．また，`vtheta_samples`の値を大きく取らないと経路探索が不十分になり，経路計画のパフォーマンスが下がる可能性があります．

**controller_frequency [double:20.0]**  
プランナの制御周期をHzで指定します．  
このパラメータがプランナの名前空間に設定されていない場合(`/move_base/TrajectoryPlannerROS/controller_frequency`が設定されていない場合)，親の名前空間からパラメータを読み込もうとします．move_baseと一緒に使用する場合は，`/move_base/controller_frequency`パラメータを読み込もうとします．
このとき，move_baseの`controller_frequency`パラメータのみを設定しておき，プランナの`controller_frequency`パラメータは設定しないままにしておくと安全です．

Navigation Stackを使うとき，ロボットへの速度指令(`cmd_vel`)はmove_baseが配信します．速度指令の配信周期は`/move_base/controller_frequency`で設定したものになります．  
特別な理由が無い場合は，move_base側で`controller_frequency`を設定しておき，プランナ側ではパラメータを設定しないままにしておくのが分かりやすいと思います．

### 軌道スコアに関するパラメータ

**meter_scoring [bool:false]**  
`gdist_scale`パラメータと`pdist_scale`パラメータが，ゴール距離と軌道距離をメートルで表現するか又はセルで表現するかを指定します．
デフォルトではfalseに設定されており，この場合セルの個数で距離を表現します．
falseに設定していると，コストマップのセルの分解能が変化したときにロバスト性を失うことになります．

このパラメータをtrueに設定すると，[プログラムの中では](https://github.com/ros-planning/navigation/blob/b496f6891bfa8c6f471773bacb9b327e41bd36bb/base_local_planner/src/trajectory_planner_ros.cpp#L196)後述する`path_distance_bias`と`goal_distance_bias`に地図の分解能(＝セル1個当たりの長さ)を乗算します．つまり，`meter_scoring`のパラメータの真偽を変更しても，この2つの係数を調整しなおす必要は無いということです．

~~pdist_scale [double:0.6]~~  
**path_distance_bias [double:0.6]**  
プランナが，与えられた軌道にどれだけ近づけるかの重みづけ係数です．
ROS Wikiには`pdist_scale`という名前で書かれていますが，ソースコード中では`path_distance_bias`という名前で使われています．

~~gdist_scale [double:0.8]~~  
**goal_distance_bias [double:0.8]**  
プランナがローカルゴールにどれだけ到達しようとするかの重みづけ係数です．速度制御にも影響します．
ROS Wikiには`gdist_scale`という名前で書かれていますが，ソースコード中では`goal_distance_bias`という名前で使われています．

**occdist_scale [double:0.01]**  
プランナがどれだけ障害物を回避しようとするかの重みづけ係数です．

**heading_lookahead [double:0.325]**  
その場回転を行ういくつかの異なる軌跡を評価するときに，何メートル先を見ているのかを指定します．

**heading_scoring [bool:false]**  
ロボットの軌道に対する向きや軌道との距離に基づいてスコアをつけるかどうかを指定します．

**heading_scoring_timestep [double:0.8]**  
ヘディングスコアリングを使用したとき，シミュレートされた軌道にそってどこまで先を見ることができるかを秒単位で指定します．

**dwa [bool:true]**  
DWA(Dynamic Window Approach)を使用するか否かを指定します．
falseの場合，代わりにTrajectory Rolloutが使用されます．

**publish_cost_grid_pc [bool:false]**  
プランニングに使用しているコストグリッドを配信するかどうかを指定します．
コストグリッドはsensor_msgs/PointCloud2型メッセージとして配信されます．

**global_frame_id [string:odom]**  
コストグリッドを配信するときの基準フレームを設定します．ローカルコストマップの基準フレームと同じである必要があります．

### 振動抑制に関するパラメータ

**oscillation_reset_dist [double:0.05]**  
発振フラグがリセットされるまでに，ロボットがどのくらいの距離を移動しなければならないのかをメートル単位で指定します．

ロボットが右旋回と左旋回を何回か繰り返したとき，ロボットは振動していると判断され，復帰動作に移行する場合があります．
このとき，このパラメータで指定した長さだけロボットが進むと，振動のカウントがリセットされ，不要な復帰動作を行わずに済むようになります．

### 退避行動に関するパラメータ

**escape_reset_dist [double: 0.1]**  
ロボットが退避モードを抜けるまでに移動しなければならない距離を指定します．

**escape_reset_theta [double: 1.57]**  
ロボットが退避モードを抜けるまでに回転しなければならない角度を指定します．

### 広域計画に関するパラメータ

**prune_plan [bool:true]**  
ロボットが軌道に沿って移動する際に，既に移動した軌道を切り取るかどうかを指定します．
trueに設定すると，ロボットの後方1メートルより後ろの軌道を消去します．

## 参考サイト

- [ROS Wiki/base_local_planner](http://wiki.ros.org/base_local_planner#Parameters)
- [ROS navigation memo](https://qiita.com/idev_jp/items/579933851d3cf1dfc404)
- [ROS Navigation Stack に関するもろもろ](https://qiita.com/ledmonster/items/8fbc9f7ea060a75e9018)
