# 国を `country`、地域を `region` とする（category-and-origin/0002 の更新）

- **ステータス**：採用（2026-09-24）。category-and-origin/0002 を置き換え → **category-and-origin/0006 で置き換え（2026-12-15）**
- **文脈**：category-and-origin/0002 は産地を `region`、その下位区分を `subRegion` とした。しかしウイスキーで region といえばアイラ・スペイサイドなどを指し、列名が業界の用語と逆だった。category-and-origin/0002 で「国」を避けた心配より、父に分かる言葉にすることと、業界や他のウイスキーのアプリの呼び方に揃えることを優先した（開発者の記憶。2026-12-08 追記）。
- **決定**：国を `country`、地域を `region` とする。`region` は `country` がスコットランドのときだけ入力できる。値の持ち方は category-and-origin/0004。
- **結果**：5 大ウイスキーの国に無ければニューワールドと判定する category-and-origin/0001 の方針は、`country` にそのまま適用する。
