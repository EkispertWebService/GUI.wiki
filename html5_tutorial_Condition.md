# WebAPI Document - チュートリアル

 * **探索条件**

 探索条件を指定することが出来ます。<br>
 また、管理者によりデフォルト値の変更も可能です。<br>

 ''インクルード''

		<script type="text/javascript" src="expGuiCondition.js?key=keycode" charset="UTF-8"></script>
		<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">

 ''サンプルコード''

		<html>
		  <head>
		    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
		    <title>
		    Webサービスサンプル
		    </title>
		    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
		    <script type="text/javascript" src="expGuiCondition.js?key=keycode" charset="UTF-8">
		    </script>
		    <script type="text/javascript">
		      <!--
		var conditionApp;
		/*
		 * パーツを初期化
		 */
		function init(){
		  // 日付入力パーツ初期化
		  conditionApp = new expGuiCondition(document.getElementById("condition"));
		  conditionApp.dispCondition();
		}
		// -->
		    </script>
		  </head>
		  <body onLoad="Javascript:init();">
		    <div id="condition">
		    </div>
		  </body>
		</html>
