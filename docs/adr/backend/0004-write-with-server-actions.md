# 書き込みは Server Actions にする（backend/0002・backend/0003 の更新）

- **ステータス**：採用（2026-11-08）。backend/0002 と backend/0003 を置き換え（#172）
- **文脈**：書き込みは Route Handler だが、呼ぶのはこのアプリの画面だけ。
- **決定**：書き込みは Server Actions にし、用途ごとに 1 つのアクションを置く。外から呼ばれる入口（認証のコールバックなど）だけ Route Handler に残す。
- **検討した代替案**：Route Handler のまま … スマホアプリや公開 API など、Web 以外の使い手がいるときに向く。MyCellar は Web だけ。
- **結果**：HTTP のメソッドを選ばなくなり、backend/0003 は意味を失う。Server Actions も外から直接 POST で呼べるので、ログインの確認・zod の検証・`userId` で絞ることは今までどおり要る。
