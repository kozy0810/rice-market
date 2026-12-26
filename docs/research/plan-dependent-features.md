# プラン依存の機能について（重要な注意）

## 開発ストアの表示はプランの利用可否を保証しない

オンラインストアの各種設定に「**Restrict access to B2B customers only**」というトグルが存在することを確認した。説明文は「B2B customers will need to log in and verify their account to access your store」。B2B の Company / Company location は組織単位で顧客を束ねる仕組みであり、派遣元組織との対応は構造的に良い。

ただしこれは追求しない方がよい。

- Shopify のドキュメントは B2B を「plans that support B2B capabilities」と記述しており、プランによって使えるかが決まる
- この開発ストアは `plan.shopifyPlus: false` であるにもかかわらずトグルが表示されている
- B2B は従来 Shopify Plus 限定の機能であり、Plus の価格帯は本プロジェクトの「コストを可能な限り低く抑える」という前提と相容れない

**開発ストアではプラン依存の機能が使えるかどうかを判定できない。** 開発ストアは機能をシミュレートして表示するため、トグルが存在することは実際の Basic プランで使える証拠にはならない。

この注意は B2B に限らない。プランによって可否が変わるもの（例: リアルタイム配送料は Advanced以上）については、開発ストアでの表示を根拠にしてはいけない。公式の料金ページやドキュメントで確認する必要がある。

## カスタムアプリの Shopify Functions は Plus 限定（2026-12-26 確認）

**この注意が現実の被害として現れた最初の例。** 購入ゲートに使っている Cart and Checkout Validation Function は、カスタムアプリに含まれる限り Shopify Plus でしか動かない。開発ストアでは動作することを実証済みだったが、それは開発ストアが Plus 相当だったからにすぎない。

詳細と出典は [cart-validation-function.md](./cart-validation-function.md) の「プラン制限（2026-12-26 確認）」を参照。

## Basicプランでの可否一覧（2026-12-27 全件を公式ドキュメントで再確認）

購入ゲートの誤判定を受けて、プラン依存の可能性がある項目を公式ドキュメントで洗い直した。**制限の軸は「誰が持ち込む機能か」の1本。**

| 対象 | Basic で | 根拠 |
|---|---|---|
| **カスタムアプリの Shopify Functions** | **使えない（Plus のみ）** | https://shopify.dev/docs/api/functions の「API availability」。全API版のページ冒頭に同じ注意書き |
| App Store 公開アプリの Shopify Functions | 使える | 同上 |
| カスタムアプリ自体 | 使える | https://help.shopify.com/en/manual/apps/app-types/custom-apps 。プラン要件の記述なし |
| 保護された顧客データ Level 2 | 使える | プラン依存なのは「ストアの管理画面で作成した」カスタムアプリのみ。本アプリは Dev Dashboard 作成のため非該当（[app-proxy-signup.md](./app-proxy-signup.md) の表、および https://shopify.dev/docs/apps/launch/protected-customer-data ） |
| Shopify Flow（組み込みアクション） | 使える | https://help.shopify.com/en/manual/shopify-flow 「Shopify Flow is a free app available on the Basic, Grow, Advanced, and Plus plans.」 |
| Flow の Send HTTP Request | **使えない（Grow 以上）** | 同上。本プロジェクトでは未使用 |
| Flow の「カスタムパートナーアプリが作ったタスク」 | **使えない（Plus のみ）** | 同上。本プロジェクトでは未使用 |
| Customer Account UI Extension | 制限の記述なし | https://shopify.dev/docs/api/customer-account-ui-extensions/latest に Requirements・Availability いずれも無し |
| App Home UI Extension | 制限の記述なし | https://shopify.dev/docs/api/app-home-ui-extension/latest 。ただし**カスタム配布専用**（プランではなく配布方法の制約） |
| App Proxy | 制限の記述なし | — |
| 同時利用言語 20 まで | 使える | 下記 |

### 「記述なし」をどう扱うか

下2つ（UI Extension 系）は**制限が書かれていないことを根拠にしている**。購入ゲートで同じ論法を使って間違えたので、扱いに注意が要る。

ただし今回の再確認で、**Shopify は制限があるときは明示的に書く**ことが複数例で確認できた（Functions の全ページバナー、Pickup Point API の Requirements、Payment Customization の "Plan and geographical restrictions apply"、Flow の Send HTTP Request、Level 2 PII）。前回の誤りは「バナーがあるのに見落とした」ことであり、今回は「バナーが置かれる場所を確認して無かった」。

**それでも証明ではない。** Basic 相当のストアを用意できない以上、これ以上は詰められない。移管後にクライアントが Basic を選んだ時点で実地確認すること。

## Basic の同時利用言語数は20言語（確認済み）

Shopify ヘルプセンターの記述。

> You can sell in up to 20 languages from a single Shopify store on the Basic, Grow, Shopify, or Advanced plan, and in up to 30 languages on the Shopify Plus plan and Shopify Enterprise Commerce plan

出典: https://help.shopify.com/en/manual/international/localization-and-translation

必要な4言語（日本語・英語・ベトナム語・中国語）は余裕で収まる。**懸念事項から外してよい。** チェックアウトでの多言語表示の実機確認は [checkout.md](./checkout.md) を参照。

## Shopify Flow は Basic プランで利用可能（この開発ストアでは検証不可）

Flow のプラン依存の詳細と検証状況は [serverless-options.md](./serverless-options.md) を参照。
