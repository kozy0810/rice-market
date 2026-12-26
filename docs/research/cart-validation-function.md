# Cart and Checkout Validation Function（購入ゲート）

## 概要

Shopify Functions の Cart and Checkout Validation Function API は、チェックアウトに進む前にサーバーサイドで条件を評価し、条件を満たさないカートを止める仕組み。Shop Pay、PayPal、Google Pay、Apple Pay などのエクスプレス決済も対象に含まれる。

出典: https://shopify.dev/docs/api/functions/2026-07/cart-and-checkout-validation

確認できた事実:

- 1ストアあたり最大25個のバリデーション関数を有効化できる
- ~~ドキュメント上、プランによる制限の記述は見当たらない（Plus限定とは書かれていない）~~ → **誤り。2026-12-26に訂正。下記「プラン制限（2026-12-26 確認）」を参照**
- ユースケースとして「トークンゲーティング」が明示されている
- Functions の入力オブジェクトには `cart.buyerIdentity.customer.hasAnyTag(tags: "...")` が存在し、**顧客タグを参照できる**

出典（入力オブジェクトの例）: https://shopify.dev/docs/api/functions/2026-07/cart-transform

これが意味すること: App Proxy 上の自作登録フォームで顧客に `org:A` のようなタグを付けておき、バリデーション関数で「所定のタグを持たない顧客のチェックアウトを拒否する」とすれば、限定販売と卒業判定の両方を購入時点で強制できる。卒業処理はタグの付け替えだけで済む。

これはコードを書いてデプロイする作業であり、「納品先にエンジニアが一人もいない」という前提を救うものではない点に注意（[serverless-options.md](./serverless-options.md) 参照）。

## プラン制限（2026-12-26 確認）— 設計を揺るがす制約

**カスタムアプリに含まれる Shopify Functions は、Shopify Plus プランのストアでしか使えない。** 本プロジェクトの購入ゲート（`extensions/org-tag-gate`）はカスタムアプリの Function であり、Basic プランでは動かない。

公式ドキュメントの記述（すべての Function API バージョンのページに共通で掲載されている）:

> **All plans**: Except as noted in individual API pages, stores on any plan can use public apps that are distributed through the Shopify App Store and contain functions.
>
> **Shopify Plus**: Only stores on a Shopify Plus plan can use custom apps that contain Shopify Function APIs.

出典: https://shopify.dev/docs/api/functions （「API availability」節。https://shopify.dev/docs/apps/build/functions の冒頭にも同じ注意書きがある）

### なぜ開発ストアでは動いてしまったのか

開発ストアは Plus 相当の機能セットを持つため、カスタムアプリの Function が動作する。関連する Pickup Point Delivery Option Generator API のページには、開発ストアが例外であることが明示されている。

> Only custom apps installed on either development stores or stores on the Shopify Plus plan have access to the Pickup Point Delivery Option Generator API. Public apps in the Shopify App Store and custom apps built for stores on non-Plus plans don't have access.

出典: https://shopify.dev/docs/apps/build/checkout/delivery-shipping/delivery-methods/generate-pickup-points

つまり、この文書の「実証: 購入ゲートの動作確認」で確認した内容は**開発ストアで動いたという事実に留まり、Basic プランで動く証拠にはならない**。[plan-dependent-features.md](./plan-dependent-features.md) が警告していた罠にそのまま該当する。

### client transfer store でも解決しない

本番の client transfer store は **Advanced 相当**であって Plus ではない。したがって本番ストアでも同じ制限がかかる。

### 影響範囲は購入ゲートのみ（2026-12-26 確認）

カスタムアプリ `apps/shopify-app/` が持つ拡張機能のうち、この制限を受けるのは Function である `org-tag-gate` だけ。

| 拡張機能 | 種別 | プラン制限 |
|---|---|---|
| `extensions/org-tag-gate` | Shopify Function（`cart.validations.generate.run`） | **Plus限定。Basicでは動かない** |
| `extensions/royalty-dashboard` | App Home UI Extension | Functionではない。プラン制限の記述なし |
| `extensions/self-graduation` | Customer Account UI Extension | Functionではない。プラン制限の記述なし |
| 派遣元別の登録URL（App Proxy） | App Proxy | Functionではない。プラン制限の記述なし |

Customer Account UI Extension・App Home UI Extension のドキュメントには、Functions のような Plus 限定の注意書きが掲載されていない（2026-12-26 時点で確認）。したがって**作り直しが必要なのは購入ゲート1点**であり、アプリ全体ではない。

