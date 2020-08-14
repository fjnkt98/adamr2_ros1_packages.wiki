# gmappingのパラメータ解説

ROSの代表的なSLAMパッケージである`slam_gmapping`の`gmapping`パッケージのパラメータについて解説する記事です．

## `gmapping`パッケージの概要について

`gmapping`は，ROSに標準で実装されているSLAMのパッケージの1つで，非常に代表的なアルゴリズムによって実装されています．
このパッケージは[OpenSLAM](https://openslam-org.github.io/gmapping.html)プロジェクトのGMappingをROSで利用するためのラッパーであり，アルゴリズム自体はOpenSLAMプロジェクトによって開発されたものです．
このパッケージで使われているアルゴリズムの元になった論文は，以下の2つです．

1. Giorgio Grisetti, Cyrill Stachniss, and Wolfram Burgard: Improved Techniques for Grid Mapping with Rao-Blackwellized Particle Filters, IEEE Transactions on Robotics, 2006
1. Giorgio Grisetti, Cyrill Stachniss, and Wolfram Burgard: Improving Grid-based SLAM with Rao-Blackwellized Particle Filters by Adaptive Proposals and Selective Resampling, In Proc. of the IEEE International Conference on Robotics and Automation (ICRA), 2005

GMappingはパーティクルフィルタのフレームワークを用いた占有格子地図ベースのSLAMアルゴリズムで，FastSLAM2.0の考え方が使われています．
運動モデルに従って遷移させたパーティクルの分布を，スキャンマッチングによって補正をかけることによってより確からしい分布にすることで，少ないパーティクルで良い結果を得ることができます(FastSLAM2.0の考え方)．

GMappingではスキャンマッチングのアルゴリズムにICP(Iterative Closest Point)ではなく，CARMENのVascoフレームワークを利用しているようです．

## パラメータについての説明

### パラメータ一覧

`gmapping`で使われているパラメータの一覧を示します．
記載の順番は[ROS wiki](http://wiki.ros.org/gmapping)で書かれている順番通りです．

- inverted_laser
- throttle_scans
- base_frame
- map_frame
- odom_frame
- map_update_interval
- maxUrange
- sigma
- kernelSize
- lstep
- astep
- iterations
- lsigma
- ogain
- lskip
- minimumScore
- srr
- srt
- str
- stt
- linearUpdate
- angularUpdate
- temporalUpdate
- resampleThreshold
- particles
- xmin
- ymin
- xmax
- ymax
- delta
- llsamplerange
- lasamplerange
- lasamplestep
- transform_publish_period
- occ_thresh
- maxRange

### 各パラメータの解説

各パラメータは使用目的によっていくつかのグループに分類されます．

#### 基本的なGMappingのパラメータ

- throttle_scans  
int型，デフォルト値: 1  
n回毎のスキャンを処理するようにする，という設定です．
例えば5に設定したときは，5回のうち4回のスキャンがスキップされ，5回目のスキャンのみが処理されます．デフォルト値は1なので，スキャンは毎回処理されます．

- base_frame  
string型，デフォルト値: base_link  
ロボットのベースとなるリンクの名前を指定します．デフォルトでは`base_link`が指定されています．
ADAMR2ではベースのリンクは`base_footprint`にしているので，それを設定します．

- map_frame  
string型，デフォルト値: map  
地図のフレーム名を指定します．地図の名前を変えていない限りはデフォルト値で構わないと思います．

- odom_frame  
string型，デフォルト値: odom  
オドメトリのフレーム名を指定します．
ADAMR2では`diff_drive_controller`で提供されるオドメトリを使用しており，これは`odom`という名前なので，デフォルト値のままで構いません．

- map_update_interval  
double型，デフォルト値: 5.0  
地図のアップデートを行う時間間隔を秒で設定します．
デフォルト値では5.0が設定されているので，5秒毎に地図が更新されます．
時間を短くするとその分地図の更新レートが早くなりますが，処理も重くなります．

- transform_publish_period  
double型，デフォルト値: 0.05  
`gmapping`パッケージがTFを発行する間隔を秒で指定します．

#### レーザースキャンに関するパラメータ

- maxRange  
double型，デフォルト値: なし  
ロボットが使用するレーザースキャンの最大測定距離を指定します．
この範囲を超えたレーザーは完全に廃棄されます．
`maxUrange`パラメータと合わせて，地図作成で使われるレーザースキャンの距離の設定を行います．

- maxUrange  
double型，デフォルト値: 80.0  
地図作成のために使われるレーザースキャンの最大距離を指定します．
レーザースキャンの範囲内において，障害物のない領域が地図上で自由空間として表示されるようにするには，`maxUrange` \< センサの最大測定範囲 \<= `maxRange`と設定します．

- sigma  
double型，デフォルト値: 0.05  
スキャンマッチング処理で使われる標準偏差の値です．
Greedy Endpoint Matchingというアルゴリズム内で使われる数値のようです．

- kernelSize  
double型，デフォルト値: 1.0  
スキャンマッチング処理で使われる，探索範囲を指定します．

- lstep  
double型，デフォルト値: 0.05  
スキャンマッチングにおける初期探索ステップです．ロボットの移動のうち，並進運動に関係します．

- astep  
double型，デフォルト値: 0.05  
スキャンマッチングにおける初期探索ステップです．ロボットの移動のうち，回転運動に関係します．

- iterations  
double型，デフォルト値: 5  
スキャンマッチング処理の繰り返し回数を指定します．

- lsigma  
double型，デフォルト値: 0.075  
スキャンマッチングにおいて，尤度計算に使用される標準偏差です．

- ogain  
double型，デフォルト値: 3.0  
リサンプリングによる影響を平滑化するために尤度を評価する際に使われるゲインです．

- lskip  
double型，デフォルト値: 0  
各スキャンにおいてスキップするレーザーの数です．
デフォルト値は0なので，すべてのレーザービームが計算に使用されます．

- minimumScore  
double型，デフォルト値 0.0  
スキャンマッチングの結果を良好に考慮するための最低スコアです．
これを設定することで，射程距離が限られたセンサを使用している際，広い空間におけるジャンプ推定の問題を回避できることがあります．

#### 状態遷移モデルで使われるパラメータ

- srr  
double型，デフォルト値: 0.1  
ロボットの直進によって生じる直進方向の誤差のばらつきの標準偏差です．

- srt  
double型，デフォルト値: 0.2  
ロボットの回転によって生じる直進方向の誤差のばらつきの標準偏差です．

- str  
double型，デフォルト値: 0.1  
ロボットの直進によって生じる回転方向の誤差のばらつきの標準偏差です．

- stt  
double型，デフォルト値: 0.2  
ロボットの回転によって生じる回転方向の誤差のばらつきの標準偏差です．

#### パーティクルフィルタに関わるパラメータ

- linearUpdate  
double型，デフォルト値: 1.0  
ロボットが次の測定値の処理を行うために必要なロボットの直線移動距離です．ロボットは，少なくともこれだけの距離を移動した場合にのみ，新しい測定値を処理します．デフォルト値は1.0\[m\]です．

- angularUpdate  
double型，デフォルト値: 0.5  
ロボットが次の測定値の処理を行うために必要なロボットの回転移動距離です．ロボットは，少なくともこれだけの距離を移動した場合にのみ，新しい測定値を処理します．デフォルト値は0.5\[rad\]です．

- temporalUpdate  
double型，デフォルト値: -1.0  
観測の時間の間隔です．
上2つのパラメータで指定した距離だけロボットが移動していなくても，このパラメータで指定した時間が経過したとき観測処理を行います．
マイナスの値がセットされた場合，時間基準での観測は行われません．

- resampleThreshold  
double型，デフォルト値: 0.5  
パーティクフルフィルタの処理の中で，リサンプリングを行うか否かを判断するための閾値です．
パーティクルフィルタでは，Neffという値が定義されています．
Neffは各パーティクルの重みの二乗和の逆数です．
各パーティクルの重みが全て同じ値のときのNeffの値を初期値Nとします．
パーティクルの重みに差がついていくと，Neffの値は減少していき，最終的に1に近づきます．
Neffと初期値Nの比がこのパラメータで示す閾値を下回ったときに，リサンプリングが実行されます．

- particles  
int型，デフォルト値: 30  
パーティクルフィルタで使用するパーティクルの数を指定します．
GMappingアルゴリズムではパーティクルの数は固定です．
パーティクル数を増やすことで正確な自己位置推定ができますが，処理は重くなります．

#### 尤度サンプリングに関するパラメータ

- llsamplerange  
double型，デフォルト値: 0.01  
尤度計算のための，並進方向サンプリング範囲です．

- llsamplestep  
double型，デフォルト値: 0.01  
尤度計算のための，並進方向サンプリングステップです．

- lasamplerange  
double型，デフォルト値: 0.005  
尤度計算のための，回転方向サンプリング範囲です．

- lasamplestep  
double型，デフォルト値: 0.005  
尤度計算のための，回転方向サンプリングステップです．

#### 地図に関するパラメータ

- xmin  
double型，デフォルト値: -100  
地図のX方向の最小値です．

- ymin  
double型，デフォルト値: -100  
地図のY方向の最小値です．

- xmax  
double型，デフォルト値: 100  
地図のX方向の最大値です．

- ymax  
double型，デフォルト値: 100  
地図のY方向の最小値です．

- delta  
double型，デフォルト値: 0.05  
地図の分解能です．占有格子地図のグリッド1つあたりの実長さを指定します．
デフォルト値は0.05なので，1ピクセルあたり0.05\[m\]となります．

- occ_thresh  
double型，デフォルト値: 0.25  
占有格子地図において，この値以上のセルを障害物とみなします．

## 参考文献

- [http://wiki.ros.org/gmapping](http://wiki.ros.org/gmapping)
- [https://openslam-org.github.io/gmapping.html](https://openslam-org.github.io/gmapping.html)
- [https://sy-base.com/myrobotics/ros/gmapping/](https://sy-base.com/myrobotics/ros/gmapping/)
- [https://w.atwiki.jp/amslracing/pages/43.html](https://w.atwiki.jp/amslracing/pages/43.html)
