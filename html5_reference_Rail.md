# WebAPI Document - リファレンス

## 路線情報パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiRail() | 路線情報オブジェクトを生成します。<br>var rail = new expGuiRail(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchCorporation([corporationName [, listener ]]) | なし | 会社名を検索します |
 | getCorporationList() | string | 会社名一覧をカンマ区切りで取得します  |
 | searchRail(corporationName [, listener ]) | なし | 会社名で路線名を検索します |
 | getRailList() | string | 路線名一覧をカンマ区切りで取得します  |
 | searchStation(railName, [定数](html5_reference_Value):方向 [, listener ]) | なし | 路線名と方向で停車駅を検索します |
 | getStationList() | string | 停車駅一覧をカンマ区切りで取得します  |
 | getPointObject(name) | object | 停車駅を指定し、地点オブジェクトを取得します |
 | getDirection() | [定数](html5_reference_Value):方向 | 検索済みの停車駅一覧の方向を取得します |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | code | 駅コード（Read Only） |
 | name | 名称（Read Only） |
 | yomi | 読みかな（Read Only） |
 | lati | 緯度 (度.分.秒.100分の1秒)（Read Only） |
 | lati_d | 緯度 (度)（Read Only） |
 | longi | 経度 (度.分.秒.100分の1秒)（Read Only） |
 | longi_d | 経度 (度)（Read Only） |
 | gcs | 測地系（Read Only） |
 | kenCode | 都道府県コード（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | onRoute | 経路フラグ（Read Only） |
 | onRouteEdge | 折り返し経路フラグ（Read Only） |
 | getOff | 降車可能フラグ。true:可能、false:不可能（Read Only） |

 ※地点オブジェクトはgetPointObjectの戻り値でのみ定義されます。

 * **環境設定**
 setConfigure関数で指定できる値です。

 | パラメータ名 | 内容 |
 | ------------ | ---- |
 | type | 表示される交通種別の絞り込みを行います |
 | prefectureCode | 表示される都道府県の指定を行います |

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
