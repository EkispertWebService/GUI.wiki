# WebAPI Document - リファレンス

## 駅情報パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiStationInfo() | 駅情報オブジェクトを生成します。<br>var stationInfo = new expGuiStationInfo(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchStation(lati, longi, gcs, [, radius [, listener ]]) | なし | 駅を指定した座標（緯度経度）と半径（m）で検索します |
 | getStation(stationName [, listener ]) | なし | 駅名で駅情報を取得します |
 | getStationOldName(oldName [, listener ]) | なし | 旧駅名で駅情報を取得します |
 | getAllStation([ listener ]) | なし | 名称を指定せずに駅情報を取得します |
 | getStationList() | string | 駅名一覧をカンマ区切りで取得します  |
 | getPointObject(stationName) | object | 停車駅を指定し、地点オブジェクトを取得します |
 | getStationInfo(name [, listener ]) | なし | 指定した駅の付加情報を取得します |
 | getInformationList([定数](html5_reference_Value):情報種別) | string | 付加情報を取得します |
 | getInformationObject(name, [定数](html5_reference_Value):情報種別) | object | 付加情報オブジェクトを取得します |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | code | 駅コード（Read Only） |
 | name | 名称（Read Only） |
 | yomi | 読みかな（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | lati | 緯度 (度.分.秒.100分の1秒)（Read Only） |
 | lati_d | 緯度 (度)（Read Only） |
 | longi | 経度 (度.分.秒.100分の1秒)（Read Only） |
 | longi_d | 経度 (度)（Read Only） |
 | gcs | 測地系（Read Only） |
 | kenCode | 都道府県コード（Read Only） |

 ※地点オブジェクトはgetPointObjectの戻り値でのみ定義されます。

 * **付加情報オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | name | 名称（Read Only） |
 | type | 交通種別（Read Only） |
 | color | 色を表す要素（Read Only） |
 | corporation | 運行会社名（Read Only） |
 | comment | コメント文字列（Read Only） |

 ※付加情報オブジェクトはgetInformationObjectの戻り値でのみ定義されます。

 * **環境設定**
 setConfigure関数で指定できる値です。

 | パラメータ名 | 内容 |
 | ------------ | ---- |
 | corporationBind | 対象とする会社名を固定します |
 | type | 対象とする交通種別の絞り込みを行います |
 | prefectureCode | 表示される都道府県の指定を行います  |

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
