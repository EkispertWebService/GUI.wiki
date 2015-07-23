# WebAPI Document - GUIソリューション - チュートリアル

 * **日付入力**

 日付、および、時間を設定出来ます。<br>
 なお、探索属性により、時間の入力が不要な場合があります。<br>

 * **インクルード**

		<script type="text/javascript" src="expGuiDateTime.js?key=keycode" charset="UTF-8"></script>
		<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">

 * **サンプルコード**

		<html>
		  <head>
		    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
		    <title>
		    Webサービスサンプル
	    	</title>
		    <link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">
		    <script type="text/javascript" src="expGuiDateTime.js?key=keycode" charset="UTF-8">
		    </script>
		    <script type="text/javascript">
		      <!--
		var dateTimeApp;
		/*
		 * パーツを初期化
		 */
		function init(){
		  // 日付入力パーツ初期化
		  dateTimeApp = new expGuiDateTime(document.getElementById("dateTime"));
		  dateTimeApp.dispDateTime();
		}
		// -->
		    </script>
		  </head>
		  <body onLoad="Javascript:init();">
		    <div id="dateTime">
		    </div>
		  </body>
		</html>
