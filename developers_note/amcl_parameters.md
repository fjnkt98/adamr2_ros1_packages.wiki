# ACMLのパラメータ解説

ROS Navigation Stackのパッケージの1つである`amcl`のパラメータについて解説する記事です．

## amclパッケージの概要

[ROS Wikiのamclの記事](http://wiki.ros.org/amcl)に書かれているように，amclはパーティクルフィルタを用いて自己位置推定を行うパッケージです．

地図の情報，レーザースキャン，オドメトリの3つの情報から，ロボットの現在位置を確率的に推定します．

amclはパーティクルフィルタを用いており，リサンプリングにはKLDサンプリングアルゴリズムを使用しています．
また，レーザースキャンのモデルとしてビームモデルと尤度場モデルを選択できるようになっています．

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
