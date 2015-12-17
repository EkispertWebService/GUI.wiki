## WebAPI Document - GUIソリューション - サンプル

## 特定の探索条件を非表示にする

 特定の探索条件を非表示にします。  
 交通費として飛行機や寝台などを除外したい、航空保険特別料金の設定は不要など、変更されたくない時や不要な時などに設定してください。  
 また、「探索条件の初期表示を変更する」と併用すると初期値を変更した状態で非表示にすることが出来ます。  

## 動作確認

 [デモを見る](http://ekispertwebservice.github.io/GUI/sample/sample_condition_hidden.html)※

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

	function initCondition(){
        // 飛行機の条件は表示させない
        conditonApp.setConfigure(conditonApp.CONDITON_PLANE,"hidden");
        // 寝台列車の条件は表示させない
        conditonApp.setConfigure(conditonApp.CONDITON_SLEEPERTRAIN,"hidden");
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
        <input class="exp_sample_btn" type="button" value="探索" onClick="Javascript:search();">
    </div>

    <!-- 経路表示パーツ -->
    <div id="result"></div>

</body>
</html>
```
