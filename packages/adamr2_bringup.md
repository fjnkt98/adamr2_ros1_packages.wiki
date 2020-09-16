# `adamr2_bringup`パッケージについて

## パッケージの目的

このパッケージは，ロボットに接続する各種デバイスの起動用のlaunchファイルを置くパッケージです．

パッケージには，LiDARやIMU等のセンサやゲームパッドのドライバを起動するlaunchファイル，及びロボットの実機を一発で動作可能にするlaunchファイルが置かれています．

## パッケージ内にあるlaunchファイルの種類

### adamr2_bringup.launch

ロボットに搭載されたモータドライバや各種センサを起動し，実機のロボットを動作可能な状態にするlaunchファイルです．

このlaunchファイルを実行することで，ロボットは走行可能な状態になります．
このlaunchファイル自体はjoyノードを呼び出しません．手動操縦と自律移動の両方に適用できるようにするためです．

### joy.launch

このlaunchファイルはゲームパッドを通して`geometry_msgs/Twist`型メッセージを配信できるようにするためのものです．  
`joy`ノードと`teleop_twist_joy`ノードを同時に立ち上げます．

使用するゲームパッドの種類に合わせた設定ファイルが`config`ディレクトリ内に置かれており，launchファイルによって設定ファイルに書かれたパラメータが読み込まれ，ノードへとパラメータが渡されます．

このlaunchファイルはADAMR2を操縦することを目的としたものなので，ADAMR2の`ros_control`コントローラがメッセージを受け取れるように，名前空間の設定を行っています．ADAMR2が使っているコントローラについては`adamr2_control`の説明および開発者ノートを参照してください．

### rplidar_a2.launch

このlaunchファイルは，ADAMR2に搭載するLiDARである「RPLiDAR A2」のドライバノードを起動するためのものです．  
このlaunchファイルは1つのノードを起動するだけのlaunchファイルです．
ならば必要ないのではないかと思いますが，このlaunchファイルを実行するだけでRPLiDARが単体で起動するので，RPLiDARの動作確認が楽になります．
また，他のlaunchファイルからRPLiDARを起動するときもlaunchファイルがシンプルになります．

### realsense.launch

このlaunchファイルは，Intel Realsense d435のドライバノードを起動するためのものです．

このlaunchファイルを実行することで，Realsenseが起動し，画像メッセージとPointCloud2メッセージが配信されます．

### check_lidar_coordinate.launch

このlaunchファイルは実験用のlaunchファイルです．
RPLiDARのドライバノードを起動し，ロボットのURDFモデルをRVizに表示します．

RPLiDARの座標系が少々クセのあるもので，ロボットのシステムに組み込む際に座標系の確認が必要となったので用意しました．
