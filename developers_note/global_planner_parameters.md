# global_plannerのパラメータ解説

move_baseで使用されるグローバルパスプランナであるglobal_plannerのパラメータを解説します．

## Navigation Stackで使用できるグローバルパスプランナ

move_baseから使用できる主要なローカルプランナは以下の3つがあります．

- [navfn/NavfnROS](http://wiki.ros.org/navfn?distro=melodic)  
  ポテンシャル場を使用したダイクストラ法
- [carrot_planner/CarrotPlanner](http://wiki.ros.org/carrot_planner?distro=melodic)  
  ゴールに向かって直進するだけのプランナ
- [global_planner/GlobalPlanner](http://wiki.ros.org/global_planner?distro=melodic)  
  ダイクストラ法/A\*法によるプランナ

これらのプランナはpluginlibの機能を使って実装されており，move_baseの`base_global_planner`パラメータの設定によって動的に変更することができます．

ここでは，global_plannerで使われるパラメータについて解説します．

## 各種パラメータについての解説

**allow_unknown [bool: true]**  
プランナが未知の空間を横断する経路計画を作成できるようにするかどうかを指定するパラメータです．
地図の中に未知の空間がある事を前提とした設定項目なので，`costmap_2d`パッケージの障害物レイヤの設定で，`track_unknown_space`パラメータをtrueにしている必要があります．

**default_tolerance [double: 0.0]**  
プランナが指定するロボットの最終位置と，ゴール地点との許容範囲です．
この値を小さくするとより精密なナビゲーションができますが，ロボットの移動精度によってはゴールに辿り着くことができなくなる可能性も高まります．
ある程度広めに取っておくのが良いと思われます．

**visualize_potential [bool: false]**  
経路計画の計算に使用しているポテンシャル場を可視化するかどうかを指定します．ポテンシャル場はsensor_msgs/PointCloud2型で配信されます．

**use_dijkstra [bool: true]**  
trueの場合，ダイクストラ法を使って経路を計画します．falseの場合，A\*法を使って経路を計画します．

**use_quadratic [bool: true]**  
trueの場合，ポテンシャル場の近似に2次近似を使用します．falseの場合，単純近似を行います．

**use_grid_path [bool: false]**  
trueにすると，グリッドの境界に添ったカックカクの経路を計画するようになります．

**old_navfn-behavior [bool: false]**  
何らかの理由で，このプランナにnavfnと同じ挙動をして欲しい場合にtrueに設定します．

**lethal_cost [int: 253]**  
**neutral_cost [int: 50]**  
**cost_factor [double: 0.8]**  
これらのパラメータは経路のコストに関わるパラメータで，グローバルパスの品質に関わるパラメータです．

[ROS Navigation Stack Tuning Guide](http://kaiyuzheng.me/documents/navguide.pdf)に詳しい記述があるのですが，グローバルパスのコスト計算は，

コスト = COST_NEUTRAL + COST_FACTOR × (コストマップのセルの値)

で行われます．

`neutral_cost`が50のとき，入力値が50から253までの出力範囲に均等に広がるように，`cost_factor`はおよそ0.8に設定する必要があります．

`cost_factor`の値が高すぎる場合，パスのコストの値は障害物の周りに台地を持つことになり，パスの計画が上手く行かなくなる場合があります．例えば狭い廊下にいるときに，プランナが狭い廊下の全ての幅を等しく望ましくないものとして扱い，その結果中央を下るパスを計画しなくなります．

実験的には，`cost_factor`の値が低すぎたり高すぎたりすると，計画したパスの品質が低下します．質の良いパスとは，障害物を通ること無く，比較的平坦な曲率を持つパスです．`cost_factor`の値によって，きつい曲率を持つようになったり，障害物に衝突したりするようになってしまいます．

同様に，`neutral_cost`の値を極端なものにすることも同じような結果を引き起こします．

`lethal_cost`については，低すぎる値に設定すると，実現可能なパスが明らかになっていても，どのパスも実行不可能と判断される場合があります．

コストマップの設定にもよりますが，一般的にコストマップでは障害物の値を253として扱うので，`lethal_cost`も253に設定するのが好ましいと思われます．
