# WebAPI Document - リファレンス

## 日付入力パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiDateTime(container) | container の中に日付入力に必要な HTMLElement を生成します。<br>var dateTimeApp = new expGuiDateTime(document.getElementById("dateTime")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispDateTime([[定数](html5_reference_Value):探索種別]) | なし | 日付入力パーツを表示します |
 | checkDate() | boolean | 入力された日付が正しいかどうかをチェックします |
 | getDate() | string | 入力された値「yyyymmdd」を取得します |
 | getTime() | string | 入力された値「hh24mi」を取得します |
 | getSearchType() | [定数](html5_reference_Value):探索種別 | 選択された探索種別を取得します |
 | setSearchType([定数](html5_reference_Value):探索種別) | なし | 指定した探索種別に変更します |
 | setDate(yyyymmdd) | なし | 指定した日付に変更します |
 | setTime(hh24mi) | なし | 指定した時間に変更します |
 | openCalendar() | なし | カレンダーを開きます |
 | closeCalendar() |  なし | カレンダーを閉じます |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

## 全パーツ共通の環境設定

 * **環境設定**
 setConfigure関数で指定できる値です。

 | パラメータ名 | 引数 | 説明 |
 | ------------ | ---- | ---- |
 | apiURL | 文字列(URL) | APIのURLを指定します |
 | agent | [定数](html5_reference_Value):端末種別 | 指定した端末種別向けのデザインに変更します ※端末種別の指定は指定した端末以外を制限するものではありません。 |
 | ssl | true:https通信/false:http通信 | SSL暗号化通信のオンオフを切り替えます 例: `setConfigure("ssl": true)` |
 | keycode | アクセスキー | アクセスキーを、URL埋め込みではなくメソッド経由で指定します |

 ※端末種別の指定は指定した端末以外を制限するものではありません。
