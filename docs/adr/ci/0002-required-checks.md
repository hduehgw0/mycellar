# main へのマージの条件に、DB のテストと Vercel のビルドを足す

- **ステータス**：採用（2026-12-12）（#199）
- **文脈**：マージの条件は `static-analysis` だけで（ci/0001）、`db-test` と Vercel のビルドが落ちてもマージできた。Vercel のビルドでは、マイグレーションも流れる（database-environments/0002）。
- **決定**：main の ruleset（protect-main）で、`static-analysis`・`db-test`・`Vercel` の 3 つを必須のチェックにする。どれも出どころの app（GitHub Actions・Vercel）に固定し、同じ名前の結果をほかから送っても通らないようにする。
- **検討した代替案**：
  - CodeRabbit も必須にする … 時間の制限で `cancelled` になることがあり、そのたびにマージが止まる。
  - strict（最新の main を取り込んでからマージ）… 取り込むたびに 3 つが回り直す。PR を 1 本ずつ出すので、並べて壊れることはまれ。ただし壊れたときは、main への push で本番のビルドが CI を待たずにマイグレーションを流すので、気づくのは本番の DB が変わった後になる。
  - Vercel の Deployment Checks（main の CI が通るまで本番に出さない）… 止めるのは本番のドメインの割り当てだけで、ビルドの最初のマイグレーションは本番の DB に流れる。公式が止めると書くのは独自ドメインで、今の `*.vercel.app` に効くかも分からない。
  - 管理者にバイパスを許す … 急ぐとマージできてしまう。Vercel や Neon が落ちてマージできないときは、落ちたチェックだけを必須から一時的に外し、マージしたら戻す。
- **結果**：必須のチェックが結果を返さないと Pending のまま残り、マージできない。CI に `paths` などの絞り込みを入れず、PR で `[skip ci]` を使わない。Vercel に Ignored Build Step を足さない。fork からの PR は、Vercel のデプロイを承認するまで止まる。ジョブ名を変えたら ruleset も直す。設定は GitHub の ruleset にあり、リポジトリには無い。PR を並べて出すことが増えたら strict を、独自ドメイン（#166）にしたら Deployment Checks を見直す。
