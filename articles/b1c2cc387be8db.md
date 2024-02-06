---
title: "[AWS|GoogleWorkspace]メール認証規制強化への対応(SPF, DKIM, DMARC)"
emoji: "🕌"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["aws", "googleworkspace"]
published: true
publication_name: "techtrain_blog"
---

# 前提

1. Google Workspaceでメールアドレスのドメインを取得している
2. 同ドメインを利用してシステムからAWS SESでメールを送信している

# 何を見るのか？

対応状況については次のツールあたりを見てみると良いでしょう

https://www.skysnag.com

対応がなされていないと次のような表示を出してくれます。


## 実際に送信するメールより確認を行う

上記ツールは無料で使えるもののちゃんとソースレベルで確認しておくことをお勧めしておきます。

## 1. 送信したメールの「メッセージのソースを表示」をクリック

スクショ１
スクショ２

## 2. PASSという表示があるかを確認

スクショ3

SPF, DKIMで「PASS」という文字があればOKです

## 3. DMARCの設定を確認

スクショ4
DMARCは設定されていない場合、そもそも表示がないため、注意が必要です。


## どう対応するのか？



# 注意すべきこと

1. SendGridなどを利用してシステム的なメール配信をしている場合は、別ドメインからの送信などが絡んでくるため、また別途設定が必要となる

# 参考

https://powerdmarc.com/ja/what-is-dmarc-quarantine-policy/
https://docs.aws.amazon.com/ja_jp/ses/latest/dg/send-email-authentication-dmarc.html
https://miraitranslate-tech.hatenablog.jp/entry/aws-ses-sender-domain-authentication
https://sendgrid.kke.co.jp/blog/?p=17031o
https://www.m3tech.blog/entry/2023/12/26/083000
https://www.m3tech.blog/entry/2023/10/24/110000