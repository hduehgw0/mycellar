# MyCellar 🥃

> 自分専用のウイスキー在庫を管理・コレクションするためのアプリケーション。
> 産地・年数・樽・限定版まで含めて所有ボトルを記録し、コレクションの全体像や傾向を眺めて楽しめる。

<!-- TODO（実装後）: デモURL / スクリーンショット / デモGIF を貼る -->

**デモ**：（実装後に追記）

---

## 概要

- **誰のための何か**：ウイスキーを多数所有する父（非エンジニア・スマホ中心）のための、個人コレクション管理アプリ。
- **解く課題**：コレクションの全体像や傾向を眺めて楽しみたい。
- **特徴**：銘柄だけでなく、産地・年数・樽・限定版・本数まで記録でき、傾向をグラフで可視化。

## 主な機能（MVP）

- Google ログイン（ユーザーごとにデータを分離）
- ボトルの登録・一覧・詳細・編集・削除（必須は銘柄名のみ、他は任意）
- 産地・地域 / 年数（NAS 可）/ 樽 / 限定版 / 本数 / メモ の記録
- コレクションの傾向を簡単なグラフで可視化（産地別の本数 など）

## アーキテクチャ

```mermaid
flowchart LR
    U["父（モバイルブラウザ）"] --> APP
    subgraph APP["Next.js / App Router（Vercel にデプロイ）"]
      UI["Server / Client Components（画面）"]
      ACT["Server Actions（書き込み・認可）"]
    end
    ACT --> P["Prisma"] --> DB[("PostgreSQL / Neon")]
    UI --> P
    APP -. ログイン .-> AUTH["Better Auth + Google OAuth"]
```

1 リポジトリ・1 デプロイ（Vercel）で完結。読み取りは Server Component が Prisma を直接呼び、書き込みは Server Actions が認可・バリデーション・DB アクセスを担う。

## 技術選定

> 「重い分岐があった決定」は ADR（`docs/adr/`）に記録。下表は各スタックの一言理由。

| 技術                                             | 役割          | 選んだ理由(選んだ理由が弱い)（一言）                                                                                                                    |
| ------------------------------------------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Next.js（App Router）                            | フロント＋API | 現状、フロントエンド領域で最も使用されているフレームワーク。フロントとAPIを1つに閉じられるのも魅力。現行標準（→ ADR tech-stack/0001 / tech-stack/0003） |
| TypeScript                                       | 言語          | 型安全で、フォーム〜API〜DB を一貫した型で繋ぐ                                                                                                          |
| Server Actions                                   | バックエンド  | 書き込みを呼ぶのはこのアプリの画面だけなので、公開する API を作らずに型付きで呼べる。読みは Server Component 直読み（→ ADR backend/0004）               |
| Prisma                                           | ORM           | スキーマ駆動で型安全・マイグレーションが一貫しており、`schema.prisma`がそのまま正本となり宣言的なのもいい（→ ADR tech-stack/0002）                      |
| PostgreSQL（Neon）                               | DB            | 定番のリレーショナル DB。サーバーレスで無料枠あり                                                                                                       |
| Better Auth 　　　　　　　　                     | 認証          | auth.jsの非推奨化やメンテナンスモード化を受け再選定（→ ADR auth/0003）                                                                                  |
| Google OAuth                                     | 認証          | パスワードを保持せず安全！父でもGoogleアカウントを持っており、めんどくさがりな父が登録を一瞬で行える。（→ ADR auth/0001）                               |
| Tailwind CSS                                     | スタイル      | モバイルファーストを高速に書ける                                                                                                                        |
| shadcn/ui                                        | UI 部品       | アクセシブルな部品を「自分のコード」として持てる                                                                                                        |
| react-hook-form ＋ zod                           | フォーム/検証 | フォーム管理と型安全なバリデーション                                                                                                                    |
| Vercel                                           | デプロイ      | 小規模なプロダクトに最適。手軽にデプロイでき、各PR毎に確認ができるpreview環境や環境毎に分けられるDBが魅力                                               |
| ESLint ＋ Prettier                               | 規約          | コーディング規約をツールで強制                                                                                                                          |
| Vitest ＋ Docker（テスト用 DB）＋ GitHub Actions | テスト/CI     | ?                                                                                                                                                       |
| UploadThing / Vercel Blob                        | 画像          | 写真保存をマネージドで軽く（→ ADR image-storage/0001）                                                                                                  |

## ドキュメント

| ファイル               | 内容                                         |
| ---------------------- | -------------------------------------------- |
| `docs/requirements.md` | 要件概要（目的・スコープ・方針）             |
| `docs/data-model.md`   | データモデルに関するコンテクスト(メタデータ) |
| `docs/roadmap.md`      | ロードマップ＋マイルストーン                 |
| `docs/adr/`            | 意思決定記録（なぜその選択をしたか）         |
| `CONTRIBUTING.md`      | 開発フロー・コードスタイル・PR               |

<!-- (ここはまだ雑い！) -->

## セットアップ

```bash
# 1. 依存をインストール
pnpm install

# 2. 環境変数：Vercel から取得（手元の開発用 DB を指す値が入る）
#    書き出し先の .env は必ず指定する（省くと .env.local になり、Prisma CLI が読まない）
pnpm dlx vercel link
pnpm dlx vercel env pull .env

# 3. 環境変数（認証）：Better Auth 系を .env に手動で追記 ※ 雛形は .env.example を参照
#    GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET / BETTER_AUTH_SECRET / BETTER_AUTH_URL

# 4. 開発用の DB を立てる（Docker Desktop の起動が要る）
docker compose up -d --wait

# 5. DB マイグレーション
pnpm prisma migrate dev

# 6. 開発サーバ起動
pnpm dev
```

> **Google OAuth のリダイレクト URI 登録**（`.env` だけでは不足）：Google Cloud Console の OAuth クライアントで「承認済みのリダイレクト URI」に以下を登録する。未登録だとログインが `redirect_uri_mismatch` で失敗する。
>
> - ローカル：`http://localhost:3000/api/auth/callback/google`
> - 本番：`{BETTER_AUTH_URL}/api/auth/callback/google`（例：`https://<本番ドメイン>/api/auth/callback/google`）

> **Vercel の環境変数**：本番と Preview に、同じ `OAUTH_PROXY_SECRET` を入れる（preview のログインを本番が中継するため → `src/lib/auth.ts`）。未設定だと、その環境のデプロイが起動時に落ちる。

<!-- TODO（実装後）: ライセンス / 作者リンク など -->
