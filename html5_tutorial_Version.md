# WebAPI Document - GUIソリューション - チュートリアル

 * **バージョン情報**

 駅すぱあとのデータの詳細情報を取得します

 ''インクルード''

		<script type="text/javascript" src="expGuiVersion.js?key=keycode" charset="UTF-8"></script>

 ''利用例''

		<html>
		  <head>
		    <meta http-equiv="Content-Type" content="text/html; charset=shift_jis" />
		    <title>
		    Webサービスサンプル
		    </title>
		    <link class="css" rel="stylesheet" type="text/css" href="sample.css">
		    <script type="text/javascript" src="expGuiVersion.js?key=keycode" charset="UTF-8">
		    </script>
		    <script type="text/javascript">
		      <!--
		var version;
		/*
		 * パーツを初期化
		 */
		function init(){
		  // 駅情報
		  version = new expGuiVersion();
		  version.getVersion(setVersionInfo);
		}
		/*
		 * バージョン情報取得コールバック
		 */
		function setVersionInfo(isSuccess){
		  if(!isSuccess){
		    alert("バージョン情報が取得できませんでした");
		  }else{
		      // エンジンバージョン
		      alert(version.getEngineVersion());
		    
		  }
		}
		// -->
		    </script>
		  </head>
		  <body onLoad="Javascript:init();">
		  </body>
		</html>