# WebAPI Document - リファレンス

## 駅時刻表パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiStationTimeTable(container) | container の中に駅時刻表に必要な HTMLElement を生成します。<br>var stationTimetable = new expGuiStationTimeTable(document.getElementById("stationTimetable")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispStationTimetable(stationName, code [, date [, listener ]] ) | なし | 駅名から時刻表を表示します |
 | dispCourseTimetable(serializeData, sectionIndex [, listener ]) | なし | 探索結果を利用して時刻表を表示します |
 | searchLine(stationName [, date [, listener ]]) | なし | 駅名から路線を検索します |
 | getLineObjectList() | Array | 区間オブジェクトリストを取得します |
 | getTimeTableObject(lineCode) | object | 指定した時刻表オブジェクトを取得します |
 | setConfigure(name, value) | なし | 環境設定変更を行います |
 | bind(event, listener) | なし | イベントを設定します |
 | unbind(event) | なし | イベントを解除します |

 * **区間オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | code | 時刻表を特定する一意のコード（Read Only） |
 | name | 名称（Read Only） |
 | direction | 略称（Read Only） |

 ※区間オブジェクトはgetLineObjectListの戻り値でのみ定義されます。
 ※上記以外は'undefined'になります。

 * **時刻表オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | hour | 時を表す要素（Read Only） |
 | minute | 分を表す要素（Read Only） |
 | lineCode | 時刻表を特定する一意のコード（Read Only） |
 | lineKind | 列車等の種別情報を表す要素（Read Only） |
 | lineName | 列車等の名称を表す要素（Read Only） |
 | lineDestination | 列車等の行き先情報を表す要素（Read Only） |

 ※時刻表オブジェクトはgetTimeTableObjectの戻り値でのみ定義されます。

 * **イベント**

 | 書式 | 解説 |
 | ---- | ---- |
 | click | 時刻表内の特定の列車をクリックした際にコールされます |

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
