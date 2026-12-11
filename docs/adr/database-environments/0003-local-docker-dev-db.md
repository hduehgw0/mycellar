# 開発用 DB は手元の Docker で立てる

- **ステータス**：採用（2026-11-06）。database-environments/0001 を置き換え（#146）
- **文脈**：開発用の DB は Neon のブランチで、`.env` の向き先を間違えると seed が本番の製品を消す。ネット越しなので、問い合わせのたびに待たされる。
- **決定**：
  - ローカルは手元の Docker の Postgres を使い、Preview は Neon の `preview` ブランチ（`dev` を改名）を使う。
  - seed は、接続先が手元の DB でなければ止まる。
- **検討した代替案**：Neon のまま、seed に確認だけ足す … ネット越しの待ちが残る。
- **結果**：手元の作業が Preview や本番に届かず、待ちも無くなる。開発に Docker Desktop の起動が要る。compose ファイルの分け方は database-environments/0004。
