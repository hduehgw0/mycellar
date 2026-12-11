# 開発用とテスト用の DB は、compose ファイルを分けて立てる

- **ステータス**：採用（2026-11-06）（#146）
- **文脈**：開発用の DB も Docker で立てることにした（database-environments/0003）。テスト用の DB は、すでに `compose.yaml` で立てていた（testing/0004）。
- **決定**：開発用は `compose.yaml`、テスト用は `compose.test.yaml` に置き、プロジェクトの名前とポートも分ける。
- **検討した代替案**：1 つの compose ファイルで profiles を使う … `down` が片方にしか効かない。profiles は、ときどき使う追加の道具に向く。
- **結果**：テスト用の DB を立てるコマンドに `-f compose.test.yaml` が要る。
