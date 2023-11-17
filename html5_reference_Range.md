# WebAPI Document - リファレンス

## 範囲探索パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiRange() | 路線情報オブジェクトを生成します。<br>var stationRange = new expGuiRange(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchMultipleStation(stationName, upperMinute [, listener ]) | なし | 駅と移動にかかる上限値(単位:分)を指定し、範囲探索を行います |
 | searchStation(stationName, upperLimit [, listener ]) | なし | 駅と移動にかかる上限値(単位:分)を指定し、範囲探索を行います<br>(非推奨。searchMultipleStationの利用を推奨。) |
 | getStationList() | string | 駅一覧をカンマ区切りで取得します  |
 | getPointObject(stationName) | object | 駅名を指定し、駅一覧から地点オブジェクトを取得します |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | name | 名称（Read Only） |
 | code | 駅コード（Read Only） |
 | kenCode | 都道府県コード（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | minute | 起点駅からの時間(分)を表す要素（Read Only） |

 ※地点オブジェクトはgetPointObjectの戻り値でのみ定義されます。

 * **環境設定**

 setConfigure関数で指定できる値です。

 | パラメータ名 | 内容 | デフォルト値 |
 | ------------ | ---- | ------------ |
 | transferCount | 乗り換え回数(int)の指定を行います | 乗り換え回数を考慮しない |

## 全パーツ共通の環境設定

 * **環境設定**

 setConfigure関数で指定できる値です。

 | パラメータ名 | 引数 | 説明 |
 | ------------ | ---- | ---- |
 | apiURL | 文字列(URL) | APIのURLを指定します |
 | agent | [定数](html5_reference_Value):端末種別 | 指定した端末種別向けのデザインに変更します ※端末種別の指定は指定した端末以外を制限するものではありません。 |
 | ssl | true:https通信/false:http通信 | SSL暗号化通信のオンオフを切り替えます 例: `setConfigure("ssl", true)` |
 | key | アクセスキー | アクセスキーを、URL埋め込みではなくメソッド経由で指定します |
