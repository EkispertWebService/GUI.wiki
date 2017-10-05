# WebAPI Document - リファレンス

## 分割計算パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiDivided() | 分割計算オブジェクトを生成します。<br>var divided = new expGuiDivided(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchTeikiDivided(string [, listener ]) | なし | シリアライズデータを指定し、定期代の分割計算金額を取得します |
 | searchFareDivided(string [, listener ]) | なし | シリアライズデータを指定し、運賃の分割計算金額を取得します |
 | getPrice([定数](html5_reference_Value):金額種別) | int | 分割計算金額を取得します |
 | getDividedCount() | int | 分割計算区間数を取得します |
 | getDividedObject(int) | object | 区間番号を指定し、分割計算金額オブジェクトを取得します |
 | getPointObject(name) | object | 停車駅を指定し、地点オブジェクトを取得します |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

 * **分割計算金額オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | type | 金額種別（Read Only） |
 | price | 金額を表す要素（Read Only） |
 | from | 出発地の名称（Read Only） |
 | to | 到着地の名称（Read Only） |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | code | 駅コード（Read Only） |
 | name | 名称（Read Only） |
 | yomi | 読みかな（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | kenCode | 都道府県コード（Read Only） |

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
