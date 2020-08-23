<!-- omit in toc -->
# ROSのローカルプランナのパラメータ解説

move_baseから利用できるROSのローカルプランナのパラメータを解説する記事です．

<!-- omit in toc -->
## 目次

- [使用できるローカルプランナ](#使用できるローカルプランナ)
- [各種パラメータの解説](#各種パラメータの解説)
  - [base_local_planner/TrajectoryPlannerROS](#base_local_plannertrajectoryplannerros)
    - [ロボット本体に関するパラメータ](#ロボット本体に関するパラメータ)
    - [ゴールとの許容値のパラメータ](#ゴールとの許容値のパラメータ)
    - [パスシミュレーションのパラメータ](#パスシミュレーションのパラメータ)
    - [軌道スコアに関するパラメータ](#軌道スコアに関するパラメータ)
    - [振動抑制に関するパラメータ](#振動抑制に関するパラメータ)
    - [退避行動に関するパラメータ](#退避行動に関するパラメータ)
    - [広域計画に関するパラメータ](#広域計画に関するパラメータ)
  - [dwa_local_planner/DWAPlannerROS](#dwa_local_plannerdwaplannerros)
    - [ロボット速度系のパラメータ](#ロボット速度系のパラメータ)
    - [ゴール到達に関するパラメータ](#ゴール到達に関するパラメータ)
    - [ロボットの移動シミュレーションのパラメータ](#ロボットの移動シミュレーションのパラメータ)
    - [経路生成のコストパラメータ](#経路生成のコストパラメータ)
    - [振動抑制に関するパラメータ](#振動抑制に関するパラメータ-1)
    - [広域計画に関するパラメータ](#広域計画に関するパラメータ-1)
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

## 各種パラメータの解説

### base_local_planner/TrajectoryPlannerROS

全てのパラメータは名前空間`TrajectoryPlannerROS`の下に置かれる必要があります．

パラメータの説明は[ROS Wiki](http://wiki.ros.org/base_local_planner?distro=melodic#Parameters)および[ソースコード中](https://github.com/ros-planning/navigation/blob/melodic-devel/base_local_planner/include/base_local_planner/trajectory_planner.h#L70)に書かれています．ROS Wikiの情報は一部古いものや欠けているものがあるようです．

#### ロボット本体に関するパラメータ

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

**max_vel_theta [double:1.0]**  
ロボットが反時計回りに旋回するときの旋回速度の最大値を指定します．

**min_vel_theta [double:-1.0]**  
ロボットが時計回りに旋回するときの旋回速度の最大値を指定します．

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

#### ゴールとの許容値のパラメータ

**yaw_goal_tolerance [double:0.05]**  
ゴールに到達したときのヨー方向の許容誤差です．この値を小さくしすぎるとゴールに到達することができなくなることがあります．

**xy_goal_tolerance [double:0.10]**  
ゴールに到達したときのX軸方向及びY軸方向の許容誤差です．この値を小さくしすぎるとゴールに到達することができなくなることがあります．

**latch_xy_goal_tolerance [bool:false]**  
このパラメータがtrueに設定されていると，ロボットがゴールのxy位置に到達してヨー方向を合わせようとするとき，回転によってxy位置がゴール許容範囲外になったとしても，ロボットは単純に回転するようになります．

#### パスシミュレーションのパラメータ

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
このコントローラ(プランナ)が呼び出される周期をHzで指定します．
このパラメータがプランナの名前空間に設定されていない場合，親の名前空間からパラメータを読み込もうとします．move_baseと一緒に使用する場合は，move_baseの`controller_frequency`パラメータを読み込もうとします．
このとき，move_baseの`controller_frequency`パラメータのみを設定しておき，プランナの`controller_frequency`パラメータは設定しないままにしておくと安全です．

**simple_attractor [bool:false]**  
このパラメータをtrueに設定すると，目的地に向かって真っ直ぐ進む単純な経路が生成されるようになります．基本的に使用しません．

#### 軌道スコアに関するパラメータ

**meter_scoring [bool:false]**  
`gdist_scale`パラメータと`pdist_scale`パラメータが，ゴール距離と軌道距離をメートルで表現するか又はセルで表現するかを指定します．
デフォルトではfalseに設定されており，この場合セル単位で長さを表現します．
falseに設定していると，コストマップのセルの分解能が変化したときにロバスト性を失うことになります．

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

#### 振動抑制に関するパラメータ

**oscillation_reset_dist [double:0.05]**  
発振フラグがリセットされるまでに，ロボットがどのくらいの距離を移動しなければならないのかをメートル単位で指定します．

ロボットが右旋回と左旋回を何回か繰り返したとき，ロボットは振動していると判断され，復帰動作に移行する場合があります．
このとき，このパラメータで指定した長さだけロボットが進むと，振動のカウントがリセットされ，不要な復帰動作を行わずに済むようになります．

#### 退避行動に関するパラメータ

**escape_reset_dist [double: 0.1]**  
ロボットが退避モードを抜けるまでに移動しなければならない距離を指定します．

**escape_reset_theta [double: 1.57]**  
ロボットが退避モードを抜けるまでに回転しなければならない角度を指定します．

#### 広域計画に関するパラメータ

**prune_plan [bool:true]**  
ロボットが軌道に沿って移動する際に，既に移動した軌道を切り取るかどうかを指定します．
trueに設定すると，ロボットの後方1メートルより後ろの軌道を消去します．

### dwa_local_planner/DWAPlannerROS

全てのパラメータは名前空間`DWAPlannerROS`の下に置かれる必要があります．

#### ロボット速度系のパラメータ

**acc_lim_x [double:2.5]**  
X軸方向の加速度の最大値を指定します．

**acc_lim_y [double:2.5]**  
Y軸方向の加速度の最大値を指定します．

**acc_lim_th [double:3.2]**  
角加速度の最大値を指定します．

**max_vel_trans [double:0.55]**  
ロボットの最大並進速度の絶対値を指定します．

**min_vel_trans [double:0.1]**  
ロボットの最小並進速度の絶対値を指定します．

**max_vel_x [double:0.55]**  
ロボットのX軸方向の速度の最大値を指定します．

**min_vel_x [double:0.0]**  
ロボットのX軸方向の最小値を指定します．このパラメータは負の値である必要があり，後退動作に使用されます．

**max_vel_y [double:0.1]**  
ロボットのY軸方向の速度の最大値を指定します．ホロノミック系のロボットでのみ使われます．

**min_vel_y [double:-0.1]**  
ロボットのY軸方向の速度の最小値を指定します．ホロノミック系のロボットでのみ使われます．

**max_rot_vel [double:1.0]**  
ロボットが旋回動作を行うときの角速度の最大値を絶対値で指定します．
時計回り・反時計回りの両方で使われます．

**min_rot_vel [double:0.4]**  
ロボットが旋回動作を行うときの角速度の最小値を絶対値で指定します．
時計回り・反時計回りの両方で使われます．

#### ゴール到達に関するパラメータ

**yaw_goal_tolerance [double:0.05]**  
目標角度と現在角度の差が`yaw_goal_tolerance`以下になった時，目標地点に到達したと判定します．

**xy_goal_tolerance [double:0.1]**  
目標地点と現在地点との距離がxy_goal_tolerance以下となった時，目標地点に到達したと判定します．

**latch_xy_goal_tolerance [bool:false]**  
このパラメータがtrueに設定されていると，ロボットがゴールのxy位置に到達してヨー方向を合わせようとするとき，回転によってxy位置がゴール許容範囲外になったとしても，ロボットは単純に回転するようになります．

#### ロボットの移動シミュレーションのパラメータ

**sim_time [double:1.7]**  
サンプリングした速度の組(v, ω)を使って軌跡を予測する際に，どれくらいの長さの軌跡を予測するかを指定します．単位は秒です．
この時間が短すぎるとシミュレーションが上手くいかない可能性が高まりますが，長くした分だけ計算量が増加します．．

**sim_granularity [double:0.025]**  
シミュレートした軌跡上に置く点の間隔を指定します．
この点はシミュレートした軌跡が障害物にぶつかるかどうかの判定に使われます．
このパラメータを小さく設定すると点の数が増えるので，計算量は増加します．

**vx_samples [integer:3]**  
シミュレートする軌道(X軸方向)のサンプル数を指定します．

**vy_samples [integer:10]**  
シミュレートする軌道(Y軸方向)のサンプル数を指定します．

**vth_samples [integer:20]**  
シミュレートする軌道(ヨー方向)のサンプル数を指定します．

**controller_frequency [double:20.0]**  
このコントローラ(プランナ)が呼び出される周期をHzで指定します．
このパラメータがプランナの名前空間に設定されていない場合，親の名前空間からパラメータを読み込もうとします．move_baseと一緒に使用する場合は，move_baseの`controller_frequency`パラメータを読み込もうとします．
このとき，move_baseの`controller_frequency`パラメータのみを設定しておき，プランナの`controller_frequency`パラメータは設定しないままにしておくと安全です．

#### 経路生成のコストパラメータ

**path_distance_bias [double:32.0]**  
プランナが，与えられた軌道にどれだけ近づけるかの重みづけ係数です．DWAPlannerROSでは，メートル単位での計算が行われています．

**goal_distance_bias [double:24.0]**  
プランナがローカルゴールにどれだけ到達しようとするかの重みづけ係数です．速度制御にも影響します．

**occdist_scale [double:0.01]**  
プランナがどれだけ障害物を回避しようとするかの重みづけ係数です．

**forward_point_distance [double:0.325]**  
その場回転を行ういくつかの異なる起動を評価するときに，何メートル先を見ているのかを指定します．

**stop_time_buffer [double:0.2]**  
ロボットが障害物に衝突する前に停止しなければならない時間を秒単位で指定します．計画した軌道が有効であると見なすために使用されます．

**scaling_speed [double:0.25]**  
このパラメータで指定した値を超えた速度で移動しているとき，ロボットのフットプリントを拡大して，障害物と接触する確率を下げます．

**max_scaling_factor [double:0.2]**  
ロボットのフットプリントを拡大する際の，拡大係数の最大値です．

**publish_cost_grid [bool:false]**  
プランニングに使用しているコストグリッドを配信するかどうかを指定します．
コストグリッドはsensor_msgs/PointCloud2型メッセージとして配信されます．

#### 振動抑制に関するパラメータ

**oscillation_reset_dist [double:0.05]**  
発振フラグがリセットされるまでに，ロボットがどのくらいの距離を移動しなければならないのかをメートル単位で指定します．

ロボットが右旋回と左旋回を何回か繰り返したとき，ロボットは振動していると判断され，復帰動作に移行する場合があります．
このとき，このパラメータで指定した長さだけロボットが進むと，振動のカウントがリセットされ，不要な復帰動作を行わずに済むようになります．

#### 広域計画に関するパラメータ

**prune_plan [bool:true]**  
ロボットが軌道に沿って移動する際に，既に移動した軌道を切り取るかどうかを指定します．
trueに設定すると，ロボットの後方1メートルより後ろの軌道を消去します．

## 参考サイト

- [ROS Wiki/base_local_planner](http://wiki.ros.org/base_local_planner#Parameters)
- [ROS Wiki/dwa_local_planner](http://wiki.ros.org/dwa_local_planner?distro=melodic#Parameters)
- [ROS navigation memo](https://qiita.com/idev_jp/items/579933851d3cf1dfc404)
- [ROS Navigation Stack に関するもろもろ](https://qiita.com/ledmonster/items/8fbc9f7ea060a75e9018)
- [ROS move baseでdwa local plannerを使ってみる](https://sy-base.com/myrobotics/ros/ros-dwa-local-planner/)
