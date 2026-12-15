# MyCellar 意思決定記録（ADR）

ADR（Architecture Decision Record）は、「なぜその選択をしたか」を残す記録。目的は 2 つ：将来の自分が経緯を追えること、面接で「なぜ？」に答えられること。

## 読み方

- **記録は当時の判断であって、現在の前提ではない。** 要件と噛み合わないと感じたら、記録に合わせて要件を削らず、記録の側を疑い、開発者に提示する
- 決定が変わったら書き換えず、新しい ADR で置き換える（例：auth/0002 → auth/0003）。古い ADR は状態の行だけ直す
- 論点が混ざっていた ADR は、分けて別のファイルにした。分けた ADR は、元の日付と状態を写している
- 番号は #198 で一度だけ、フォルダの中で決めた日の順に振り直した。それより前の Issue・PR・コミットに出てくる番号は、その時点の `docs/adr` で読む。以後は振り直さない

## 書き方

- ADR にするのは、選ばなかった案がある・後から変えると高くつく・「なぜ？」と聞かれそう・docs やコードから理由が分からない、のどれかに当てはまる決定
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
- [0004：デプロイ先は Vercel にする](tech-stack/0004-vercel.md)
- [0005：DB は Neon の PostgreSQL にする](tech-stack/0005-neon.md)
- [0006：スタイルは Tailwind CSS で書く](tech-stack/0006-tailwind.md)
- [0007：画面の部品は shadcn/ui で作る](tech-stack/0007-shadcn-ui.md)
- [0008：フォームは react-hook-form で扱う](tech-stack/0008-react-hook-form.md)
- [0009：テストのランナーは Vitest にする](tech-stack/0009-vitest.md)

### code-structure

- [0001：ルートグループをタブバーの有無で `(sections)`・`(focus)` に分ける](code-structure/0001-route-groups-by-tab-bar.md)
- [0002：コードを機能ごとのフォルダにまとめる](code-structure/0002-feature-folders.md)
- [0003：DB に触る場所と import の循環を ESLint で強制する](code-structure/0003-enforce-boundaries-with-eslint.md)

### backend

- [0001：読み取りは Server Component から Prisma を直接呼ぶ](backend/0001-read-in-server-components.md)
- [0002：書き込みは Route Handler にする](backend/0002-write-with-route-handlers.md)
- [0003：一覧は全件を取り、絞り込み・検索はブラウザでする](backend/0003-fetch-all-and-filter-in-browser.md)
- [0004：更新は PUT ではなく PATCH にする](backend/0004-patch-for-updates.md)
- [0005：製品の更新は行をロックして、二重送信での数え違いを防ぐ](backend/0005-lock-row-on-update.md)
- [0006：書き込みは Server Actions にする（backend/0002・backend/0004 の更新）](backend/0006-write-with-server-actions.md)
- [0007：DB の読み書きを `queries.ts`・`mutations.ts` に集める（backend/0001 の更新）](backend/0007-queries-and-mutations.md)
- [0008：書き込みのアクションは next-safe-action で作る](backend/0008-next-safe-action.md)
- [0009：画面はアクションを `handleSubmit` の中で呼び、成功した後に移るのも画面にする](backend/0009-call-actions-in-handle-submit.md)
- [0010：書き込みの後は `refresh()` で表示を作り直し、`revalidatePath` は使わない](backend/0010-refresh-after-write.md)

### auth

- [0001：ログインは Google OAuth にし、パスワードを持たない](auth/0001-google-oauth.md)
- [0002：認証ライブラリは auth.js にする](auth/0002-authjs.md)
- [0003：認証ライブラリを Better Auth に変更する（auth/0002 の更新）](auth/0003-better-auth.md)
- [0004：ログインの確認はページとアクションで行い、layout・proxy には置かない](auth/0004-check-session-in-pages-and-actions.md)
- [0005：認可は `where` に `userId` を入れた 1 クエリで行い、他人の id も無い id も 404 にする](auth/0005-authorize-with-userid-in-where.md)
- [0006：preview でも Google でログインできるよう、本番が OAuth Proxy で中継する](auth/0006-oauth-proxy-for-preview.md)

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
- [0003：同じ製品名は保存を止め、既存の製品へ辿れるようにする](product-identity/0003-block-duplicate-names.md)
- [0004：容量違いは別の製品にする](product-identity/0004-volume-on-product.md)

### category-and-origin

- [0001：カテゴリ列は持たず、産地から導出する](category-and-origin/0001-derive-category-from-origin.md)
- [0002：産地を `region`、その下位区分を `subRegion` で持つ](category-and-origin/0002-region-and-subregion.md)
- [0003：国を `country`、地域を `region` とする（category-and-origin/0002 の更新）](category-and-origin/0003-country-and-region.md)
- [0004：国と地域の値は、zod の固定リストで持つ](category-and-origin/0004-fixed-country-and-region-lists.md)
- [0005：種類と産地区分を列に持つ（category-and-origin/0001 の更新）](category-and-origin/0005-category-and-origin-category.md)
- [0006：国と地域を、製品から蒸溜所・ブランド・ボトラーに移す（category-and-origin/0003 の更新）](category-and-origin/0006-country-and-region-on-makers.md)

### distillery-brand-bottler

- [0001：蒸溜所・ブランド・ボトラーを表にする（product-and-bottle/0002 の一部の更新）](distillery-brand-bottler/0001-tables-for-makers.md)
- [0002：ボトラーは独立系だけを入れ、オフィシャルは空にする](distillery-brand-bottler/0002-independent-bottlers-only.md)
- [0003：蒸溜所は、明かされた物だけを製品に紐づける](distillery-brand-bottler/0003-link-only-disclosed-distilleries.md)

### cask

- [0001：樽を固定リストで持つ](cask/0001-fixed-cask-list.md)
- [0002：樽はラベルどおりの短い文で持つ（cask/0001 の更新）](cask/0002-cask-as-label-text.md)

### age

- [0001：年数の「NAS」と「未確認」を `isNas` 列で区別する](age/0001-is-nas-flag.md)

### tasting-note

- [0001：味はタグを別の表に持ち、強さを付けない](tasting-note/0001-flavor-tags.md)

### validation

- [0001：値の妥当性は zod で守り、DB に CHECK 制約を置かない](validation/0001-zod-not-check-constraints.md)

### account-deletion

- [0001：アカウントの削除は、アプリが子から順に消す](account-deletion/0001-delete-children-first-in-app.md)

### testing

- [0001：テストは Testing Trophy の考え方で書く](testing/0001-testing-trophy.md)
- [0002：データ層のテストは、モックではなくテスト用 DB で回す](testing/0002-real-db-for-data-tests.md)
- [0003：E2E は今は入れない](testing/0003-no-e2e-for-now.md)
- [0004：テスト用 DB は、手元も CI も Docker Compose で Postgres を立てる](testing/0004-docker-compose-test-db.md)

### ci

- [0001：CI は静的検査とテストに絞り、ビルドは Vercel に任せる](ci/0001-static-checks-and-tests.md)
- [0002：main へのマージの条件に、DB のテストと Vercel のビルドを足す](ci/0002-required-checks.md)

### database-environments

- [0001：環境ごとに DB を分ける](database-environments/0001-separate-db-per-environment.md)
- [0002：マイグレーションは Vercel のビルドの最初に流す](database-environments/0002-migrate-in-vercel-build.md)
- [0003：開発用 DB は手元の Docker で立てる](database-environments/0003-local-docker-dev-db.md)
- [0004：開発用とテスト用の DB は、compose ファイルを分けて立てる](database-environments/0004-separate-compose-files.md)
