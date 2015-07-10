## WebAPI Document - GUIソリューション - プラクティス#4

**駅名入力パーツを2つに増やす**

今回のプラクティスでは前回追加した駅名入力パーツを2つにして出発地と目的地の2か所を入力できるようにします。

1. パーツのグローバル変数を追加します。

		var stationApp2;// 駅名入力パーツ#2

 ※1つ目の駅名入力パーツとは異なる変数名を設定します。

2. 初期化用のスクリプトを追加します。

		// 駅名入力パーツ#2初期化
		stationApp2 = new expGuiStation(document.getElementById("station2"));
		stationApp2.dispStation();

3. HTMLに駅名入力パーツを表示するdivタグを追加します。

		目的地
		<div id="station2" style="width:100%;"></div>

**サンプル**

	<html>
	  <head>
	    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
	    <title>
	    Webサービスサンプル
	    </title>
	    <!-- ヘッダ部分 -->
	    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">
	    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiStation.css">
	    <script type="text/javascript" src="expGuiDateTime.js?key=keycode" charset="UTF-8"></script>
	    <script type="text/javascript" src="expGuiStation.js?key=keycode" charset="UTF-8"></script>
	    <!-- 初期化スクリプト部分 -->
	    <script type="text/javascript">
	      <!--
	var dateTimeApp;// 日付入力パーツ
	var stationApp1;// 駅名入力パーツ#1
	var stationApp2;// 駅名入力パーツ#2
	/*
	 * パーツを初期化
	 */
	function init(){
	  // 日付入力パーツ初期化
	  dateTimeApp = new expGuiDateTime(document.getElementById("dateTime"));
	  dateTimeApp.dispDateTime();
	  // 駅名入力パーツ#1初期化
	  stationApp1 = new expGuiStation(document.getElementById("station1"));
	  stationApp1.dispStation();
	  // 駅名入力パーツ#2初期化
	  stationApp2 = new expGuiStation(document.getElementById("station2"));
	  stationApp2.dispStation();
	}
	// -->
	    </script>
	  </head>
	  <body onLoad="Javascript:init();">
	    <!-- パーツ表示部分 -->
	    <div id="dateTime"></div>
	    出発地
	    <div id="station1" style="width:100%;"></div>
	    目的地
	    <div id="station2" style="width:100%;"></div>
	  </body>
	</html>

[次のプラクティスへ](html5_demo_5)
