# 書き込みは Server Actions にする（backend/0002・backend/0004 の更新）

- **ステータス**：採用（2026-11-08。方向は 2026-10-16 に決めた）。backend/0002 と backend/0004 を置き換え（#172）
- **文脈**：書き込みは Route Handler だが、呼ぶのはこのアプリの画面だけだった。23 のリポジトリを比べると、Web だけのアプリはほぼ Server Actions で、REST や tRPC は Web 以外の使い手がいるところだった。backend/0002 が退けた理由「API を自分で設計した証明」は、標準から外れる理由としては弱い。Server Actions を得体の知れないものと思っていたが、Next.js が作る POST の入口だと分かった（開発者の記憶。2026-12-08 追記）。
- **決定**：書き込みは Server Actions にし、用途ごとに 1 つのアクションを置く。外から呼ばれる入口（認証のコールバックなど）だけ Route Handler に残す。読み取りはページが呼ぶ（backend/0007）。
- **検討した代替案**：
  - Route Handler のまま … Web 以外の使い手（スマホアプリ・公開 API）がいるときに向く。MyCellar は Web だけ。
  - 読み取りも Server Actions にする … 順に 1 つずつ動くので並べて読めず、キャッシュにも乗らない。
- **結果**：HTTP のメソッドを選ばなくなり、backend/0004 は意味を失う。Server Actions も外から POST で呼べるので、ログインの確認・検証・`userId` で絞ることは今までどおり要る。
