[Welcome to the r1_ugv_sim wiki](https://github.com/aionrobotics/r1_ugv_sim)　日本語翻訳ページ

![](https://blog-imgs-122.fc2.com/k/a/i/kaiyuryozin/1536563441vaVGp8FyJEFYHIS1536563440.gif)


`docs` - Mass properties data for each mesh, exported from SolidWorks.  
`r1_description` - The model mesh files The URDFs Rviz launch file, to visualize the robot model and play with the joints  
`r1_gazebo` - A .gazebo config file which defines the skid-steer controller and other dynamics properties for the rover in Gazebo The Gazebo launch file which brings up the rover in Gazebo (in the WillowGarage world ... might take some time to load at first launch)  
`r1_teleop` - A simple teleop node for an Xbox controller so you can drive the rover around in Gazebo to test dynamics props/the skid-steer controller The teleop launch file which brings up the teleop node and Joy to read from the controller  

* `docs` - SolidWorksからエクスポートされた各メッシュの質量プロパティデータ。
* `r1_description` - モデルメッシュファイルURDFs Rvizの起動ファイル。ロボットモデルを視覚化し、関節で遊ぶ
* `r1_gazebo` - Gazeboのローバーのskid-steerコントローラとその他のダイナミクスプロパティを定義する.gazebo設定ファイルGazeboのローバーを起動するGazebo起動ファイル（WillowGarageの世界では...最初に読み込むには時間がかかる 打ち上げ）
* `r1_teleop` - Xboxコントローラー用のシンプルなTeleopノード。Gazeboのローバーを動かしてダイナミックスプロッド/スキッドステアコントローラーをテストすることができます。
teleopノードとJoyを起動してコントローラーから読み込む
```
catkinワークスペースが構築されたら、次のいずれかを実行してモデルを表示します。

`roslaunch r1_description display.launch`  
`roslaunch r1_gazebo gazebo.launch`
