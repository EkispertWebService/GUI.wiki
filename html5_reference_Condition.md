# WebAPI Document - リファレンス

## 探索条件パーツ

 * **構築**

 | 書式 | 解説 |
 | ---- | ---- |
 | expGuiCondition(container) | container の中に探索条件に必要な HTMLElement を生成します。<br>var conditonApp = new expGuiCondition(document.getElementById("condition")); |

 * **関数**

 | 書式 | 戻り値 | 解説 |
 | ---- | ------ | ---- |
 | dispCondition() | なし | 探索条件パーツを表示します |
 | dispConditionSimple() | なし | 簡易的な探索条件パーツを表示します |
 | getPriceType() | [定数](html5_reference_Value):運賃種別 | 設定した運賃種別を取得します |
 | getConditionDetail() | string | 設定した詳細探索条件データを取得します |
 | getAnswerCount() | int | 設定した最大回答数を取得します |
 | getSortType() | [定数](html5_reference_Value):ソート種別 | 設定したソート種別を取得します |
 | setCondition([定数](html5_reference_Value):探索条件, value) | なし | 指定した探索条件に変更します |
 | setCondition(answerCount, [定数](html5_reference_Value):ソート種別, [定数](html5_reference_Value):運賃種別, condition) | なし | 指定した探索条件に変更します |
 | resetCondition() | なし | 探索条件を初期値に戻します |
 | setConfigure(name, value) |  なし | 環境設定変更を行います |

 * **探索条件設定値**

 | 書式 | 引数 | 説明 |
 | ---- | ---- | ---- |
 | CONDITON_ANSWERCOUNT | 最大20 (デフォルトは5) | 最大回答数 |
 | CONDITON_SORTTYPE | [定数](html5_reference_Value):ソート種別 (デフォルトは駅すぱあと探索順) | ソート種別 |
 | CONDITON_PRICETYPE | [定数](html5_reference_Value):運賃種別 (デフォルトは片道) | 運賃種別 |
 | CONDITON_PLANE | 気軽に利用:light, 普通に利用:normal, 極力利用しない:bit, 利用しない:never (デフォルトはnormal) | 飛行機 |
 | CONDITON_SHINKANSEN | 利用する:normal, 利用しない:never (デフォルトはnormal) | 新幹線 |
 | CONDITON_SHINKANSENNOZOMI | 利用する:normal, 利用しない:never (デフォルトはnormal) | 新幹線のぞみ |
 | CONDITON_SLEEPERTRAIN | 極力利用する:possible, 普通に利用:normal, 利用しない:never (デフォルトはnever) | 寝台列車 |
 | CONDITON_LIMITEDEXPRESS | 利用する:normal, 利用しない:never (デフォルトはnormal) | 有料特急 |
 | CONDITON_HIGHWAYBUS | 気軽に利用light, 普通に利用:normal, 極力利用しない:bit, 利用しない:never (デフォルトはnormal) | 高速バス |
 | CONDITON_CONNECTIONBUS | 気軽に利用:light, 普通に利用:normal, 極力利用しない:bit, 利用しない:never (デフォルトはnormal) | 連絡バス |
 | CONDITON_LOCALBUS | 利用する:normal, 利用しない:never (デフォルトはnormal) | 路線バス |
 | CONDITON_SHIP | 気軽に利用:light, 普通に利用:normal, 極力利用しない:bit, 利用しない:never (デフォルトはnormal) | 船 |
 | CONDITON_LINER | 探索種別が平均待ち時間探索の場合は無効です。利用する:normal, 利用しない:never (デフォルトはnormal) | 有料普通列車 |
 | CONDITON_WALK | 探索種別が平均待ち時間探索の場合にのみ有効です。気にならない:normal, 少し気になる:little, 利用しない:never (デフォルトはnormal) | 駅間徒歩 |
 | CONDITON_MIDNIGHTBUS | 探索種別が平均待ち時間探索の場合は無効です。利用する:normal, 利用しない:never (デフォルトはnever) | 深夜急行バス |
 | CONDITON_SURCHARGEKIND | 自由席:free, 指定席:reserved, グリーン:green (デフォルトはfree) | 特急料金種別希望初期値 |
 | CONDITON_TEIKIKIND | 通勤:bussiness, 学割 (高校):highSchool, 学割:university (デフォルトはbussiness) | 定期種別初期値 |
 | CONDITON_JRSEASONALRATE | 繁忙期・閑散期の季節料金を考慮する:true, 無視する:false (デフォルトはtrue) | JR季節料金 |
 | CONDITON_STUDENTDISCOUNT | 計算する:true, 計算しない:false (デフォルトはfalse) | 学割乗車券 |
 | CONDITON_INCLUDEINSURANCE | 運賃に含む:true, 運賃に含まない:false (デフォルトはtrue) | 航空保険特別料金 |
 | CONDITON_TICKETSYSTEMTYPE | 普通乗車券のみ計算する:normal, ICカード乗車券も計算する:ic (デフォルトはnormal) | 乗車券計算のシステム |
 | CONDITON_PREFERREDTICKETORDER | 乗車券計算のシステムに"ic"を設定した場合のみ有効。 指定なし:none, 普通乗車券を優先する:normal, ＩＣカード乗車券を優先する:ic, 安い乗車券を優先する:cheap (デフォルトはnone) | 優先する乗車券の順序 |
 | CONDITON_NIKUKANTEIKI | 利用 true:利用する false:利用しない（省略可 デフォルトはデフォルト値 false:利用しない） | ２区間定期(だぶるーと,JR２区間定期)の利用 |
 | CONDITON_USEJR | 探索種別が平均待ち時間探索の場合にのみ有効です。気軽に利用light, 普通に利用:normal, 極力利用しない:bit (デフォルトはnormal) | JR路線 |
 | CONDITON_TRANSFER | 探索種別が平均待ち時間探索の場合にのみ有効です。気にならない:normal, 少し気になる:little, 利用しない:never (デフォルトはnormal) | 乗換え |
 | CONDITON_EXPRESSSTARTINGSTATION | 探索種別が平均待ち時間探索の場合にのみ有効です。なるべく利用:possible, 普通に利用:normal (デフォルトはnormal) | 特急始発駅 |
 | CONDITON_WAITAVERAGETIME | 探索種別が平均待ち時間探索の場合にのみ有効です。平均待ち時間を利用する:true, 待ち時間なし:false (デフォルトはtrue) | 出発駅乗車待ち平均時間の利用 |
 | CONDITON_LOCALBUSONLY | 探索種別が平均待ち時間探索の場合にのみ有効です。する:true, しない:false (デフォルトはfalse) | 路線バスのみ探索 |
 | CONDITON_TRANSFERTIME | 探索種別が平均待ち時間探索の場合は無効です。駅すぱあとの既定値:normal, 既定値より少し余裕をみる:moreMargin, 既定値より余裕をみる:mostMargin, 既定値より短い時間にする:lessMargin (デフォルトはnormal) | 乗換え時間 |

 * **環境設定**
 setConfigure関数で指定できる値です。

 | 書式 | 引数 | 説明 |
 | ---- | ---- | ---- |
 | simpleCondition | [定数](html5_reference_Value):探索条件 | 指定した探索条件をチェックボックスで指定できるようにします。<br>なお、複数指定する場合はコロン(:)区切りで記述してください。<br>また、指定できる条件は交通手段のみとなります。 |
 | CONDITON_ANSWERCOUNT | visible:表示/hidden:非表示 | 最大回答数 |
 | CONDITON_SORTTYPE | visible:表示/hidden:非表示 | ソート種別 |
 | CONDITON_PRICETYPE | visible:表示/hidden:非表示 | 運賃種別 |
 | CONDITON_PLANE | visible:表示/hidden:非表示 | 飛行機 |
 | CONDITON_SHINKANSEN | visible:表示/hidden:非表示 | 新幹線 |
 | CONDITON_SHINKANSENNOZOMI | visible:表示/hidden:非表示 | 新幹線のぞみ |
 | CONDITON_SLEEPERTRAIN | visible:表示/hidden:非表示 | 寝台列車 |
 | CONDITON_LIMITEDEXPRESS | visible:表示/hidden:非表示 | 有料特急 |
 | CONDITON_HIGHWAYBUS | visible:表示/hidden:非表示 | 高速バス |
 | CONDITON_CONNECTIONBUS | visible:表示/hidden:非表示 | 連絡バス |
 | CONDITON_LOCALBUS | visible:表示/hidden:非表示 | 路線バス |
 | CONDITON_SHIP | visible:表示/hidden:非表示 | 船 |
 | CONDITON_LINER | visible:表示/hidden:非表示 | 有料普通列車 |
 | CONDITON_WALK | visible:表示/hidden:非表示 | 駅間徒歩 |
 | CONDITON_MIDNIGHTBUS | visible:表示/hidden:非表示 | 深夜急行バス |
 | CONDITON_SURCHARGEKIND | visible:表示/hidden:非表示 | 特急料金種別希望初期値 |
 | CONDITON_TEIKIKIND | visible:表示/hidden:非表示 | 定期種別初期値 |
 | CONDITON_JRSEASONALRATE | visible:表示/hidden:非表示 | JR季節料金 |
 | CONDITON_STUDENTDISCOUNT | visible:表示/hidden:非表示 | 学割乗車券 |
 | CONDITON_INCLUDEINSURANCE | visible:表示/hidden:非表示 | 航空保険特別料金 |
 | CONDITON_TICKETSYSTEMTYPE | visible:表示/hidden:非表示 | 乗車券計算のシステム |
 | CONDITON_PREFERREDTICKETORDER | visible:表示/hidden:非表示 | 優先する乗車券の順序 |
 | CONDITON_NIKUKANTEIKI | visible:表示/hidden:非表示 | ２区間定期(だぶるーと,JR２区間定期)の利用 |
 | CONDITON_USEJR | visible:表示/hidden:非表示 | JR路線 |
 | CONDITON_TRANSFER | visible:表示/hidden:非表示 | 乗換え |
 | CONDITON_EXPRESSSTARTINGSTATION | visible:表示/hidden:非表示 | 特急始発駅 |
 | CONDITON_WAITAVERAGETIME | visible:表示/hidden:非表示 | 出発駅乗車待ち平均時間の利用 |
 | CONDITON_LOCALBUSONLY | visible:表示/hidden:非表示 | 路線バスのみ探索 |
 | CONDITON_TRANSFERTIME | visible:表示/hidden:非表示 | 乗換え時間 |

## 全パーツ共通の環境設定

 * **環境設定**
 setConfigure関数で指定できる値です。

 | パラメータ名 | 引数 | 説明 |
 | ------------ | ---- | ---- |
 | apiURL | 文字列(URL) | APIのURLを指定します |
 | agent | [定数](html5_reference_Value):端末種別 | 指定した端末種別向けのデザインに変更します ※端末種別の指定は指定した端末以外を制限するものではありません。 |
 | ssl | true:https通信/false:http通信 | SSL暗号化通信のオンオフを切り替えます 例: `setConfigure("ssl": true)` |
 | keycode | アクセスキー | アクセスキーを、URL埋め込みではなくメソッド経由で指定します |
