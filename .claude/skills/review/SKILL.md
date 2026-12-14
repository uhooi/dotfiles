---
name: review
description: GitHub の PR をレビューする。`/review` が指定されたときや、PR の実装を確認してレビューコメントを書くか、Approve するよう頼まれたときに使う。指摘への対応を確認する再レビューにも使う。
---

## レビューの進め方

1. 指定された URL や番号から PR を特定する。指定がなければ現在のブランチの PR を調べ、特定できなければ URL を聞く。`stack` が指定された場合は、途中に Draft の PR があってもスタック全体をたどる
2. 「投稿ユーザー」に従って、GitHub の操作に使うユーザーを決める
3. `stack` が指定された場合は、各 PR の `isDraft` を `gh pr view --json isDraft` で確認し、`false` の PR だけをレビュー対象にする。対象がなければその旨を伝えて終了する
4. `gh pr view` で PR の目的と先頭コミットの SHA を確認し、`gh pr diff` で差分を読む。必要に応じて変更箇所の周辺や呼び出し元も確認する
5. 変更に関係するリポジトリ内のドキュメント（`README.md`、`CONTRIBUTING.md`、`AGENTS.md`、設計資料など）を読み、仕様やルールに沿った実装か確認する
6. 影響が大きい処理は、実際の入口から処理結果まで追って挙動を確認する。必要に応じて関連テストや動作確認で裏付ける

## 投稿ユーザー

GitHub のユーザー名が指定された場合は、そのユーザーでコメントの投稿や Approve を行います。指定がなければ、今まで通り `gh` のデフォルトの認証を使います。

ユーザー名が指定された場合は、対象 PR のホストを `host`、指定されたユーザー名を `review_user` に設定し、保存済みのトークンを取得します。

```bash
review_token=$(gh auth token --hostname "$host" --user "$review_user")
```

トークンを取得できない場合は、指定ユーザーでの認証が必要なことを伝え、投稿を止めます。別のユーザーでは投稿しません。トークンは画面やログ、ファイルに出力しません。

以降の `gh` コマンドには、次のようにコマンド単位で認証情報を渡します。まずログイン名を確認し、指定ユーザーと一致しなければ投稿を止めます。

```bash
GH_TOKEN="$review_token" GH_ENTERPRISE_TOKEN="$review_token" \
  gh api --hostname "$host" user --jq '.login'
```

このスキル内のすべての `gh` コマンドに同じ認証情報を渡します。インラインコメント、Approve、再レビューの返信、スレッドの resolve にも適用します。`gh auth switch` や環境変数の `export` は使わず、デフォルトの認証設定を変えません。

