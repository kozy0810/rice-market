# 開発ストア と client transfer store

## 開発ストアの位置づけ

- 開発ストア自体は無料。組織あたり250ストアまで作成できる
- 本番ストアへの変換はできない
- **クライアントへの移管もできない**。マーチャントに納品する場合は client transfer store という別種のストアを使う
- 実取引は通せない（Bogus Gateway または決済プロバイダのテストモードのみ）
- パスワードページを外せない

出典: https://shopify.dev/docs/apps/build/stores/development-stores

client transfer store には「組織内にある間は custom app と draft app をインストールできない」という制約があり、かつ Advanced相当の機能セットを持つため Basic の制限を再現できない。**したがって技術検証は開発ストアで行うのが正しい。**
出典: https://shopify.dev/docs/apps/build/stores/client-transfer-stores

## client transfer store の作成手順（2026-10-18 実施）

**Partner Dashboard ではなく Dev Dashboard から作成する。**

1. [Dev Dashboard](https://dev.shopify.com/dashboard/) にログインする（このプロジェクトの組織は `kozy` / `231816619`）
2. 左サイドバーの **Stores** を開く
3. **Create store** → **Client transfer store** を選ぶ
4. ストア名を入力する。**これが `myshopify.com` のURLになる**（作成後に1回だけ変更できる。下記「myshopifyドメインは1回だけ変更できる」を参照）
5. ストアの国・地域を選ぶ（JP）
6. 「Are you building a Shopify Plus store for your client?」のチェックボックスが表示される。**チェックしない**（下記）
7. **Create store**

必要なのは Partner アカウントと、組織内でストアを作成・移管する権限。

### ストア作成にはパスキーまたは2段階認証が要る（2026-12-27 判明）

「ストアを作成」を押した時点で `accounts.shopify.com` へリダイレクトされ、**ステップアップ認証**（パスキーまたは2段階認証）を求められる。通常のログインセッションだけでは作成を完了できない。

認証を通さずに放置すると Dev Dashboard 側のセッションも落ち、`A secure sign-in method is required` の画面になる。**フォームに入力した内容は失われるので、認証後に最初から入力し直すことになる。**

同じ制約はCLIにも出る。`shopify store list --organization-id 231816619` は次のエラーで失敗する。

```
GraphQL Error (Code: 401): [TFA] Unauthorized Access. This store requires two-factor authentication.
```

**この認証は人間が手元の端末で行う必要がある。** 自動化ツールやエージェントからは通せない。ストアの作成・削除・CLI認証を伴う作業は、先に人間がブラウザでパスキー認証を済ませてから着手する。

### Shopify Plus のチェックボックス

「No charges apply」と書かれているとおり無料だが、**チェックしない**。

> If you enable Shopify Plus during store creation, the store instead mirrors Plus plan features.

このプロジェクトは Basic プランで始める方針（`docs/human/requirements.md`）。移管時にプランを選ぶのはクライアント側であり（「Your client selects a plan when they receive the transfer.」）、Basic を選んだ時点で Plus/Advanced 専用機能に依存した設定は壊れる。機能を広げる意味がない。

ただし**チェックを外しても Basic 相当にはならない**（デフォルトで Advanced 相当）。Basic 相当のストアを用意する手段は存在せず、プラン依存の可否は公式の料金ページ・ドキュメントで確認するしかない。開発ストアについての同じ注意（[plan-dependent-features.md](./plan-dependent-features.md)）が client transfer store にもそのまま当てはまる。

### ストア名が取得済みだった場合、ランダムサフィックスが付く

希望した `rice-rakuraku-delivery` は取得済みで、実際に作成されたドメインは **`rice-rakuraku-delivery-kvg4gdjj.myshopify.com`** になった。Shopify が自動でサフィックスを付与する。

**訂正（2026-12-27）**: 「取得済みだったからサフィックスが付いた」という解釈は**誤り**だった。下記「サフィックスは作成時に必ず付く」を参照。

## サフィックスは作成時に必ず付く（2026-12-27 実証）

サービス名変更にあわせてストアを作り直した際、未使用のストア名を指定したにもかかわらず**再びサフィックスが付いた**。

| 回 | 入力したストア名 | 実際のドメイン |
|---|---|---|
| 1回目（2026-10-18） | `rice-rakuraku-delivery` | `rice-rakuraku-delivery-kvg4gdjj.myshopify.com` |
| 2回目（2026-12-27） | `patto-okome-delivery` | `patto-okome-delivery-4w0ryf8t.myshopify.com` |
| 3回目（2026-12-27） | `patto-okome-delivery` | `patto-okome-delivery-fagiq8ei.myshopify.com` |

`patto-okome-delivery.myshopify.com` は2回目・3回目の作成の前後いずれでも**未使用のまま**（HTTPで404。実在するストアは `/password` へ302を返す）。空いている名前を指定してもサフィックスが付く。

**3回とも同じ結果になったため、作り直しでサフィックスを避けられないことは確定とみなす。**

**したがって、作り直してもサフィックスのないドメインは得られない。** 「希望の名前が取得済みだったから」ではなく、client transfer store の作成時には常に付与されると考えるべき（client transfer store 以外でも起きるかは未確認。Devストア `rice-market-dev.myshopify.com` にはサフィックスが付いていない一方、`my-dev-store-wz2b8qfq.myshopify.com` には付いている）。

### サフィックスを外す唯一の手段は「1回だけの変更」

公式ドキュメントは client transfer store について明示している。

> After you create the store, you can choose a new `myshopify.com` domain name one time.

出典: https://shopify.dev/docs/apps/build/stores/client-transfer-stores

**client transfer store は「1回だけの変更」の対象になる。** 「Devストアは変更できない」という制限（[下記](#myshopifyドメインは1回だけ変更できる2026-12-27-訂正)）が client transfer store にも及ぶのではという懸念があったが、公式ドキュメントが対象であることを明記しているため問題ない。

つまり、きれいなドメインが欲しい場合の手順は**作り直しではなく、作成後に変更機能を使う**。作り直してもサフィックスが付くだけで解決しない。

### 変更手順（2026-12-27 実機でUI確認済み）

1. 管理画面の **設定 > ドメイン** を開く（`https://admin.shopify.com/store/<ストアのサブドメイン>/settings/domains`）
2. 「新しいmyshopify.comドメインへの変更」カードの **「myshopify.comドメインを変更する」** ボタンを押す
3. ダイアログで新しいサブドメイン名を入力する（`.myshopify.com` の部分は固定で表示される）
4. **「ドメインを追加する」** を押す

ダイアログには次の注意書きが出る。

> 元のmyshopifyドメインは、技術的な設定のために表示されたままになります。カスタムドメインを購入したり、接続したりすることもできます。

### 変更回数は2回（ヘルプセンターの「1回」と食い違う）

ダイアログに **「この更新後、ドメイン変更の残り回数は 1 回になります。」** と表示された。つまり**作成直後の状態で2回分の枠がある**。

ヘルプセンターの記述（"Most stores can choose a new `myshopify.com` domain name only 1 time."）とは食い違う。「Most stores」という限定があるため、client transfer store は例外的に2回なのか、あるいはヘルプセンターの記述が古いのかは不明。**実機の表示を信じるが、1回で使い切る前提で慎重に扱うのが安全。**

## myshopifyドメインは1回だけ変更できる（2026-12-26 訂正）

**当初このファイルと検証ログに「作成後にドメインは変更できない」と書いていたが誤り。** Shopifyヘルプセンターの記述は次のとおり。

> Most stores can choose a new `myshopify.com` domain name only 1 time.
>
> If your store is a dev store, then you can't choose a new `myshopify.com` domain name.
>
> Your original `myshopify.com` domain remains your store's permanent identifier, even after you choose a new `myshopify.com` domain name or set a custom domain as your primary domain.

出典: https://help.shopify.com/en/manual/intro-to-shopify/initial-setup/setup-business-settings

手順は 設定 > ドメイン で、myshopifyドメインの行の鉛筆アイコンから変更する。

押さえておくべき点。

- **変更できるのは1回だけ。** 使い切ると二度と変えられない
- **Devストアは変更できない。** ただし **client transfer store は対象**であることが公式ドキュメントで確認できた（上記「サフィックスを外す唯一の手段は『1回だけの変更』」参照）
- **元のドメインは恒久的な識別子として残る。** `rice-rakuraku-delivery-kvg4gdjj` は変更後も内部的に残り続ける

2026-12-26時点で `patto-okome-delivery.myshopify.com` は未使用（HTTPで叩くと404。実在するストアは `/password` へ302を返す）。

顧客に見せる URL は独自ドメイン前提になる（#112）。

## client transfer store とカスタムアプリのインストールタイミング

配布設定をカスタム配布に設定した後の画面で、次のフォームが表示されることを確認した（詳細は [app-proxy-signup.md](./app-proxy-signup.md)）。

```
Custom distribution
  Store domain   （例: shop1.myshopify.com）
  Generate link
```

カスタムアプリのインストールリンクは**1つのストアドメインに紐づけて生成する**。したがって本番の流れは次になる。

1. client transfer store を作成して構築する
2. 友人へ移管する（この時点で通常のマーチャントストアになる）
3. 移管後のストアドメインに対してカスタムインストールリンクを生成する
4. そのリンクからアプリをインストールする

ドキュメントの「組織内にある間は custom app と draft app をインストールできない」という制約は**移管前にのみかかる**。移管後にインストールする前提であれば問題にならない。

なお、この順序は「アプリを先に作ってからストアを作る」ことができないことを意味する。**本番アプリのインストールリンク生成は本番ストアが存在してからになる。**
