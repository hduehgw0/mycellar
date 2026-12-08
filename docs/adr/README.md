# MyCellar 意思決定記録（ADR）

ADR（Architecture Decision Record）は、「なぜその選択をしたか」を残す記録。目的は 2 つ：将来の自分が経緯を追えること、面接で「なぜ？」に答えられること。

## 読み方

- **記録は当時の判断であって、現在の前提ではない。** 要件と噛み合わないと感じたら、記録に合わせて要件を削らず、記録の側を疑い、開発者に提示する
- 決定が変わったら書き換えず、新しい ADR で置き換える（例：auth/0002 → auth/0003）。古い ADR は状態の行だけ直す
- 論点が混ざっていた ADR は、分けて別のファイルにした。分けた ADR は、元の日付と状態を写している

## 書き方

- 論点ごとのフォルダに、1 つの決定を 1 ファイルで置く。フォルダの名前は英語で、名前だけで何の話か 1 つに決まるようにする
- ファイル名は `NNNN-<決めたこと>.md`（英語・小文字・ハイフン）。番号はフォルダごとに 0001 から振る
- 参照は `<フォルダ>/NNNN` と書く（例：auth/0003）
- 形式は軽量（ステータス／文脈／決定／検討した代替案／結果）
- **簡潔にわかりやすく書く。長い ADR は読まれず、記録の目的を果たさない。** 分量は判断の重さに見合わせる
- ADR を足したら、下の一覧にも足す

## 一覧

### repository

- [0001：ゼロから新規開発する（既存ブログを拡張しない）](repository/0001-start-from-scratch.md)

### product-scope

- [0001：スコープは個人コレクション管理に絞り、SNS 化しない](product-scope/0001-personal-collection-only.md)

### spec-docs

- [0001：ユーザーストーリーを廃止する](spec-docs/0001-drop-user-stories.md)

### tech-stack

- [0001：バックエンドは Next.js で書く](tech-stack/0001-nextjs-backend.md)
- [0002：ORM は Prisma を採用する](tech-stack/0002-prisma.md)
- [0003：Next.js のルーターは App Router を採用する](tech-stack/0003-app-router.md)

### code-structure

- [0001：コードを機能ごとのフォルダにまとめる](code-structure/0001-feature-folders.md)

### backend

- [0001：読み取りは Server Component から Prisma を直接呼ぶ](backend/0001-read-in-server-components.md)
- [0002：書き込みは Route Handler にする](backend/0002-write-with-route-handlers.md)
- [0003：更新は PUT ではなく PATCH にする](backend/0003-patch-for-updates.md)
- [0004：書き込みは Server Actions にする（backend/0002・backend/0003 の更新）](backend/0004-write-with-server-actions.md)
- [0005：DB の読み書きを `queries.ts`・`mutations.ts` に集める（backend/0001 の更新）](backend/0005-queries-and-mutations.md)

### auth

- [0001：ログインは Google OAuth にし、パスワードを持たない](auth/0001-google-oauth.md)
- [0002：認証ライブラリは auth.js にする](auth/0002-authjs.md)
- [0003：認証ライブラリを Better Auth に変更する（auth/0002 の更新）](auth/0003-better-auth.md)

### image-storage

- [0001：画像はマネージドストレージを使い、S3 へは移行しない](image-storage/0001-managed-storage.md)

### product-and-bottle

- [0001：正規化を先取りしない](product-and-bottle/0001-no-premature-normalization.md)
- [0002：製品と所有を分ける（product-and-bottle/0001 の更新）](product-and-bottle/0002-split-product-and-bottle.md)
- [0003：ボトルは 1 本を 1 行で持つ](product-and-bottle/0003-one-row-per-bottle.md)
- [0004：製品はユーザーごとに持ち、共有マスタにしない](product-and-bottle/0004-products-per-user.md)

### product-identity

- [0001：同一性は導出列に持ち、DB の一意制約で保証する](product-identity/0001-identity-key.md)
- [0002：同一性は製品名の正規化列で判定する（product-identity/0001 の更新）](product-identity/0002-name-key.md)

### category-and-origin

- [0001：カテゴリ列は持たず、産地から導出する](category-and-origin/0001-derive-category-from-origin.md)
- [0002：産地を `region`、その下位区分を `subRegion` で持つ](category-and-origin/0002-region-and-subregion.md)
- [0003：国を `country`、地域を `region` とし、固定リストで持つ（category-and-origin/0002 の更新）](category-and-origin/0003-country-and-region.md)

### cask

- [0001：樽を固定リストで持つ](cask/0001-fixed-cask-list.md)

### validation

- [0001：値の妥当性は zod で守り、DB に CHECK 制約を置かない](validation/0001-zod-not-check-constraints.md)

### testing

- [0001：データ層のテストは、モックではなくテスト用 DB で回す](testing/0001-real-db-for-data-tests.md)
- [0002：テスト用 DB は、手元も CI も Docker Compose で Postgres を立てる](testing/0002-docker-compose-test-db.md)

### database-environments

- [0001：環境ごとに DB を分ける](database-environments/0001-separate-db-per-environment.md)
- [0002：開発用 DB は手元の Docker で立て、テスト用とは compose ファイルを分ける](database-environments/0002-local-docker-dev-db.md)
