# WebAPI Document - リファレンス

## 定数

 * **交通種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | TYPE_TRAIN | 列車 |
 | TYPE_PLANE | 飛行機 |
 | TYPE_SHIP | 船 |
 | TYPE_BUS | バス |
 | TYPE_WALK | 徒歩 |
 | TYPE_STRANGE | 特殊 |
 | TYPE_TRAIN_LIMITEDEXPRESS | 有料特急 |
 | TYPE_TRAIN_SHINKANSEN | 新幹線 |
 | TYPE_TRAIN_SLEEPERTRAIN | 寝台列車 |
 | TYPE_TRAIN_LINER | 有料普通列車 |
 | TYPE_BUS_LOCAL | 路線バス |
 | TYPE_BUS_CONNECTION | 連絡バス  |
 | TYPE_BUS_HIGHWAY | 高速バス |
 | TYPE_BUS_MIDNIGHT | 深夜急行バス |

 * **探索種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | SEARCHTYPE_DEPARTURE | 発時刻探索 |
 | SEARCHTYPE_ARRIVAL | 着時刻探索 |
 | SEARCHTYPE_FIRSTTRAIN | 始発探索 |
 | SEARCHTYPE_LASTTRAIN | 終電探索 |
 | SEARCHTYPE_PLAIN | 平均待ち時間探索  |
 | SEARCHTYPE_DIA | ダイヤ探索  |

 * **ソート種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | SORT_EKISPERT | 駅すぱあと探索順 |
 | SORT_PRICE | 料金順 |
 | SORT_TIME | 時間順 |
 | SORT_TEIKI | 定期券の料金順 |
 | SORT_TRANSFER | 乗換回数順 |
 | SORT_CO2 | CO2排出量順 |
 | SORT_TEIKI1 | 1ヶ月定期券の料金順 |
 | SORT_TEIKI3 | 3ヶ月定期券の料金順 |
 | SORT_TEIKI6 | 6ヶ月定期券の料金順 |

 * **運賃種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | PRICE_ONEWAY | 片道 |
 | PRICE_ROUND | 往復 |
 | PRICE_TEIKI | 定期券 |

 * **方向**

 | 識別子 | 説明 |
 | ------ | ---- |
 | DIRECTION_UP | 上り |
 | DIRECTION_DOWN | 下り |
 | DIRECTION_NONE | 設定なし |
 | DIRECTION_BOTH | 両方向で利用可能※ |
 | DIRECTION_DEFINE | 定義された方向のみ利用可能※ |

 ※回数券情報パーツで利用します

 * **定期券種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | TEIKI1 | 1ヵ月 |
 | TEIKI3 | 3ヵ月 |
 | TEIKI6 | 6ヵ月 |

 * **金額種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | TYPE_TEIKI1 | 1ヶ月定期 |
 | TYPE_TEIKI3 | 3ヶ月定期 |
 | TYPE_TEIKI6 | 6ヶ月定期 |
 | TYPE_FARE | 運賃 |

 ※分割計算パーツで利用します

 * **探索条件**

 | 識別子 | 説明 |
 | ------ | ---- |
 | CONDITION_ANSWERCOUNT | 最大回答数 |
 | CONDITION_SORTTYPE | ソート種別 |
 | CONDITION_PRICETYPE | 運賃種別 |
 | CONDITION_PLANE | 飛行機 |
 | CONDITION_SHINKANSEN | 新幹線 |
 | CONDITION_SHINKANSENNOZOMI | 新幹線のぞみ |
 | CONDITION_SLEEPERTRAIN | 寝台列車 |
 | CONDITION_LIMITEDEXPRESS | 有料特急 |
 | CONDITION_HIGHWAYBUS | 高速バス |
 | CONDITION_CONNECTIONBUS | 連絡バス |
 | CONDITION_LOCALBUS | 路線バス |
 | CONDITION_SHIP | 船 |
 | CONDITION_LINER | 有料普通列車 |
 | CONDITION_WALK | 駅間徒歩 |
 | CONDITION_MIDNIGHTBUS | 深夜急行バス |
 | CONDITION_SURCHARGEKIND | 特急料金種別希望初期値 |
 | CONDITION_TEIKIKIND | 定期種別初期値 |
 | CONDITION_JRSEASONALRATE | JR季節料金 |
 | CONDITION_STUDENTDISCOUNT | 学割乗車券 |
 | CONDITION_INCLUDEINSURANCE | 航空保険特別料金 |
 | CONDITION_TICKETSYSTEMTYPE | 乗車券計算のシステム |
 | CONDITION_PREFERREDTICKETORDER | 優先する乗車券の順序 |
 | CONDITION_NIKUKANTEIKI | ２区間定期(だぶるーと,JR２区間定期)の利用 |
 | CONDITION_USEJR | JR路線 |
 | CONDITION_TRANSFER | 乗換え |
 | CONDITION_EXPRESSSTARTINGSTATION | 特急始発駅 |
 | CONDITION_WAITAVERAGETIME | 出発駅乗車待ち平均時間の利用 |
 | CONDITION_LOCALBUSONLY | 路線バスのみ探索 |
 | CONDITION_TRANSFERTIME | 乗換え時間 |

 * **情報種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | TYPE_RAIL | 乗り入れ路線 |
 | TYPE_NEARRAIL | 最寄路線 |
 | TYPE_EXIT | 福祉設備 |
 | TYPE_WELFARE | 出口 |

 * **都道府県コード**

 | 識別子 | 説明 |
 | ------ | ---- |
 | TDFK_HOKKAIDO | 北海道 |
 | TDFK_AOMORI  | 青森県 |
 | TDFK_IWATE  | 岩手県 |
 | TDFK_MIYAGI  | 宮城県 |
 | TDFK_AKITA  | 秋田県 |
 | TDFK_YAMAGATA  | 山形県 |
 | TDFK_FUKUSHIMA  | 福島県 |
 | TDFK_IBARAKI  | 茨城県 |
 | TDFK_TOCHIGI  | 栃木県 |
 | TDFK_GUNMA  | 群馬県 |
 | TDFK_SAITAMA  | 埼玉県 |
 | TDFK_CHIBA  | 千葉県 |
 | TDFK_TOKYO  | 東京都 |
 | TDFK_KANAGAWA  | 神奈川県 |
 | TDFK_NIIGATA  | 新潟県 |
 | TDFK_TOYAMA  | 富山県 |
 | TDFK_ISHIKAWA  | 石川県 |
 | TDFK_FUKUI  | 福井県 |
 | TDFK_YAMANASHI  | 山梨県 |
 | TDFK_NAGANO  | 長野県 |
 | TDFK_GIFU  | 岐阜県 |
 | TDFK_SHIZUOKA  | 静岡県 |
 | TDFK_AICHI  | 愛知県 |
 | TDFK_MIE  | 三重県 |
 | TDFK_SHIGA  | 滋賀県 |
 | TDFK_KYOTO  | 京都府 |
 | TDFK_OSAKA  | 大阪府 |
 | TDFK_HYOGO  | 兵庫県 |
 | TDFK_NARA  | 奈良県 |
 | TDFK_WAKAYAMA  | 和歌山県 |
 | TDFK_TOTTORI  | 鳥取県 |
 | TDFK_SHIMANE  | 島根県 |
 | TDFK_OKAYAMA  | 岡山県 |
 | TDFK_HIROSHIMA  | 広島県 |
 | TDFK_YAMAGUCHI  | 山口県 |
 | TDFK_TOKUSHIMA  | 徳島県 |
 | TDFK_KAGAWA  | 香川県 |
 | TDFK_EHIME  | 愛媛県 |
 | TDFK_KOCHI  | 高知県 |
 | TDFK_FUKUOKA  | 福岡県 |
 | TDFK_SAGA  | 佐賀県 |
 | TDFK_NAGASAKI  | 長崎県 |
 | TDFK_KUMAMOTO  | 熊本県 |
 | TDFK_OITA  | 大分県 |
 | TDFK_MIYAZAKI  | 宮崎県 |
 | TDFK_KAGOSHIMA  | 鹿児島県 |
 | TDFK_OKINAWA  | 沖縄県 |

 * **端末種別**

 | 識別子 | 説明 |
 | ------ | ---- |
 | AGENT_PC | PC向けのデザインに変更します |
 | AGENT_PHONE | スマートフォン向けのデザインに変更します |
 | AGENT_TABLET | タブレット向けのデザインに変更します |
