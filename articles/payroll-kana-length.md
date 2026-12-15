---
title: "振込先の「ヤマダ」って何文字ですか？"
emoji: "🏦"
type: "tech"
topics: ["バリデーション", "HTML", "文字コード", "給与計算"]
published: false
---

「ヤ」「マ」「ダ」で3文字ですよね！

では、給与の振込先を入力するフォームに「30文字まで」と書いて、`maxlength="30"` を付けておけば大丈夫でしょうか？

試しに「ヤマダ」を半角カナにして、1文字ずつ枠に入れてみます。

| 表記 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| ヤマダ | ヤ | マ | ダ | |
| ﾔﾏﾀﾞ | ﾔ | ﾏ | ﾀ | ﾞ |

濁点だけで1枠使ってますね・・・！

[鳥取銀行の法人向け振込サービス](https://faq.tottoribank.co.jp/faq/show/211?category_id=83&site_domain=default)では、濁点の付くカナを2文字と数えます。[三菱UFJ信託銀行の給与振込ファイル](https://www.tr.mufg.jp/houjin/mbd/manual/pdf/manual06.pdf#page=1)にも、受取人名に半角30文字の枠があります。

ちょうど30文字になるように「ア」を27個並べて、最後に「ヤマダ」を付けてみます。

[HTMLの `maxlength`](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Attributes/maxlength)では収まります。ところが振込用に半角カナにすると31文字です。

じゃあ30文字で切っておこう、とやると末尾が `ﾔﾏﾀ` になっちゃいます。名前が変わってますね。

これであれば入力欄の下に「振込用に変換すると31文字です」と出しておきたいなと思ってます。
