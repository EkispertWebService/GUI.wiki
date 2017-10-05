# WebAPI Document - リファレンス

## 拡張ツールパーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiTools() | 拡張ツールオブジェクトを生成します。<br>var expTools = new expGuiTools(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | json2xml(json) | string | jsonをxmlに変換します |
 | xml2json(xml) | string | xmlをjsonに変換します |

 ※json,xml共に文字列で渡してください。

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