### 失敗の仕方が危険（フェイルオープン）

Basic プランで起きるのは「インストール時にエラーになる」ではなく「**ゲートが単に動かない**」。さらに Cart Validation Function は既定で `blockOnFailure` が false であり、

> If a run fails, for example because of an exception or a timeout, checkout continues without the validation by default. To block checkout when a run fails, set `blockOnFailure` to `true`.

出典: https://shopify.dev/docs/api/functions/2026-10/cart-and-checkout-validation

つまり**ゲートはフェイルオープンする**。未解決のまま本番公開すると、会員でない顧客が購入できてしまい、どこにもエラーが出ない。単なる制約ではなく公開ブロッカーとして扱う。

### 取りうる選択肢（要判断）

**1. Shopify Plus にする — 実質不可**

#11 のとおり**移管時にプランを選ぶのはクライアント側**であり、友人の個人事業規模の米販売に Plus の価格帯を負担してもらうことになる。「コストを可能な限り低く抑える」という前提と相容れない。選択肢として残さない。

**2-a. App Store の既製アプリを入れる — 最有力（2026-12-27 追加）**

自分でアプリを公開しなくても、**すでに審査を通っている公開アプリ**を入れれば済む。公開アプリなら Function のプラン制限を受けないため、Basic でもチェックアウトで止められる。

候補（いずれも一次情報で確認。ただし本プロジェクトでの適合性は未検証）。

