# preview でも Google でログインできるよう、本番が OAuth Proxy で中継する

- **ステータス**：採用（2026-11-04。方針は 2026-10-30）（#157）
- **文脈**：preview の URL はデプロイごとに変わるが、Google OAuth は登録した URL と完全に一致する戻り先しか受け付けない。そのため preview ではログインできず、マージの前にスマホで確かめられなかった。
- **決定**：Better Auth の OAuth Proxy を使い、Google からの戻りを本番で受けて preview に渡す。利用者とセッションは preview の DB に作る。
  - 戻り先として信じるのは、Vercel が入れる、そのデプロイ自身の URL だけにする
  - 本番では中継の受け口を閉じる。`OAUTH_PROXY_SECRET` は本番と preview で同じ値なので、preview から漏れても本番になりすませないようにするため
  - 手元では使わない（localhost は Google に登録してある）
- **検討した代替案**：
  - 戻り先を `*.vercel.app` で許す … 他人のアプリへも戻せてしまう。
  - 独自ドメインを取り、cookie を共有する … #166 に分け、⑤ に回した。
- **結果**：preview でもログインでき、画面を変えた PR は preview をスマホで確かめるようになった（#168）。父の iPhone で開けるよう、preview の Vercel Authentication は外した。
