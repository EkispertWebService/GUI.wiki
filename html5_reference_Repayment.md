# WebAPI Document - リファレンス

## 定期払戻計算パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiRepayment(container) | container の中に定期払戻計算に必要な HTMLElement を生成します。<br>var repayment = new expGuiRepayment(document.getElementById("repayment")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispRepayment(repaymentInterface, [, listener ] ) | なし | repaymentInterfaceオブジェクトを指定し、払い戻し計算金額を表示します |
 | getRepayPrice() | int | 払い戻し金額を取得します |
 | getRepayCount() | int | 払い戻し計算区間数を取得します |
 | getRepayObject(int) | object | 区間番号を指定し、払い戻し計算オブジェクトを取得します |
 | getPointObject(name) | object | 停車駅を指定し、地点オブジェクトを取得します |
 | createRepaymentInterface() | object | RepaymentInterfaceオブジェクトを作成します |
 | setConfigure(name, value) | なし | 環境設定変更を行います |
 | bind(event, listener) | なし | イベントを設定します |
 | unbind(event) | なし | イベントを解除します |

 * **repaymentInterface**

 | 書式 | 解説 |
 | ---- | ---- |
 | setSerializeData(serializeData) | 探索結果のシリアライズデータを指定 |
 | getSerializeData() | serializeData設定値取得 |
 | setStartDate(int) | 定期利用開始日(YYYYMMDD)設定 |
 | getStartDate() | 定期利用開始日設定値取得 |
 | setBuyDate(int) | 定期購入日(YYYYMMDD)設定 |
 | getBuyDate() | 定期購入日設定値取得 |
 | setRepaymentDate(int) | 払い戻し日(YYYYMMDD)設定 |
 | getRepaymentDate() | 払い戻し日設定値取得 |
 | setValidityPeriod([定数](html5_reference_Value):定期券種別) | 定期券有効期間の設定 |
 | getValidityPeriod() | 払い戻し日設定値取得 |
 | setChangeSection(boolean) | 払い戻しの際、区間変更計算式適用の設定 |
 | getChangeSection() | 区間変更計算式適用の設定値取得 |

 * **払い戻し計算オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | payPrice | 購入金額（Read Only） |
 | usedPrice | 使用済金額（Read Only） |
 | feePrice | 手数料（Read Only） |
 | repayPrice | 払戻金額（Read Only） |
 | validityPeriod | 有効期間（Read Only） |
 | state | 定期の状態（Read Only） |
 | from | 出発地の名称（Read Only） |
 | to | 到着地の名称（Read Only） |

 * **地点オブジェクト**

 | メンバー名 | 解説 |
 | ---------- | ---- |
 | code | 駅コード（Read Only） |
 | name | 名称（Read Only） |
 | type | 交通種別（Read Only） |
 | type_detail | より詳細な交通種別（Read Only） |
 | kenCode | 都道府県コード（Read Only） |

 * **イベント**

 | 書式 | 解説 |
 | ---- | ---- |
 | change | 区間や計算の有無を変更した際にコールされます |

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
