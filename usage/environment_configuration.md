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

## YP-Spurのインストール

ADAMR2ではモータの制御にYP-Spurを使用してるので，これをインストールする必要があります．

[YP-SpurのGitHubリポジトリ](https://github.com/openspur/yp-spur)に記載されている通りにインストールコマンドを実行します．リポジトリをクローンしてビルドするだけです．

README.mdには何故か記載されていませんが，`sudo ldconfig`コマンドを最後に実行しないと`ypspur-coordinator`コマンドが使えません．必ず実行しておくようにしましょう．

```bash
cd ~/
git clone https://github.com/openspur/yp-spur.git
cd yp-spur
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

## `adamr2_ros1_packages`のクローン＆ビルド

GitHubからこのリポジトリをワークスペースにクローンし，ビルドします．

ワークスペースに移動し，リポジトリをクローンします．

```bash
cd ~/catkin_ws/src
git clone https://github.com/fjnkt98/adamr2_ros1_packages.git
```

ビルドします．ビルドに必要な依存ライブラリはYP-Spurのみだったはずなので，ビルドできるはずです．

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

## その他依存パッケージのインストール

ADAMR2を実際に起動するには，いくつかのROSパッケージが不足している場合があります．不足しているパッケージは追加でインストールする必要があります．
