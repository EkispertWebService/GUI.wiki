## WebAPI Document - GUIソリューション - プラクティス#5

**探索条件パーツを追加**

今回のプラクティスでは探索条件パーツを追加し、探索条件の変更が行えるようにします。

1. 探索条件パーツをインクルードします。

		<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
		<script type="text/javascript" src="expGuiCondition.js?key=keycode" charset="UTF-8"></script>

 ※keycodeにはご契約のアクセスキーを設定してください。

2. パーツのグローバル変数を追加します。

		var conditonApp;// 探索条件パーツ

3. 初期化用のスクリプトを追加します。

		// 探索条件パーツ初期化
		conditonApp = new expGuiCondition(document.getElementById("condition"));
		conditonApp.dispCondition();

4. HTMLに探索条件パーツを表示するdivタグを追加します。

	<div id="condition"></div>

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
	    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
	    <script type="text/javascript" src="expGuiDateTime.js?key=keycode" charset="UTF-8"></script>
	    <script type="text/javascript" src="expGuiStation.js?key=keycode" charset="UTF-8"></script>
	    <script type="text/javascript" src="expGuiCondition.js?key=keycode" charset="UTF-8"></script>
	    <!-- 初期化スクリプト部分 -->
	    <script type="text/javascript">
	      <!--
	var dateTimeApp;// 日付入力パーツ
	var stationApp1;// 駅名入力パーツ#1
	var stationApp2;// 駅名入力パーツ#2
	var conditonApp;// 探索条件パーツ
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
	  // 探索条件パーツ初期化
	  conditonApp = new expGuiCondition(document.getElementById("condition"));
	  conditonApp.dispCondition();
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
	    <div id="condition"></div>
	  </body>
	</html>

[次のプラクティスへ](html5_demo_6)
