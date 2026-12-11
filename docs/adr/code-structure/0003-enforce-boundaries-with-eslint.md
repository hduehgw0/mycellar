# DB に触る場所と import の循環を ESLint で強制する

- **ステータス**：採用（2026-11-11）（#174）
- **文脈**：DB に触る場所（backend/0007）と、import を循環させないこと（code-structure/0002）を決めた。どちらも破っても、型やテストでは気づけない。一方で、ほかの決まりを強制しないと非対称になる心配もあった。
- **決定**：ESLint で強制するのは、ADR で決めた境界のうち、破っても型・テスト・ビルドで気づけないものだけにする。今はこの 2 つ。
  - アプリの Prisma のクライアント（`lib/prisma`・生成したクライアント）を import してよい場所を、許す側の一覧で決める（`no-restricted-imports`）。型だけの import は許す
  - import の循環を止める（`import/no-cycle`）
- **検討した代替案**：
  - 禁止する側を並べる … 新しいフォルダを足し忘れたとき、黙って抜ける。許す側なら、忘れても lint が落ちる。
  - 循環を別の道具（dependency-cruiser など）で調べる … `eslint-config-next` が入れている `eslint-plugin-import` で足り、依存が増えない。
- **結果**：`index.ts` を置かない・書き込みは Server Actions・zod の値域などは、レビューで見る。`import/no-cycle` が `node_modules` まで調べて lint が 25 秒かかったので、`import/ignore` で外して 3 秒にした。
