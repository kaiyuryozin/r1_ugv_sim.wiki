Welcome to the r1_ugv_sim wiki!　日本語翻訳ページ

![](https://blog-imgs-122.fc2.com/k/a/i/kaiyuryozin/1536563441vaVGp8FyJEFYHIS1536563440.gif)

* `docs` - SolidWorksからエクスポートされた各メッシュの質量プロパティデータ。
* `r1_description` - モデルメッシュファイルURDFs Rvizの起動ファイル。ロボットモデルを視覚化し、関節で遊ぶ
* `r1_gazebo` - Gazeboのローバーのskid-steerコントローラとその他のダイナミクスプロパティを定義する.gazebo設定ファイルGazeboのローバーを起動するGazebo起動ファイル（WillowGarageの世界では...最初に読み込むには時間がかかる 打ち上げ）
* `r1_teleop` - Xboxコントローラー用のシンプルなTeleopノード。Gazeboのローバーを動かしてダイナミックスプロッド/スキッドステアコントローラーをテストすることができます。teleopノードとJoyを起動してコントローラーから読み込む
```
catkinワークスペースが構築されたら、次のいずれかを実行してモデルを表示します。
```
roslaunch r1_description display.launch
roslaunch r1_gazebo gazebo.launch
```