| アプリ | 内容 | 料金 |
|---|---|---|
| [Locksmith](https://apps.shopify.com/locksmith) | 顧客タグで閲覧・購入を制限。チェックアウトもブロック。Basic/Grow/Advanced/Plus それぞれに価格があり **Plus 限定ではない** | Basic で ¥1,941/月 |
| [Latch](https://apps.shopify.com/member-lock) | 商品・ページを顧客タグで制限。**全プランに Cart & Checkout Validation を含む** | 要確認 |

**この案なら既存の構成をほぼ維持できる。** カスタムアプリはカスタム配布のまま残せるので、ロイヤリティ画面（App Home UI Extension、カスタム配布専用）も卒業操作も App Proxy も作り直し不要。`org-tag-gate` を外して既製アプリに置き換えるだけで済む。

ただし**月額固定費が発生する**点が、このプロジェクトの「コストを可能な限り低く抑える」「固定費を避ける」方針と衝突する。無料の代替は現時点で見つかっていないため、要件（購入は会員のみ）と固定費のどちらを取るかという事業判断になる。

未検証の点。

- 派遣元ごとのタグ（`org:<コード>`）運用と噛み合うか
- 移管後に友人が課金を引き継げるか
- 日本語対応・サポート体制
- 既存のロイヤリティ画面・卒業操作との共存

**2-b. 自分で App Store の公開アプリとして配布する — 可能だがアプリ分割が必要**

公開アプリ（public distribution）であればプラン制限を受けない。App Store の「限定公開（limited visibility）」にすれば検索・カテゴリに出ないため、1ストア向けでも体裁は保てる。

> Merchants can install both fully visible and limited visibility apps from an app listing page that uses a Shopify App Store URL.

出典: https://shopify.dev/docs/apps/launch/distribution/visibility

ただし次の難点がある。

- **public distribution は "Approval required: Yes"**。限定公開でも App Store の審査を通す必要がある（出典: https://shopify.dev/docs/apps/launch/distribution ）
- **App Home UI Extension はカスタム配布でしか使えない。**
  > Building with App Home UI extensions: You can use only custom distribution.

  出典: 同上。したがって、ロイヤリティ画面（`royalty-dashboard`）と購入ゲートを**同じアプリに同居させられない**。公開アプリ（ゲート用）とカスタムアプリ（ロイヤリティ画面用）の2本立てになる
- 配布方法はあとから変更できない（"You can't change the method after you select it."）。現在のカスタムアプリを公開アプリに切り替えることはできず、新規作成になる
- 納品先にエンジニアがいない前提で、審査を伴う公開アプリを保守し続けることになる

**3. Function を使わない購入ゲートに設計し直す — Basicで確実に動く唯一の案**

サーバーを持たない制約（`AGENTS.md`）の中で組める手段の候補（いずれも未検証・推論）。

- テーマ側で `customer.tags` を見てカート追加・チェックアウト導線を出さない。ただし `/cart/add` の直接POSTや `/checkout` の直打ちは防げないため、抑止力止まり
- Shopify Flow で「注文作成時に `member` タグがなければ自動キャンセル」。事前阻止ではなく事後取り消しになるが、Flow は Basic で使え、既にキャンセル系Flowの実績がある（[unpaid-order-auto-cancel.md](../specs/unpaid-order-auto-cancel.md)）

この2つの併用が現実解と思われるが、**「購入を止める」から「購入後に取り消す」への要件変更**を含むため、事業判断が必要。

この判断が決まるまで、購入ゲートに依存する設計（卒業・転籍のタグ運用を含む）は本番で成立するか未確定。Issue #18・#20（本番へのアプリ投入）はこの判断待ち。

## 実証: 購入ゲートの動作確認

### 構成

| 項目 | 値 |
|---|---|
| アプリ | `rice-market-app`（`client_id: b0dd961ec019c49075a18880a42eb320`） |
| Extension | `extensions/org-tag-gate`（`cart.validations.generate.run`） |
| チェックアウトルール | `member tag gate` / 有効 |

### 実装

入力クエリで顧客タグを読む。

```graphql
query CartValidationsGenerateRunInput {
  cart {
    buyerIdentity {
      customer {
        isMember: hasAnyTag(tags: ["member"])
      }
    }
  }
}
```

`member` タグを持たない場合（未ログインを含む）にエラーを返す。

### 結果: 止まった

ログインしていない状態でカート追加を試みたところ、HTTP 422 と関数が定義したメッセージが返った。

```json
{
  "status": 422,
  "message": "このストアは登録された技能実習生のみ購入できます。派遣元から配布された登録URLをご確認ください。"
}
```

チェックアウト画面に進む前、カート追加の時点で止まっている。

### 確認できたこと

- **Basic相当の開発ストアで Validation Function が動作する。** チェックアウトルールの選択肢に表示され、有効化でき、実際にブロックが効いた
- 顧客タグを条件に使える
- エラーメッセージを日本語で自由に定義できる

### 双方向の実証（関数の実行ログ）

`shopify app logs` で実際の関数実行を記録した。

| 時刻 | buyerIdentity | ブロック |
|---|---|---|
| 11:01:39 | `null` | した |
| 11:01:42 | `null` | した |
| 11:02:35 | `{customer: {isMember: true}}` | しなかった |
| 11:03:02 | `{customer: {isMember: true}}` | しなかった |
| 11:03:04 | `{customer: {isMember: true}}` | しなかった |
| 11:03:10 | `null` | した |

**ゲートは意図どおり両方向で動作している。** `member` タグを持つ顧客はカート追加もチェックアウトも通り、タグを持たない・未ログインの場合は止まる。素通りした実行は1件もない。

## 発見した問題: Buy Now（動的チェックアウトボタン）で buyerIdentity が失われる

ログイン済みの会員であっても、商品ページの **Buy Now ボタンを押した経路では `buyerIdentity` が `null` になる**。その結果、正規の会員が購入を拒否される（上表 11:03:10 の実行がこれに該当。直前 11:03:02/11:03:04 では同じ顧客が `isMember: true` として認識されているため、顧客側の問題ではなく経路の問題）。

安全側に倒れる誤判定（買えるべき人が買えない）であり、買えない人が買えてしまう漏れではない。ただし正規ユーザーの購入を妨げるため、実装時には対処が必要。

### 対処: 動的チェックアウトボタンの非表示（実証済み・有効）

テーマのソース `snippets/buy-buttons.liquid` を確認したところ、次の構造がある。

```liquid
assign show_dynamic_checkout = false
if block.settings.show_dynamic_checkout and gift_card_recipient_feature_active == false
  assign show_dynamic_checkout = true
...
{%- if show_dynamic_checkout -%}
  {{ form | payment_button }}
```

`show_dynamic_checkout` は商品セクションの buy_buttons ブロックのチェックボックス設定であり、`templates/product.json` に保持される。これを `false` にしてテーマに反映したところ、商品ページから **Buy it now ボタンが消えた**（Add to cart のみ残る）。これにより `buyerIdentity` が `null` になる経路が塞がれ、正規会員が誤ってブロックされる問題は解消できる。**テーマエディタのチェックボックス1つで対応可能。** 本番テーマでもこの設定を維持すること。

## 再実証（2026-09-22、Issue #7・構成Bへの移行とアプリ再インストール後）

上記の実証はApp Proxy方式（構成A）時代のもので、その後 構成B への移行に伴うアプリの一時アンインストール・再インストール（`docs/shopify-verification-log.md` 参照）を経ている。チェックアウトルールやテーマの設定がstore側の状態として残っているか、再インストールを経ても壊れていないかを再確認する必要があった。

### 確認内容

1. **チェックアウトルールの生存確認**: 管理画面 設定 > チェックアウト > チェックアウトルール に `member tag gate`（`rice-market-app` 提供）が引き続き表示され、**有効** の状態だった。アプリの再インストールを経ても消えていない
2. **テーマの動的チェックアウトボタン非表示の生存確認**: `themes/storefront`（Dawn ベース、`preview_theme_id=160721141846`）の商品ページ（The Complete Snowboard）で、Add to cart のみが表示され Buy it now は出ない。テーマを丸ごと import し直した後も設定が維持されている
3. **ブロック方向**: ログアウト状態でカート追加 → 「このストアは登録された技能実習生のみ購入できます。派遣元から配布された登録URLをご確認ください。」が表示され、カートに追加されなかった
4. **許可方向**: `member`・`org:test-agency-a` タグを持つ既存の検証用顧客（`koji.19960810+ricetest@gmail.com`）としてサインイン（新 customer accounts のメール認証コード方式）し、同じ商品をカートに追加 → エラーなく追加できた
5. **卒業・転籍操作（タグの付け替え）だけで購入可否が切り替わることの実証**: 同一ログインセッションを維持したまま、Admin APIで顧客の `member` タグだけを外す（`org:test-agency-a` は残す）→ 再ログインなしで同じ商品ページに行くと即座にブロックされた。続けて `member` タグを戻す → 再ログインなしで即座に追加できるようになった。**ログインし直さなくてもタグの付け替えだけで購入可否が切り替わることを確認した。** これはCart Validation Functionが顧客タグをリクエストごとに読んでおり、セッション側でキャッシュしていないことの直接証拠でもある

### 結論

構成Bへの移行・アプリ再インストールを経ても、購入ゲート（チェックアウトルール有効化・動的チェックアウトボタン非表示）は壊れていない。Issue #7 の3つの完了条件（未登録者のブロック／タグ付け替えだけでの切り替え／動的チェックアウトボタン経由での誤ブロック防止）を、いずれもこの再実証で満たした。

## 発見した問題: ストアフロントのログイン受け渡しがブロックされる（2026-10-15）

**未ログインの訪問者がストアフロントからログインしようとすると、この関数のエラーで止まり、ログインを完了できない。** 購入どころかログインができないため、影響は購入ゲートの範囲を超える。

### 症状

ログイン導線をたどると、ストアフロントではなくShopifyのエラーページ（「Something went wrong.」）に着地し、本文にこの関数が返すメッセージがそのまま表示される。

```
What happened?
Cart Error: This store is only available to registered members.
Please check the registration URL provided by your dispatch organization.
```

エラーページの表示は実機で複数回確認している。ユーザーの報告では、このときブラウザのコンソールに 422 (Unprocessable Content) が出ていた（コンソール自体はこちらでは確認していない）。

### 切り分け

ゲート実装（[storefront-login-gate.md](./storefront-login-gate.md)）の検証中に発見したが、**ゲートが原因ではない。** 次の4通りを比較した。

| テーマ | 導線 | 着地URL | 結果 |
|---|---|---|---|
| プレビュー（ゲート有り） | ゲートの「ログインする」 | `/customer_authentication/redirect?locale=ja&region_country=JP` | Cart Error |
| ライブ（ゲート無し） | ヘッダーのアカウントアイコン →「◯◯として続行」（Shopの自動ログイン） | `/customer_authentication/login?sso=silent&return_to=/collections/all` | Cart Error |
| ライブ（ゲート無し） | ヘッダーのアカウントアイコン →「その他のログイン方法」→ メール + 確認コード | — | Cart Error（422） |
| どちらでも | ブラウザのアドレスバーに `/account/login` を直接入力 | `shopify.com/<shop_id>/account` | エラーは出ないが、**ストアフロント側のセッションは張られない**（Liquidの `customer` は空のまま）。ただしこれは**回避策ではない**。このとき既に`shopify.com`側のセッションが存在していたためアカウント画面へ直行しただけで、受け渡しホップ自体を通っていない。セッションを持たない訪問者が同じURLを開けば認証後に同じホップへ進む |

最後の行が重要で、`shopify.com` のアカウント画面にはログイン済みとして入れるのに、ストアフロント側はログアウト扱いのままになる。ストアフロントのセッションを張るのは `/customer_authentication/...` の受け渡しホップであり、そこが上記のエラーで中断されるため、ログイン状態がストアフロントに反映されない。

**原因の確定**: 管理画面 設定 > チェックアウト > チェックアウトルール で `member tag gate` を**一時的に無効化したところ、同じ導線でログインが通った**（通過後、ストアフロントの `customer` も設定され、ゲートが外れることを確認）。確認後はルールを有効に戻した。無効化で解消することから、この関数が原因と確定している。

### メカニズム（実行ログで確定、2026-10-17）

**ログインの受け渡しホップでもカート検証が評価され、その時点では顧客がカートに紐づいていないため `isMember` が偽になり、エラーが返っていた。** 当初は推論だったが、Dev Dashboardの実行ログで入力JSONを確認して確定した（Issue #99）。

修正前（2026-10-15 19:55、ログインが Cart Error で止まっていたときの実行）:

```json
// 入力
{ "cart": { "buyerIdentity": null }, "localization": { "language": { "isoCode": "EN" } } }

// 出力
{ "operations": [ { "validationAdd": { "errors": [
  { "message": "This store is only available to registered members. ...", "target": "$.cart" }
] } } ] }
```

`buyerIdentity` が `null` であること、そして**ストアフロントが日本語でもこのホップは `EN` ロケールで評価されていた**ことが分かる（エラーページが英語で出ていたのはこのため）。この時点の入力クエリは `lines` を要求していなかったため、カートの中身はログに現れていない。

修正後（2026-10-15 20:30、同じ導線でログインが通ったときの実行）:

```json
// 入力
{ "cart": { "lines": [], "buyerIdentity": null }, "localization": { "language": { "isoCode": "JA" } } }

// 出力
{ "operations": [ { "validationAdd": { "errors": [] } } ] }
```

**受け渡しホップで渡るカートは実際に空だった。** 一方、未ログインのカート追加（2026-10-17 09:49）では `"lines": [{ "id": "gid://shopify/CartLine/0" }]`・`buyerIdentity: null` が渡り、従来どおりエラーが返っている。「空カートは素通し、商品が入ったカートはブロック」という切り分けが実データで成立している。

なお2026-09-22の再実証では、同じメール認証コード方式でサインインできた記録がある（上述）。**いつからこの状態になったのかは特定できていない。**

### 対処（実装・検証済み）

関数がエラーを返す条件に「カートに商品が入っていること」を加えた（PR #98）。入力クエリに `cart.lines` を追加し、`lines` が空のときはエラーを返さない。

- ログインの受け渡しホップで渡るカートは空なので、ログインが通る
- 未ログインでのカート追加は、追加後のカートに商品が入るため引き続きブロックされる（購入ゲートとしての機能は維持される）

実機確認: ユーザーが実ブラウザでログアウト → ゲートの「ログインする」→ ログイン完了までを実施し、ゲートが外れることを確認。未ログインのカート追加は422でブロックされ、カートは空のままであることも確認済み。

関数の変更には `shopify app deploy` が必要で、このリポジトリにはデプロイ事故の記録がある（`.claude/skills/shopify-dev-verification/SKILL.md` 参照）。実施前にローカルツリーの拡張機能一覧とDev Dashboardのアクティブバージョンを突き合わせること。

### 実行ログの見かた

**Functionの実行ログは Dev Dashboard の「ログ」画面から読むのが確実。**

```
https://dev.shopify.com/dashboard/<組織ID>/apps/<アプリID>/logs
```

行をクリックすると、呼び出しID・ターゲット・APIバージョン・命令数に加えて、**入力（STDIN）と出力（STDOUT）のJSONが全文表示される**。過去7日分を遡れるため、事後の原因調査にも使える。

CLIの `shopify app logs` は次の2点に注意。

- `--source` の値は `extension` ではなく `extensions.<ハンドル>`（例: `extensions.org-tag-gate`）
- **非対話シェルでは「Waiting for app logs...」を表示した直後にプロセスが終了し、ログを待ち受けない。** リアルタイムで追いたい場合は対話的なターミナルが必要。事後調査ならDev Dashboardのほうが早い
