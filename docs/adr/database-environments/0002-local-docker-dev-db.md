# 開発用 DB は手元の Docker で立て、テスト用とは compose ファイルを分ける

- **ステータス**：採用（2026-11-06）。database-environments/0001 を置き換え（#146）
- **文脈**：開発用の DB は Neon のブランチで、`.env` の向き先を間違えると seed が本番の製品を消す。ネット越しなので、問い合わせのたびに待たされる。
- **決定**：
  - ローカルは手元の Docker の Postgres を使い、Preview は Neon の `preview` ブランチ（`dev` を改名）を使う。
  - seed は、接続先が手元の DB でなければ止まる。
  - 開発用は `compose.yaml`、テスト用は `compose.test.yaml` に置き、プロジェクトの名前とポートも分ける。
- **検討した代替案**：
  - Neon のまま、seed に確認だけ足す … ネット越しの待ちが残る。
  - 1 つの compose ファイルで profiles を使う … `down` が片方にしか効かない。profiles は、ときどき使う追加の道具に向く。
- **結果**：手元の作業が Preview や本番に届かず、待ちも無くなる。開発に Docker Desktop の起動が要る。テスト用の DB を立てるコマンドに `-f compose.test.yaml` が要る。
