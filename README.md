# zenn-content

[Zenn](https://zenn.dev) のGitHubデプロイ用リポジトリ。

- `articles/` … 記事のMarkdown。ファイル名がそのまま記事のURLスラッグになる
- frontmatter の `published: false` は下書き、`true` で公開

## 運用ルール

1. 記事は `published: false` の状態でpushする（Zenn上に下書きとして同期される）
2. 公開は **frontmatter を `published: true` に変更してpush**する操作で行う
3. 公開前に必ず分離チェックを通す
