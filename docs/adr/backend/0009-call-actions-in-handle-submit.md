# 画面はアクションを `handleSubmit` の中で呼び、成功した後に移るのも画面にする

- **ステータス**：採用（2026-11-13）（#179）
- **文脈**：フォームは react-hook-form で扱っている（tech-stack/0008）。書き込みを Server Actions に移すとき（backend/0006）、画面からの呼び方と、成功した後に移る方法を決める必要があった。
- **決定**：フォームは react-hook-form の `handleSubmit` の中で、フォームの無い削除はボタンの処理の中で、アクションを `await` する。アクションは成功しても `redirect()` せずに結果を返し、画面が移る。
- **検討した代替案**：
  - `useAction` や `<form action>` で呼ぶ … `handleSubmit` の中で呼ぶ今の形なら変更が少なく、react-hook-form を使うリポジトリでも一番多かった。`<form action>` は `handleSubmit` と噛み合わない。
  - アクションの中で `redirect()` する … `await` で呼ぶと `redirect()` は例外として返り、失敗と見分けにくい。
- **結果**：成功した後の表示の作り直しは、アクションの中で行う（backend/0010）。
