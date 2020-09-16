# ADAMR2の開発環境の構築

このページではADAMR2のROSパッケージの開発を行うための開発環境の構築手順について説明します．

## 環境

- Ubuntu 18.04 LTS

## ROS Melodicのインストール

[ROS Wiki](http://wiki.ros.org/melodic/Installation/Ubuntu)の手順に従ってROS Melodicをインストールします．

ターミナルを開き，以下のコマンドを順番に実行すればROSをインストールすることができます．

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

```bash
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

```bash
sudo apt update
```

```bash
sudo apt install ros-melodic-desktop-full
```

```bash
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

```bash
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
```

```bash
sudo apt install python-rosdep
```

```bash
sudo rosdep init
rosdep update
```

## Catkin Build Toolsのインストール

ROS1のモダンなビルドツールとして，[Catkin Command Line Tools](https://catkin-tools.readthedocs.io/en/latest/)が開発されています．

ROS WikiやROSの教本などでは`catkin_make`コマンドを使ってワークスペースの設定やパッケージのビルドを行っていますが，catkin toolsの方が使い勝手が良いです．これからROS1を始める際は`catkin_make`コマンドでなくこちらを使うことをおすすめします．

Catkin Build ToolsはデフォルトでROSに含まれていないので，追加でインストールする必要があります．￥

```bash
sudo apt install python-catkin-tools
```

これをインストールすることによって，`catkin`コマンドが使えるようになります．

## ワークスペースの初期化

`catkin`コマンドを使って，ROSのワークスペースを初期化します．以下のコマンドを実行します．

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin init
```

## `adamr2_ros1_packages`のクローン

GitHubからこのリポジトリをワークスペースにクローンします．

ワークスペースに移動し，リポジトリをクローンします．

```bash
cd ~/catkin_ws/src
git clone https://github.com/fjnkt98/adamr2_ros1_packages.git
```

この時点ではまだビルド時依存パッケージであるYP-Spurがインストールされていないので，パッケージのビルドはできません．

## 依存パッケージのインストール

`adamr2_ros1_pakcages`以下のパッケージをビルドするため，またADAMR2の起動に必要なパッケージをインストールするために，これらのパッケージが依存しているパッケージをインストールします．

依存パッケージのインストールには`rosdep`コマンドが便利です．`rosdep`コマンドを使うことで，それぞれのパッケージが依存しているパッケージを一括でインストールすることができます．

`rosdep`を使って依存パッケージをインストールするには，以下のコマンドを実行します．

```bash
rosdep install -i --from-path ~/catkin_ws/src/adamr2_ros1_packages/
```

このコマンドを実行することで，`adamr2_ros1_packages`以下にある全てのパッケージに対して，`rosdep`が依存関係を解決し，不足しているものを`apt-get`コマンドを使用して自動的にインストールしてくれます．

尚，この作業を行うことで，YP-Spurのバイナリも一緒にインストールされます．[YP-SpurのGitHubリポジトリ](https://github.com/openspur/yp-spur)に記載されているインストールコマンドを実行する必要はありません．

また，YP-Spur用のROSラッパーとして`ypspur-ros`パッケージも提供されていますが，ADAMR2では使用しません．

## パッケージのビルド

依存関係を全て解決したので，パッケージをビルドできるようになりました．以下のコマンドを使ってビルドを実行します．

```bash
cd ~/catkin_ws
catkin build
```

ビルドが完了したら，ワークスペース内の`setup.bash`スクリプトを読み込んでおきます．

```bash
source ~/catkin_ws/devel/setup.bash
```

ついでに，`~/.bashrc`に書き込んで自動化してしまいましょう．

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```

## 環境の初期設定

実際にロボットの実機を動かすときは，いくつかの環境設定を行います．

## 環境設定

環境設定は，リポジトリ内のシェルスクリプトを実行することで行うことができます．
`adamr2_ros1_packages/utility`ディレクトリ内にある`setup_environment.sh`を実行します．

```bash
cd ~/catkin_ws/src/adamr2_ros1_packages/utility
bash setup_environment.sh
```

このシェルスクリプトが何をしているかというと，以下の処理を実行しています．

- 実際のロボットを動かすために必要なアプリケーション`ypspur-coordinator`を実行するスクリプトに対して，実行権限を付与します
- 走行実験で取得したbagファイルや地図ファイルを保存しておくためのディレクトリをホームディレクトリに生成します

手動で行うのが面倒な作業を一括で行ってくれます．

## USBデバイス名の固定

また，USBデバイスのデバイスパスを固定するために，udev rulesを適用します．

T-Frogモータードライバ及びRPLiDARをPCに接続した状態で，`adamr2_ros1_packages/utility/udev`ディレクトリ内にある`set_udev_rules.sh`を実行します．

内部で`sudo`コマンドを実行しているため，このシェルスクリプトを実行する際にはパスワードを要求されることがあります．

このシェルスクリプトを実行することによって，T-FrogモータードライバとRPLiDARのデバイスパスが，それぞれ`/dev/tfrog-driver`と`/dev/rplidar`に固定されます．

実際は固定されるわけではなく，`/dev/tfrog-driver`と`/dev/rplidar`というシンボリックリンクを作成し，デバイスパスの実体と繋いでいるだけです．
