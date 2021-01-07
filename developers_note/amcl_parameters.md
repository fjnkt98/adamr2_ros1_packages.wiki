# ACMLのパラメータ解説

ROS Navigation Stackのパッケージの1つである`amcl`のパラメータについて解説する記事です．

## amclパッケージの概要

[ROS Wikiのamclの記事](http://wiki.ros.org/amcl)に書かれているように，amclはパーティクルフィルタを用いて自己位置推定を行うパッケージです．

地図の情報，レーザースキャン，オドメトリの3つの情報から，ロボットの現在位置を確率的に推定します．

amclはパーティクルフィルタを用いており，リサンプリングにはKLDサンプリングアルゴリズムを使用しています．
また，レーザースキャンのモデルとしてビームモデルと尤度場モデルを選択できるようになっています．

amclは[Probabilistic Robotics](https://docs.ufpr.br/~danielsantos/ProbabilisticRobotics.pdf)に書かれたAdaptive Monte Carlo Localizationアルゴリズムを実装したROSパッケージです．
各パラメータの意味を理解したり，チューニングを行ったりするためには，アルゴリズムを理解している必要があります．

デフォルト設定でも割と自己位置推定してくれますが，本格的にパラメータチューニングをする際は書籍を一読することをお勧めします．

## パラメータについて

### パラメータ一覧

- フィルタ全般に関するパラメータ
  - min_particles
  - max_particles
  - kld_err
  - kld_z
  - update_min_d
  - update_min_a
  - resample_interval
  - transform_tolerance
  - recovery_alpha_slow
  - recovery_alpha_fast
  - initial_pose_x
  - initial_pose_y
  - initial_pose_a
  - initial_cov_xx
  - initial_cov_yy
  - initial_cov_aa
  - gui_publish_rate
  - save_pose_rate
  - use_map_topic
  - first_map_only
- レーザーモデルに関するパラメータ
  - laser_min_ragne
  - laer_max_range
  - laser_max_beams
  - laser_z_hit
  - laer_z_shot
  - laser_z_max
  - laser_z_rand
  - laser_sigma_hit
  - laser_lambda_short
  - laer_likelihood_max_dist
  - laser_model_type
- オドメトリモデルに関するパラメータ
  - odom_model_type
  - odom_alpha1
  - odom_alpha2
  - odom_alpha3
  - odom_alpha4
  - odom_alpha5
  - odom_frame_id
  - base_frame_id
  - global_frame_id
  - tf_broadcast

### 各パラメータの詳細解説

パラメータ名 [パラメータの型：デフォルト値]

#### フィルタ全般に関するパラメータ

**min_particles [int:100]**  
パーティクルフィルタで使用するパーティクルの最低数です．

**max_particles [int:5000]**  
パーティクルフィルタで使用するパーティクルの最大数です．

**kld_err [double:0.01]**  
KLDサンプリングにおける，真の信念分布と推定信念分布との誤差の最大許容量です．このパラメータを小さくすると自己位置推定の精度は向上しますが，パーティクル数が増大して計算量が大きくなります．

**kld_z [double:0.99]**  
KLDサンプリングにおける，「信念分布の誤差が`kld_err`未満になる確率p」に対する確率1-pの標準正規分布の分位数です．このパラメータを大きく設定すると，誤差が許容量未満になる確率が大きくなるため，必要なパーティクル数が増大します．

**update_min_d [double:0.2]**  
パーティクルフィルタの更新を行うために必要な最小並進移動距離です．
この距離を移動しなければパーティクルフィルタは更新されません．

**update_min_a [double:π/6.0]**  
パーティクルフィルタの更新を行うために必要な最小回転移動距離です．
この距離を移動しなければパーティクルフィルタは更新されません．

**resample_interval [int:2]**  
パーティクルのリサンプリングを行うために必要なフィルタの更新回数です．
ここで指定した回数だけフィルタが更新されなければリサンプリングは実行されません．

**transform_tolerance [double:0.1]**  
(不明)ここで指定した時間だけ，配信されたtfのタイムスタンプを実際の時刻より遅らせます．そのtfが未来において有効であることを示します．

このパラメータを小さくすると，amclによるodom->mapのtfの更新時間が短くなります．

**recovery_alpha_slow [double:0.0(disable)]**  
**recovery_alpha_fast [double:0.0(disable)]**

Adaptive MCLにおける，周辺尤度αの平均重みフィルタの減衰率です．

Adaptive MCLでは，推定信念分布が信用できなくなったときにパーティクルをリセットして推定をやり直す「センサリセット」という考え方が使われています．
推定信念分布がどれほど疑わしいかを示す指標として周辺尤度αという変数が用いられます．
αの値が小さくなったとき信念分布が間違っている可能性が高くなります．
しかし，単に周辺尤度を計算するだけでは，ノイズの大きさによっては誤ったセンサリセットが発生する可能性があります．
そこで，二つのパラメータα_slowとα_fastを導入し，周辺尤度αが連続で小さくなったとき，α_slowとα_fastの値に従っていくつかのパーティクルをランダムでリセットします．

これらのパラメータはデフォルトで無効になっています．

**initial_pose_x [double:0.0]**  
初期姿勢のX座標の平均値です．正規分布とともにフィルタの初期化に使われます．

**initial_pose_y [double:0.0]**  
初期姿勢のY座標の平均値です．正規分布とともにフィルタの初期化に使われます．

**initial_pose_a [double:0.0]**  
初期姿勢の向きの平均値です．正規分布とともにフィルタの初期化に使われます．

**initial_cov_xx [double:0.5*0.5]**  
初期姿勢のX座標の共分散です．正規分布とともにフィルタの初期化に使われます．

**initial_cov_yy [double:0.5*0.5]**  
初期姿勢のY座標の共分散です．正規分布とともにフィルタの初期化に使われます．

**initial_cov_aa [double:(π/12)*(π/12)]**  
初期姿勢の向きの共分散です．正規分布とともにフィルタの初期化に使われます．

**gui_publish_rate [double:-1.0(disable)]**  
レーザースキャンと軌跡を可視化する際の最大配信周期です．デフォルトで無効化されています．

**save_pose_rate [double:0.5]**  
最後に推定された位置を`initial_pose_*`と`initial_cov_*`としてパラメータサーバに保存する頻度の最大値です．
保存された姿勢は，後にもう一度amclを実行する際にフィルタを初期化するために使われます．

**use_map_topic [bool:false]**  
このパラメータをtrueに設定すると，amclは地図を受信するためにサービスコールを行うのではなく，マップトピックを購読するようになります．

リアルタイムSLAM＆ナビゲーションをするときに使う？

**first_map_only [bool:false]**  
このパラメータをtrueに設定すると，amclは新しい地図を受信する度に地図を更新するのではなく，最初に購読した地図のみを使用するようになります．

#### レーザーモデルに関するパラメータ

amclでは2つのレーザーモデルをサポートしています．「beamモデル」と「likelihood_fieldモデル」です．

各モデルでは，レーザーの確率分布はいくつかの分布の重ね合わせで表現されます．各分布に重みを付け，混ぜ合わせることでレーザーの確率分布が表現されます．

beamモデルでは**z_hit**，**z_short**，**z_max**，**z_rand**が使用されます．

likelihood_fieldモデルでは**z_hit**と**z_rand**のみが使用されます．

いずれの場合も，使用される各重みの和は1になります．

---

**laser_min_range [double:-1.0]**  
ロボットに使用しているレーザーセンサの最小測定距離です．
-1.0を設定した場合はレーザーが報告した距離の最小値が使用されます．

**laser_max_range [double:-1.0]**  
ロボットに使用しているレーザーセンサの最大測定距離です．
-1.0を設定した場合はレーザーが報告した距離の最大値が使用されます．

**laser_max_beams [double:30]**  
フィルタの更新に使用される，1スキャン当たりの等間隔ビームの数を指定します．
この数値を大きくすると，より多くのビームがフィルタ更新に使われるようになります．
使用しているセンサの1スキャンあたりのビーム数をこの数値に設定すると，全てのビームが使用されるようになります．

**laser_z_hit [double:0.95]**
beamモデルにおける，正規分布成分の重み係数です．

**laser_z_short [double:0.1]**  
beamモデルにおける，指数分布成分の重み係数です．

**laser_z_max [double:0.05]**  
beamモデルにおける，無限値観測に起因する一様分布の重み係数です．

**laser_z_rand [double:0.05]**  
beamモデルにおける，ランダム観測に起因する一様分布の重み係数です．

**laser_sigma_hit [double: 0.2]**  
beamモデルまたはlikelihood_fieldモデルにおける，正規分布成分の標準偏差です．

**laser_lambda_short [double:0.1]**  
beamモデルにおける，指数分布成分のパラメータです．

**laser_likelihood_max_dist [double:2.0]**  
likelihood_modelにおける，レーザーの終点と地図上の障害物との最大距離です．

**laser_model_type [string:likelihood_field]**  
amclで使用するレーザーの数式モデルを指定します．"beam"，"likelihood_field"，"likelihood_field_prob"の3つから指定できます．

#### オドメトリモデルに関するパラメータ

**odom_model_type [string:diff]**  
ロボットの移動機構のモデルを指定します．"diff"，"omni"，"diff-corrected"，"omni-corrected"の4つの中から指定できます．
"*-corrected"は，[issue](https://github.com/ros-planning/navigation/issues/20)で報告されていたバグを修正したものであり，互換性を保つために別モデルとして用意されたものです．
こだわりが無ければ，"*-corrected"を使用すればよいと思います．

**odom_alpha1 [double:0.2]**  
オドメトリの回転成分が，オドメトリの回転成分にどれくらいの誤差を与えるかを指定します．

**odom_alpha2 [double:0.2]**  
オドメトリの直進成分が，オドメトリの回転成分にどれくらいの誤差を与えるかを指定します．

**odom_alpha3 [double:0.2]**  
オドメトリの直進成分が，オドメトリの直進成分にどれくらいの誤差を与えるかを指定します．

**odom_alpha4 [double:0.2]**  
オドメトリの回転成分が，オドメトリの直進成分にどれくらいの誤差を与えるかを指定します．

**odom_alpha5 [double:0.2]**  
ロボットの並進移動に関する誤差のパラメータです．ロボットの移動タイプが"omni"もしくは"omni-corrected"のときのみ使用されます．

**odom_frame_id [string:odom]**  
オドメトリ座標系のtfフレーム名を指定します．

**base_frame_id [string:base_link]**  
ロボットのベースフレームを指定します．

**global_frame_id [string:map]**  
グローバル座標系のフレーム名を指定します．たいていの場合，"map"が使われます．

**tf_broadcast [bool:true]**  
falseに指定すると，amclはグローバル座標系とオドメトリ座標系との間のtf変換を発行しなくなります．
