# WebAPI Document - リファレンス

## 回数券情報パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiCoupon() | 回数券情報オブジェクトを生成します。<br>var coupon = new expGuiCoupon(); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | searchCoupon([couponName [, listener ]]) | なし | 駅すぱあとの保持する回数券の一覧を検索します |
 | getCouponList() | string | 回数券の一覧をカンマ区切りで取得します |
 | searchCouponDetail(couponName [, listener ]) | string | 回数券の名称を指定し、回数券の詳細情報を検索します |
 | getCouponDetailList() | string | 回数券の詳細情報一覧をカンマ区切りで取得します |
 | getCouponObject(couponDetaiName) | object | 回数券の詳細名称を指定し、回数券オブジェクトを取得します |
 | searchCourseCoupon(serializeData [, listener ]) | string | 探索結果を利用して回数券を検索します |
 | setConfigure(name, value) | なし | 環境設定変更を行います |

 * **回数券オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | name | 名称（Read Only） |
 | count | 枚数などの数（Read Only） |
 | validPeriod | 有効期間（Read Only） |
 | direction | 回数券の設定区間の方向（Read Only） |
 | price | 合計金額（Read Only） |

 ※回数券オブジェクトはgetCouponObjectの戻り値でのみ定義されます。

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
