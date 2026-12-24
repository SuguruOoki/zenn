---
title: "TechTrain有料化にあたって考えていたこと"
emoji: "💰"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["stripe","laravel","nextjs"]
published: false
publication_name: "techtrain_blog"
---

# 目次

- [目次](#目次)
- [概要](#概要)
  - [今回の記事で書くこと](#今回の記事で書くこと)
  - [今回の記事で書かないこと](#今回の記事で書かないこと)
- [課金のシステム](#課金のシステム)
- [当初に想定していた考慮内容のまとめ](#当初に想定していた考慮内容のまとめ)
- [実装までの道のり](#実装までの道のり)
- [ユーザーの課金までのフロー](#ユーザーの課金までのフロー)
  - [ユーザー登録時の課金](#ユーザー登録時の課金)
  - [既存ユーザーが後から課金する場合](#既存ユーザーが後から課金する場合)
- [サブスクリプション(subscription)のキャンセル](#サブスクリプションsubscriptionのキャンセル)
  - [即時キャンセルではない場合のStripeのWebhookの挙動](#即時キャンセルではない場合のstripeのwebhookの挙動)
- [トライアル期間の設定](#トライアル期間の設定)
    - [前提](#前提)
  - [データとしての前提](#データとしての前提)
- [課金切り替えの想定](#課金切り替えの想定)
- [TechTrainのバックエンドAPIの認可](#techtrainのバックエンドapiの認可)
- [Webhookを受け取る際の注意点](#webhookを受け取る際の注意点)
- [支払いにトラブルがあったとき](#支払いにトラブルがあったとき)
    - [基本フロー](#基本フロー)
    - [トラブルのパターン](#トラブルのパターン)
  - [支払いトラブルから支払いが行われるまでの想定フロー](#支払いトラブルから支払いが行われるまでの想定フロー)
- [支払いリトライ処理](#支払いリトライ処理)
  - [当時の調査内容メモ](#当時の調査内容メモ)
- [返金対応](#返金対応)
- [StripeがWebhook送信時にTechTrainバックエンドのサーバーが落ちている際の復旧の考慮](#stripeがwebhook送信時にtechtrainバックエンドのサーバーが落ちている際の復旧の考慮)
- [参考](#参考)
  - [公式ドキュメント](#公式ドキュメント)
  - [2次情報](#2次情報)


# 概要

2023/06/13より、TechTrainは４年間の無料期間を経てサービスを有料化しました。
今回の有料化にあたって、課金システムを構築するにあたって、どのようなことを考えたのか、どのようなことを実装したのかをまとめていきます。

## 今回の記事で書くこと

1. どういう課金のシステムとするのか
2. 技術的に考慮した内容
3. 運用との兼ね合いで考慮した内容

## 今回の記事で書かないこと

1. なぜ課金を始めたのかとその際の気持ち
2. 具体的な実装コードの例

1については代表の[note](https://note.com/ozamasa0928/n/n3ebc95e76fc2)を読んでいただければと思います。


# 課金のシステム

TechTrainは頑張る人がより報われ、ちゃんとエンジニアとして働けるようにという思想を反映したシステムを構築してきました。
その思想を課金の月額料金にも反映することとし、Rankが上がるほどに料金が下がるように設計しています。
Stripeでも値段が上がる設計とすることはあっても無料とすることはなかなかないのではないかなと思います。

![料金システムを示す図](/images/techtrain-stripe/payment-plans.png)

また、これに加えて法人側の課金、学生団体への提供無料化などもあるため、Stripeを利用した課金を行いながらも
法人料金との兼ね合いによる課金したかどうかのフラグ管理を事細かに行う必要がありました。

法人プランについては次のURLをご確認ください。

https://lp.techbowl.co.jp/
https://education.techtrain.dev/

# 当初に想定していた考慮内容のまとめ

最初に考慮しなくてはならないことをまとめることからスタートしました。
当初書き出したメモが残っていましたので、こちらにおいておきます。

```jsx
1. ユーザー登録時の課金
2. ユーザー登録時の課金トラブル
3. 支払いにトラブルがあった時のフロントエンドとの連携
    1. トラブルのステータスをそのまま素直に返す
    2. 決済の確定がそもそもフロントエンドでやる？らしいのでそもそもバックエンドが考慮不要
    3. webhookをちゃんと受けるようにはしておく
4. 支払いにトラブルがあった時のリトライの設定
    1. SmartRetryデフォルト設定
        1. 画面ぽちぽちで良さそう
    2. 21日間で適切なタイミングで4回
        1. これをCS的に明示的に固定したいのであれば、自前実装となるが、いらんトラブルを招きそうなのでやらない
        2. ビジネスサイドへの事前説明と運用フローの確定
5. トライアル期間と決済実行タイミングの制御
6. TechTrainのバックエンドのサーバーが落ちてる時にWebhookが飛んできた時の対応
7. TechTrainが管理している課金状態とStripeの課金状態に齟齬があった際の検出と対応
8. ユーザーが課金をしていた人に対して後から 法人プラン、アンバサダー無料プランの適用が行われた際の料金キャンセルする
    1. 課金についてはその月までとし、Stripe側の内容をキャンセル。即時キャンセルモードもあるが、それはやらない
    2. Stripe側の内容をキャンセルした際にはキャンセルの詳細に法人課金のためといったメッセを残してキャンセルを行う
9. 二重課金などで返金対応がなされる際の運用フロー
```

上記で出てくる法人課金においては、 会計や事業の利益の都合上、Stripeの利用をしないことに決めたため、Stripeに依存した箇所としない箇所の振り分けのロジックが複雑となることが想定されました。

# 実装までの道のり

実装までのざっくりとしたフローは次の通りです。

1. 課金の正常系のフローに対しての設計を進める
2. 課金の正常系に関わり、異常系の設計を進める
3. 1,2の設計をもとに会計や経理上の問題がないかをビジネスサイドと連携し精査する
4. 3の精査で問題がなければ、正常系の実装を先に進める
5. 正常系やフローに違和感がないかQAしてもらっている間に異常系の実装を進める
6. サーバーなどが落ちていた場合のリカバリコマンドの実装を進める
7. トラブルまで含めてできるだけ再現し、QAを行う

上記の中でトラブルができるだけ少なくなるようにリリースの際の手順も固めていっています。

# ユーザーの課金までのフロー

課金の実装にあたり、ひとまず必要なのはユーザーが課金する際のフローです。そのためにまずはフローを細かめに洗い出していました。

料金システムを見ていただければ分かる通り、Rankが確定しないことには料金が確定しないということになります。最初から1とはせず、ユーザー登録時には1としておき、ユーザーがRankを確定させることで料金が確定するという仕組みを作りました。これにより、今まで努力してきたことを無駄にせずにより自分の努力を反映した状態で使い始められるようになっています。

## ユーザー登録時の課金

課金が始まってから登録してきた場合のユーザーがどのように課金まで進むのか？をシーケンス図に洗い出したものです。ここまで細かく書くのは書き過ぎでは？とも感じていますが、できるだけ詳細に書いて他のエンジニアからレビューをもらうことで、自分の考慮漏れをできるだけなくすことを目的としています。

```mermaid
sequenceDiagram
    autonumber
    actor ユーザー
    participant backend_register_form as ユーザー情報登録フォーム
    participant skill_diagnosis_form as Rank確定用のDeveloperQuestion
		participant plan_index as プラン一覧
    participant form as 課金フォーム
    participant backend as TechTrainバックエンド
    participant stripe as Stripe
    ユーザー->>backend_register_form: 登録情報を記入
    backend_register_form->>backend: ユーザーの登録情報を送信
    backend->>backend: ユーザーの登録情報を保存
    backend->>stripe: ユーザーの登録情報をもとにCustomerの生成情報を送信
    stripe->>backend: Customerで生成した情報を返す
    backend->>backend: Stripeの情報を一部保存する
    backend->>ユーザー: 登録された情報をBearerToken込みで返す
    Note left of form: ここでログイン済み状態とする
    ユーザー->>skill_diagnosis_form: Rank確定のための質問の回答を送信
    backend->>backend: Rankをロジックにしたがって確定させる
    backend->>ユーザー: 確定させたRankを込みとしたユーザーの情報を返す
    Note left of skill_diagnosis_form: ここでRankが確定することにより、料金が確定する
    ユーザー->>plan_index: ユーザー自身に当てはまるプラン一覧を取得する
		plan_index->>backend: ユーザー自身に当てはまるプラン一覧を取得する
    backend->>plan_index: ユーザーに当てはまるプランを返す
		plan_index->>ユーザー: ユーザーに当てはまるプランを返す
    ユーザー->>form: 課金のための情報を送信
    Note left of form: 課金フォーム
    form->>backend: stripeに送信するための内容を送信
    Note left of backend: stripeの仕組みを使って暗号化する？
    backend->>backend: 課金のための情報が全て揃ってるかをチェックする
    backend->>stripe: 課金のための情報を送信
    stripe->>backend: 課金のための情報のレスポンス
    stripe->>stripe: カードなどのオーソリをとる
		alt カード支払いOK
        stripe->>backend: 支払い完了したステータス込みのsubscriptionをレスポンス
    else requires_action
        stripe->>backend: アクションが必要である旨を返す
    end
    backend->>form: 課金が完了したらすぐに完了した旨をレスポンス
		form->>ユーザー: レスポンスでやるべき内容(支払い後のアクション or 支払いに必要なアクション)を見る
    stripe->>ユーザー: 課金完了のメール
    Note left of stripe: stripeからのメールをなくしてTechTrainバックエンドからのみやることは可能？
    backend->>ユーザー: 課金完了連絡
```

## 既存ユーザーが後から課金する場合

こちらは、課金が始まる前に登録していた場合のユーザーがどのように課金まで進むのか？をシーケンス図に洗い出したものです。一度別々に書き出すことで、そもそも課金開始後のユーザー登録時のユーザー課金フローと課金開始前に登録していたユーザーのフローを統一した方が良いのか？などをPdMと相談しながら進めるのに役立ったかなと思います。

```mermaid
sequenceDiagram
    autonumber
    actor ユーザー
		participant plan_index as プラン一覧
    participant form as 課金フォーム
    participant backend as TechTrainバックエンド
    participant stripe as Stripe
    Note left of ユーザー: すでにログイン済み状態とする
    backend->>ユーザー: 確定させたRankを込みとしたユーザーの情報を返す
    ユーザー->>plan_index: 課金プラン一覧のURLに遷移。リダイレクトまではしないが、わかりやすいようにデザインを設計してもらう。
    plan_index->>backend: 課金プラン一覧をAPIに対して要求
		backend->>backend: 必要なプロフィール情報が埋まっているかをチェックし、埋まっていなければ、エラーを返すように処理
		alt 必要なプロフィールが埋まっている
        alt StripeのCustomerが作成されていない
            backend->>stripe: StripeにCustomerを作成するための情報を送信する
            stripe->>backend: StripeのCustomerの情報をレスポンスする
            backend->>backend: Stripeから受け取った情報の一部を保存する
        end
        backend->>plan_index: ランクと学生かどうか、銀行振込かどうかなどを含めたプラン一覧を返す
    else 必要なプロフィールが埋まっていない
        backend->>plan_index: プロフィールを埋めるようにエラーメッセージをレスポンス
    end
    backend->>plan_index: Rankと学生かどうかなどに基づいたプラン一覧を返す
    ユーザー->>form: 課金のための情報を送信
    Note left of form: 課金フォーム
    form->>backend: stripeに送信するための内容を送信
    backend->>stripe: 課金のための情報を送信
    backend->>backend: 課金のための情報が全て揃ってるかをチェックする
    stripe->>backend: 課金のための情報のレスポンス
    stripe->>stripe: カードなどのオーソリをとる
		alt カード支払いOK
        stripe->>backend: 支払い完了したステータス込みのsubscriptionをレスポンス
    else requires_action
        stripe->>backend: アクションが必要である旨を返す
    end
    backend->>form: 課金が完了したらすぐに完了した旨をレスポンス
		form->>ユーザー: レスポンスでやるべき内容(支払い後のアクション or 支払いに必要なアクション)を見る
    stripe->>ユーザー: 課金完了のメール
    Note left of stripe: stripeからのメールをなくしてTechTrainバックエンドからのみやることは可能？
    backend->>ユーザー: 課金完了連絡
```

# サブスクリプション(subscription)のキャンセル

キャンセルした際には、Stripeでは次の２つが手段として利用できます。

1. 即時にキャンセル実行
2. Subscriptionの次の支払いが来たタイミングでキャンセルを実行

TechTrainの月額課金においては、2を採用しています。ただこの際のStripeのSubscriptionのWebhookの挙動が厄介です。

## 即時キャンセルではない場合のStripeのWebhookの挙動

1. 即時キャンセルではないキャンセルが実行されると、StripeのWebhookでcustomer.subscription.updatedイベントが送信されてくる
2. キャンセル予定日に同じSubscriptionの情報に対して、実際にキャンセルが実行され、StripeのWebhookでcustomer.subscription.deletedイベントが送信されてくる


となります。1には、キャンセル予定日が含まれているため、キャンセル予定日を保存しておき、ユーザーへの表示を行うなどに利用する、2の際に実際の課金していない状態に修正するなどの処理を行う、といった２段階の処理を行う必要があります。手法としては、1だけ受けてキャンセル処理は実際のバックエンドから送信するという方法もありますが、実際のキャンセルされるべき時にキャンセルされないといったリスクを考えると、2段階の処理を行うほうが安全だと考え、そのように実装しています。


# トライアル期間の設定

### 前提

1. 社会人と学生で無償期間を分けて提供したい
2. 1アカウントに対してトライアルは1度のみ

このほかに課金があるのであれば本来割引系の設定もあるべきではあります。
しかしながら、TechTrainの課金においては、他の考慮である程度緩和できているため、現状は考慮していません。

## データとしての前提

1. StripeのCustomerは作成されていること
2. Subscriptionの作成タイミングは、決済の直前であること
    1. 実際は作成してから時間が経つ場合もあるとは思うが、わかりやすさのためにこちらを想定

```mermaid
sequenceDiagram
    autonumber
    actor ユーザー
    participant form as 問い合わせフォーム
    participant stripe as Stripeダッシュボード画面
    Note left of ユーザー: すでにログイン済み状態とする
    ユーザー->>ユーザー: 返金対応をやらねばいけないような事案の発生と確認
    ユーザー->>form: 返金対応などの問い合わせ
    actor admin as 運営(CS)
    form->>admin: Slack通知などで運営が状態を確認
    admin->>stripe: 状態を確認し、返金対応
    stripe->>ユーザー: 返金された旨がユーザーに対して通知される
```

# 課金切り替えの想定

実は、法人側が課金をしていたら、個人が課金をすることはないという想定となっています。
そのため、個人で課金していたユーザーが支払いをしている法人に所属することになった場合、法人側で課金をすることになります。
個人側は、課金を取りやめる必要があります。自社の管理画面でそのハンドリングをするための仕組みを構築し、StripeのAPIを叩くことで、課金を取りやめるようにしています。
また、法人側の課金がある際には、ユーザーの画面で課金のための画面に遷移できないように動線を調整しています。


# TechTrainのバックエンドAPIの認可

1. 課金しないと使えない機能
2. 課金しなくても使える機能

上記のパターンをAPIと画面を振り分けて考える必要があります。
事業の詳細にあたり、明かせない部分はありますが、基本的には課金しないと使えない機能を制限しています。
実装などの都合上、APIによっては移行期間を挟み後方互換性を考慮して進めています。

# Webhookを受け取る際の注意点

Stripeのwebhookについては同じリクエストの多重送信の可能性があるため、その際の対応は必須となります。
TechTrainのバックエンドにおいては、Webhookを受けて必要な処理が終わったイベントをRDBに保存し、そのイベントがすでに実行済みなら処理を実行しないようにしています。

また、Secretの認証についても考慮に加えています。
お金に関わる実装ですので、この記事を見た方にはできるだけ厳しく持っておくことを推しておきたいです。

[Take webhooks live](https://stripe.com/docs/webhooks/go-live)

# 支払いにトラブルがあったとき

正常系の設計が終わったら次は異常系について考える必要がありました。
課金フローの概要書き出し→トラブルのパターンの具体の書き出し→トラブルパターンごとの対処方法の書き出しと進めていきました。

### 基本フロー

1. 支払いトラブル発生
2. 裏で支払いのリトライを実行
3. ユーザーにはトラブル理由を開示する

### トラブルのパターン

- Subscriptionの作成後
    - 課金後にstatusがトラブルがある
- PaymentIntentを直接作成後
    - 作成後
        - PaymentMethodがある場合
            - 支払いトラブルがある
        - PaymentMethodがない場合
            - 登録フォームへ
            - CustomerPortalのURLを返すでも良い気がする？

## 支払いトラブルから支払いが行われるまでの想定フロー

ユーザーが支払い失敗などの際に能動的に支払いを行う際に個別にUIを用意することも考えたのですが、考慮事項が多かったこと、表示の考慮を考えると辛かったことなどから一旦 StripeのCustomer Portalを利用することにしました。想定フローは次の通りです。

```mermaid
sequenceDiagram
    autonumber
    actor ユーザー
    participant form as CustomerPortal
    participant backend as TechTrainバックエンド
    participant stripe as Stripe
    Note left of ユーザー: すでにログイン済み状態とする
    ユーザー->>form: 課金の状態を見に行く
    form->>backend: 現状の支払い状態などを取得しにいく
    backend->>stripe: CustomerPortalのURLを発行リクエストをかける
    stripe->>backend: 支払い状態を含むCustomerPortalのURLを返す
    backend->>form: 支払いの状態を返す
    form->>ユーザー: ユーザーが支払い状態を含めたユーザー自身の情報を見る
    backend->>backend: リトライを裏で21日間で４回実施(機械学習での最適化があるため、リトライ日時の詳細は支払いによる)
```

# 支払いリトライ処理

支払いのリトライについての一般論の調査を行い、その後にStripeのリトライについての調査を行いました。
結論としては次のように判断しました。

- 一般論
    - 一般的には、支払いのリトライは3回ほど行われる
    - 3回リトライしても支払いが成功しない場合は、支払いが完全に失敗したとみなされる
    - リトライ中は支払いステータスを保留用のステータスを用意しているところが多い
- Stripe
  - SmartRetryという支払い確率が上がるようにリトライ時期を調整してくれる機能がある
  - 幾らかリトライ時期を設定で調整することができる
  - バックエンド側でリトライを行うことも可能だが、Stripe側でリトライを行うことを推奨している

上記より、Stripe側でリトライを行うことを採用することとしました。

## 当時の調査内容メモ

1. Stripe側でリトライを一定期間で3回かける
    1. 一般的なリトライの期間についての調査 - Zendeskの例
        1. [https://jpayment.zendesk.com/hc/ja/articles/201513437-自動課金のリトライ機能について](https://jpayment.zendesk.com/hc/ja/articles/201513437-%E8%87%AA%E5%8B%95%E8%AA%B2%E9%87%91%E3%81%AE%E3%83%AA%E3%83%88%E3%83%A9%E3%82%A4%E6%A9%9F%E8%83%BD%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
            1. 1ヶ月ずつの支払い
                1. 翌日にリトライ
            2. 1ヶ月以上
                1. 7日後にリトライ
            3. Stripe側に頼るとここまで細かくはできない
                1. やるのだったら実装だが面倒。やりたくないのでやらない。
    2. Stripeリトライの機構について
        1. https://stripe.com/docs/billing/revenue-recovery/smart-retries?locale=ja-JP
        2. SmartRetry機能がある。元から設定できる
            1. ただし、かっちり日にちを決めて運用も可能ではあるため、どちらでも決めるのみ。
        3. **設定できる項目**
            1. 何回までやるのか
            2. 何日間リトライを有効にするのか
        4. 口座引き落としの場合は有効にできないが、今回その支払い方法は対応外であるため、問題なし
        5. **デフォルトの設定では、Stripe は最大で 21 日間に最大 4 回リトライ**
        6. subscription作成時にリトライを有効にする設定を行う
        7. Dashboardから作成したSubscriptionはデフォルトでリトライがtrue
        8. リトライのポリシーについては、後から上書き更新することができるため、一旦デフォルト運用でも問題なさそう
        9. 必ず有効にだけはしておいたほうが良い
2. それでも支払いに失敗する時はCancel扱いとする

# 返金対応

ユーザーが返金依頼などを行う際には、問い合わせをベースに行われることを想定してフローを構築しています。
お金に関わる部分であるため、すぐに気づいてユーザーの方々が不安に思う時間をできるだけ短くなるように通知で気づきやすくした上で、返金のやり方をStripeを取り扱うビジネスサイドに事前にやり方を動画で共有し、スムーズな運用フローを設計しています。

```mermaid
sequenceDiagram
    autonumber
    actor ユーザー

    participant form as 問い合わせフォーム
    participant stripe as Stripeダッシュボード画面
    Note left of ユーザー: すでにログイン済み状態とする
    ユーザー->>ユーザー: 返金対応をやらねばいけないような事案の発生と確認
    ユーザー->>form: 返金対応などの問い合わせ
    actor admin as 運営(CS)
    form->>admin: Slack通知などで運営が状態を確認
    admin->>stripe: 状態を確認し、返金対応
    stripe->>ユーザー: 返金された旨がユーザーに対して通知される
```

# StripeがWebhook送信時にTechTrainバックエンドのサーバーが落ちている際の復旧の考慮

[Best practices for using webhooks](https://stripe.com/docs/webhooks/best-practices#retry-logic)

```mermaid
sequenceDiagram
    autonumber
    participant stripe as Stripeのwebhook
    participant backend as TechTrainバックエンドAPI
    backend->>backend: バックエンドサーバーが落ちた
		stripe->>backend: １度目のwebhookにおける送信に失敗
		alt stripe->backendの１度目の通信に失敗した後再送信
	      loop 成功しない場合は、成功するまで時間をおいて3回再送信
		      stripe->>backend: webhookによる情報の再送信
	      end
	  else 成功
			stripe->>backend: webhookによる情報の再送信
      backend->>backend: stripeに関わる情報を更新
			backend->>stripe: 200系のレスポンスを返す
			stripe->>stripe: 送信が成功したものとしてリトライ処理を中止
	  end
    Note right of stripe: 本番環境-最長3日間、再施行ダッシュボードで、次回の再試行を表示
    Note right of stripe: テスト環境-数時間かけて3回再試行
    Note right of stripe: リトライが切れてもダッシュボードからwebhookをダッシュボード　Or　APIから再試行可能
```

次のあたりのステータスを見て、リトライ対象かを判断します。

| 保留中の WEBHOOK ステータス | 説明 |
| --- | --- |
| (Unable to connect) ERR | 宛先サーバーへの接続を確立できません。 |
| (302) ERR (またはその他の 3XX ステータス) | 宛先サーバーが別の場所へのリクエストのリダイレクトを試行しました。Webhook リクエストへのリダイレクト応答は失敗と見なされます。 |
| (400) ERR (またはその他の 4XX ステータス) | 宛先サーバーがリクエストを処理できないか、処理しません。これは、サーバーがエラーを検出した場合 (400)、宛先 URL にアクセス制限が設定されている場合 (401、403)、または宛先 URL が存在しない (404) 場合に発生することがあります。 |
| (500) ERR (またはその他の 5XX ステータス) | リクエストの処理中に、宛先サーバーでエラーが発生しました。 |
| (TLS error) ERR | 宛先サーバーへの安全な接続を確立できませんでした。これらのエラーは通常、宛先サーバーの証明書チェーン内の SSL/TLS 証明書または中間証明書の問題が原因で発生します。このエラーの原因となった可能性がある問題を特定するには、https://www.ssllabs.com/ssltest/を実行してください。 |
| (Timed out) ERR | 宛先サーバーで Webhook リクエストに応答するのに時間がかかりすぎました。Webhook 処理コードでhttps://stripe.com/docs/webhooks#acknowledge-events-immediatelyようにしてください。 |

このあとのデータの整合性チェック用のコマンドを用意しておいた方が良さそうです。
定期バッチにする必要はありませんが、トラブルがあった際に実行して、確認できる状態にしています。

# 最後に

今回は主に課金の際にどういう設計や考え方で進めたのかについて共有させてもらいました。有料化したものの `Coding Stoic!`な事業が作れるエンジニアが増えるよう、事業を進めていきます！

今後ともTechTrainをよろしくお願いします！

# 参考

## 公式ドキュメント

[Upgrade and downgrade subscriptions](https://stripe.com/docs/billing/subscriptions/upgrade-downgrade)

公式ドキュメントもかなり親切に書かれており、たくさん参考にさせていただきました。

## 2次情報

次のブログにもすごくお世話になりました。

[Stripe定期課金のライフサイクル - Innovator Japan Engineers’ Blog](https://tech.innovator.jp.net/entry/stripe-subscription-billing-lifecycle-event)
[新規事業の決済機能としてStripeを導入する上で考えたこと全て - Timee Product Team Blog](https://tech.timee.co.jp/entry/2020/12/10/131108#決済の全体像)
[Stripe定期課金のライフサイクル - Innovator Japan Engineers’ Blog](https://tech.innovator.jp.net/entry/stripe-subscription-billing-lifecycle-event)
[webサービスに組み込めそうなStripe決済の実装方法の種類まとめ - Qiita](https://qiita.com/moyashidaisuke/items/8474899fc9b6a84f169f)
[stripe を使った決済機能の実装方法を学ぶ前に知っとくといい全体感](https://blog.ojisan.io/how-to-stripe/)
[オンライン決済Stripe(ストライプ)を導入するための組み込み方法の基礎 | アールエフェクト](https://reffect.co.jp/html/stripe)