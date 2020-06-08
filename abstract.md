# パッケージ構成

パッケージの構成は次のようになっている．

| パッケージ名       | 説明                                                          |
| ------------------ | ------------------------------------------------------------- |
| adamr2             | メタパッケージ                                                |
| adamr2_bringup     | 各種デバイスの起動用launchファイルを含むパッケージ            |
| adamr2_control     | `diff_drive_controller`起動用launchファイルを含むパッケージ   |
| adamr2_description | ロボットのURDFを記述したファイルを含むパッケージ              |
| adamr2_driver      | モータドライバのドライバを含むパッケージ                      |
| adamr2_gazebo      | Gazeboシミュレーションのためのlaunchファイルを含むパッケージ  |
| adamr2_navigation  | 自律移動のためのlaunchファイルを含むパッケージ                |
| adamr2_slam        | 地図作成のためのlaunchファイルを含むパッケージ                |

各パッケージの関係は図のようになっている．

TODO: 関係図の作成