[トークンの取得](https://cli.github.com/manual/gh_auth_token)、[認証用の環境変数](https://cli.github.com/manual/gh_help_environment)

## レビュー観点

Google のレビューガイドに原則として従います。リポジトリ固有のルールと、このスキルで定めるコメントの書式・投稿手順を優先します。 [レビューガイド](https://google.github.io/eng-practices/review/reviewer/)・[レビュー観点](https://google.github.io/eng-practices/review/reviewer/looking-for.html)

以下を手がかりに、変更に関係する箇所を確認します。一覧にない問題や改善点に気づいた場合も、コードや仕様、テストから根拠を確かめて指摘します。

- チケットや PR の要件を満たし、変更範囲が目的に沿っているか
- 通常の入力に加え、境界値や入力が欠けた場合にも期待どおりに動くか。途中の失敗や再試行、並行実行で状態やデータが壊れないか
- 画面が変わる場合、操作性やアクセシビリティに問題がないか。エラー時に原因や次にできる操作が伝わるか
- 処理を置く場所や責務の分け方は妥当か。不要な重複や複雑さがないか。名前やコメントから意図が伝わり、言語やリポジトリの慣習に沿っているか
- 既存の呼び出し元や保存済みデータとの互換性を保てるか。公開 API の変更やデータ移行がある場合、切り替え順序や切り戻しに無理がないか
- 入力の検証、権限の確認、機密情報の扱いは適切か。データ量や負荷が増えたときに性能が大きく悪化しないか
- テストが変更で壊れやすい挙動や重要な異常系をカバーしているか。期待する挙動が崩れたときにテストが失敗するか
- 使い方や運用が変わる場合、関連する説明や手順も更新されているか

## 指摘コメント

文章は [`uhooi-writing`](../uhooi-writing/SKILL.md)、書式は [`format-github-comment`](../format-github-comment/SKILL.md) に従います。指摘ごとに、次のラベルから必ず1つだけ選び、本文の1行目に単独で置きます。ラベルと本文の間に空白行は不要です。

| ラベル | 使う場面 |
| --- | --- |
| `[q]` | 仕様や実装の意図について、判断に必要な情報を聞く |
| `[imo]` | 設計や実装について、採用は任意の改善案を出す |
| `[nits]` | 表記や命名など、採用は任意の細かい修正を提案する |
| `[must]` | マージ前に修正が必要な問題を、理由や影響とともに伝える |

修正が必須かを先に判断します。たとえば命名でも、単位を誤解して不具合につながるなら `[must]`、読みやすくするための提案なら `[nits]` です。

不具合は、どの条件で何が起き、利用者や呼び出し元にどう影響するかを書きます。改善提案には、何が改善されるかを添えます。調べても判断に必要な前提が確認できない場合は、確認したいこととその理由を `[q]` で伝えます。 [レビューコメントの書き方](https://google.github.io/eng-practices/review/reviewer/comments.html)

指摘はすべて、PR の差分上の該当行にインラインで投稿します。該当行に投稿できない指摘は、ファイル名と行番号を添えてチャットで伝えます。

## 投稿手順

ユーザーが `/review` を指定した場合やレビュー結果の投稿を依頼した場合は、GitHub にレビュー結果を投稿します。下書きの依頼にはチャットで返します。GitHub 上の操作は、コメントの投稿、Approve、再レビューでのスレッドの resolve に限ります。

- 投稿前に `gh pr view --json headRefOid` で確認した SHA と、レビューした SHA が一致することを確認する。変わっていれば新しい差分を読み、指摘と行番号を見直す。`stack` が指定された場合は投稿前に `isDraft` も再確認し、Draft に戻った PR はスキップする
- 指摘がある場合は、次の方法でインラインコメントを投稿する。`line` は差分に表示されるファイルの行番号を指定する。追加行と差分に表示される未変更行は `RIGHT`、削除行は `LEFT` を使う。本文は `body_file` に保存する

```bash
gh api --hostname "$host" --method POST "repos/$owner/$repo/pulls/$pr/comments" \
  -F "body=@$body_file" -f "commit_id=$head_sha" -f "path=$path" \
  -F "line=$line" -f "side=$side" --jq '.html_url'
```

[GitHub のインラインコメント API](https://docs.github.com/en/rest/pulls/comments#create-a-review-comment-for-a-pull-request)

- 初回レビューで指摘が1件もない場合と、再レビューですべての指摘が解消し、新しい指摘もない場合に限り、レビューしたコミットを指定して PR を Approve する。`LGTM` は [`format-github-comment`](../format-github-comment/SKILL.md) に従ってラベルなしで整え、レビュー本文として `body_file` に保存する

```bash
gh api --hostname "$host" --method POST "repos/$owner/$repo/pulls/$pr/reviews" \
  -f event=APPROVE -f "commit_id=$head_sha" -F "body=@$body_file" --jq '.html_url'
```

[GitHub のレビュー投稿 API](https://docs.github.com/en/rest/pulls/reviews#create-a-review-for-a-pull-request)

## 再レビュー

再レビューを頼まれたときや、対象の PR に自分が指摘した未解決のスレッドがあるときは、指摘への対応を確認します。

1. 未解決のスレッドを取得し、自分が始めたものだけを対象にする。自分のログイン名は「投稿ユーザー」で決めた認証を使い、`gh api --hostname "$host" user --jq '.login'` で調べる

```bash
gh api graphql --hostname "$host" -f query='
query($owner:String!, $repo:String!, $pr:Int!) {
  repository(owner:$owner, name:$repo) {
    pullRequest(number:$pr) {
      reviewThreads(first:100) {
        nodes {
          id
          isResolved
          path
          line
          comments(first:50) { nodes { databaseId author { login } body } }
        }
      }
    }
  }
}' -f owner="$owner" -f repo="$repo" -F pr="$pr"
```

2. スレッドごとに返信と修正内容を読み、指摘が解消したか確認する。返信も修正もないスレッドには何もしない
3. 既存スレッドへの返信は、元の指摘への対応に必要な追加の指摘がある場合に限る。返信の書式は指摘コメントと同じだが、ラベルは付けない。`comment_id` にはスレッドの先頭のコメントの `databaseId` を指定する

```bash
gh api --hostname "$host" --method POST \
  "repos/$owner/$repo/pulls/$pr/comments/$comment_id/replies" \
  -F "body=@$body_file" --jq '.html_url'
```

4. 指摘が解消したスレッドは resolve する

```bash
gh api graphql --hostname "$host" -f query='
mutation($threadId:ID!) {
  resolveReviewThread(input:{threadId:$threadId}) { thread { isResolved } }
}' -f threadId="$thread_id"
```

5. 修正で新しい問題が見つかった場合は、通常の手順で新しい指摘として投稿する
6. 自分の指摘がすべて解消し、新しい指摘もなければ、投稿手順に従って PR を Approve する
