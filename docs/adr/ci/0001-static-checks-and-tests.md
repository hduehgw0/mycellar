# CI は静的検査とテストに絞り、ビルドは Vercel に任せる

- **ステータス**：採用（2026-07-15）（#22）
- **文脈**：lint・format・型チェックは手元で手で回すだけで、強制されていなかった。Vercel のビルドは lint と format を見ない。
- **決定**：GitHub Actions で、PR と main への push のたびに lint・format の確認・型チェック・テストを回し、main へのマージの条件にする。ビルドは CI で回さず、Vercel のビルドに任せる（tech-stack/0004）。
- **検討した代替案**：ビルドも CI で回す … Vercel のビルドと重なる。
- **結果**：入れたとき、それまでの整形の漏れが見つかった。2026-10-19 に、テスト用 DB のテスト（`db-test`）を足した（testing/0004）。マージの条件は今も静的検査とテストのジョブ（`static-analysis`）だけで、`db-test` と Vercel のビルドは入っていない。
