## WebAPI Document - GUIソリューション - サンプル

## 指定した経路をPOSTする

 指定した経路をサーバーに送信します。  
 サンプルでは定期経路、および、1ヶ月の定期代をセットしてフォームで送信するようにしています。  
 また、片道、往復の金額や出発時刻、到着時刻など、様々な情報を取り出して送信することが可能です。  

## 動作確認

 [デモを見る](http://ekispertwebservice.github.io/GUI/sample/sample_result_post.html)※

 ※デモでは出発地が"高円寺"固定となっておりますが、実際のサンプルでは自由に設定いただけます。
 ※デモではクッキーをオフにしております。

## 利用方法

 * **HTML5サンプルコードのコピー**

 1. HTML5サンプルコードをGitHubからダウンロードします。
 1. 各パーツのjsファイル、expCssディレクトリ、expImagesディレクトリ一式をコピーします。※
 1. サンプルコード(sampleディレクトリ)の expSample.js と expSample.css をコピーします。

 ※expCssディレクトリ、expImagesディレクトリはディレクトリ付きで全てコピーしてください。

 * **HTMLファイルの作成**

 1. 空のテキストファイルを作成します。
 1. 下記のHTMLサンプルコードを貼り付けます。
 1. _keycode_の部分に弊社発行のアクセスキー(認証キー)記述します。
 1. テキストファイルの文字コードにutf-8を指定し、_任意のファイル名_.htmlで保存します。

## HTMLサンプルコード

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN" "http://www.w3.org/TR/REC-html40/loose.dtd">
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0//EN" "http://www.w3.org/TR/REC-html40/strict.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>Webサービスサンプル</title>
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiDateTime.css">
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiStation.css">
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCondition.css">
<link class="css" rel="stylesheet" type="text/css" href="expCss/expGuiCourse.css">
<link class="css" rel="stylesheet" type="text/css" href="expSample.css">
<script type="text/javascript" src="expGuiDateTime.js" charset="UTF-8"></script>
<script type="text/javascript" src="expGuiCondition.js" charset="UTF-8"></script>
<script type="text/javascript" src="expGuiStation.js" charset="UTF-8"></script>
<script type="text/javascript" src="expGuiCourse.js" charset="UTF-8"></script>
<script type="text/javascript" src="expSample.js" charset="UTF-8"></script>
<script type="text/javascript">
<!--
    var key = "keycode";

    function initDateTime(){
        // 平均経路探索のみに制限
        dateTimeApp.dispDateTime(dateTimeApp.SEARCHTYPE_PLAIN);
    }

	function initCondition(){
        // 定期の探索条件に変更
		conditonApp.setCondition(conditonApp.CONDITON_PRICETYPE,conditonApp.PRICE_TEIKI);
		conditonApp.setConfigure(conditonApp.CONDITON_PRICETYPE,"hidden");
	}

    function setForm(){
        // 定期券の情報をフォームに格納
        if(resultApp.getTeiki()){
            document.getElementById("form_teikiRoute").value = resultApp.getTeiki();
            document.getElementById("form_price").value = resultApp.getTeikiPrice(resultApp.TEIKI1);
        }
    }
// -->
</script>
</head>
<body onLoad="Javascript:init();">

    <!-- 日付入力パーツ -->
    <h3 class="exp_sample_header">出発日</h3>
    <div id="dateTime"></div>
    
    <!-- 探索条件パーツ -->
    <h3 class="exp_sample_header">探索条件</h3>
    <div id="condition"></div>

    <!-- 駅名入力パーツ -->
    <h3 class="exp_sample_header">地点情報</h3>
    <div class="exp_sample_title">
        出発地
    </div>
    <div id="station1" style="width:100%;"></div>
    <div class="exp_sample_title">
        目的地
    </div>
    <div id="station2" style="width:100%;"></div>

    <!-- 探索実行ボタン -->
    <div class="exp_sample_btn_area">
        <input class="exp_sample_btn" type="button" value="探索" onClick="Javascript:search(setForm);">
    </div>

    <!-- 経路表示パーツ -->
    <div id="result"></div>

    <!-- POSTサンプル用フォーム -->
    <h3 class="exp_sample_header">フォームの部分</h3>
    <form action="/" method="post">
        定期経路：<input type="text" id="form_teikiRoute" size="40"><br>
        金額(1ヶ月)：<input type="text" id="form_price" size="40"><br>
        <input type="button" value="送信ボタン" onClick="Javascript:alert('このボタンをsubmitに変えると送信になります');">
    </form>

</body>
</html>
```
