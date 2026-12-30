---
name: ready
description: KyoeiSSG の共通の開発フローに沿って、作業が終わった PR に過不足（方針からの変更点、追加・未対応の項目）を追記し、Ready for review にする。「レビューに出して」「Ready for review にして」「作業が終わった」「過不足を書いて」と言われたときに使う。push 漏れ・CI・コンフリクト・完了条件の確認と、未対応の項目の起票の提案を扱う。
---

# レビュー依頼（過不足の追記と Ready for review）

**Ready for review にするのは、ユーザーに頼まれたときだけです。** 作業が終わったと判断しただけなら、過不足の追記までにして、Ready for review にしてよいかを確認します。**PR はマージしません。**

```
1. 決まりを読む
2. PR の状態を確かめる（push 漏れ・CI・コンフリクト）
3. 完了条件を確かめる
4. 過不足を追記する
5. Ready for review にする
```

## 1. 決まりを読む

このスキルには手順だけを書いています。決まりは書き写していないので、始める前に次を読みます。

- 共通の決まり: このプラグインの `CONTRIBUTING.md`（Claude Code では `${CLAUDE_PLUGIN_ROOT}/CONTRIBUTING.md`、Antigravity ではこのスキルからの相対パス `../../CONTRIBUTING.md`）の「決めたことの残し方」「レビュー依頼とマージ」（読めなければ https://github.com/KyoeiSSG/.github/blob/main/CONTRIBUTING.md ）
- リポジトリごとに決める項目: 作業するリポジトリの AGENTS.md / CLAUDE.md と、そこから参照される文書（README など）の、PR（レビューの決まり、手元で通すコマンド・CI）

リポジトリの文書に項目が見つからないときは、推測で決めずにユーザーに確認します。リポジトリの文書と共通の決まりが食い違うときは、どちらかに黙って従わず、食い違いを伝えて確認します。

GitHub の操作は、できるだけ REST（`gh api`）で書いています。`gh pr` や GraphQL が使えない環境（Claude Code on the web など）でも動くためです。パスの `{owner}/{repo}` は、`gh` がカレントディレクトリのリポジトリから埋めます。

## 2. PR の状態を確かめる

```bash
git status -sb   # 未コミット・未 push の変更がないか
gh api 'repos/{owner}/{repo}/pulls?head={owner}:<ブランチ名>' --jq '.[] | {number, draft, html_url}'
gh api repos/{owner}/{repo}/pulls/<PR番号> --jq '{draft, mergeable_state, head: .head.sha}'
gh api repos/{owner}/{repo}/commits/<head の SHA>/check-runs \
  --jq '.check_runs[] | "\(.name)\t\(.status)\t\(.conclusion)"'
```

| 当てはまったら | すること |
|---|---|
| 未コミット・未 push の変更がある | 先にコミットして push する（`commit`） |
| CI が失敗している | 原因を直す。この PR の変更と関係がない失敗なら、そう判断した根拠をユーザーに伝える |
| コンフリクトがある（`mergeable_state` が `dirty`） | マージ先を取り込んで解消する。push 済みのコミットは書き換えない |
| `mergeable_state` が `unknown` | GitHub が計算中なので、少し待って読み直す |

## 3. 完了条件を確かめる

- PR の本文の完了条件を 1 つずつ、実際の状態（差分・確認の結果）と照らします。満たしたものに `[x]` を付けます。
- 満たしていないものは、満たすか、「未対応」に理由を書きます。満たしていないものにチェックを付けません。

## 4. 過不足を追記する

PR の本文の最後（完了条件の後）に追記します。

```markdown
## 過不足

### 方針からの変更点

- <対応方針から変えたことと、その理由。なければ「なし」>

### 追加した項目

- <対応方針になかったが、やったこと>

### 未対応

- <やらなかったこと・確かめられなかったことと、その理由。引き継ぐ Issue があれば番号>
```

- 会話で決めたことで、PR に残っていないものがあれば、「決めたこと」として足します（`CONTRIBUTING.md` の「決めたことの残し方」）。
- 未対応の項目のうち、後でやるものは、Issue の起票を提案します（`issue`）。
- 追記する内容をユーザーに見せてから、本文を更新します。

```bash
gh api repos/{owner}/{repo}/pulls/<PR番号> --jq .body > <本文のファイル>   # 今の本文を取り出して編集する
gh api -X PATCH repos/{owner}/{repo}/pulls/<PR番号> -F body=@<本文のファイル> --jq .html_url
```

本文のファイルは、リポジトリの外（一時的なディレクトリなど）に置きます。

## 5. Ready for review にする

ユーザーに頼まれたら、使えるものを上から使います。

1. `gh pr ready <PR番号>`
2. GraphQL の `markPullRequestReadyForReview`

   ```bash
   gh api graphql -f id="$(gh api repos/{owner}/{repo}/pulls/<PR番号> --jq .node_id)" -f query='
     mutation($id: ID!) {
       markPullRequestReadyForReview(input: {pullRequestId: $id}) { pullRequest { isDraft } }
     }'
   ```

3. どちらも使えなければ、ユーザーに、PR の画面の「Ready for review」を押してもらいます。

- レビュアーの指定などは、リポジトリの文書に従います。
- マージは、レビューを経て人が行います。マージされると Issue は自動で閉じます。その Issue に親 Issue があり、子 Issue がすべて閉じたら、親を手で閉じることを伝えます（`CONTRIBUTING.md` の「レビュー依頼とマージ」）。

## やらないこと

- 頼まれていないのに Ready for review にする
- PR をマージする
- 満たしていない完了条件にチェックを付ける
- CI の失敗やコンフリクトを残したまま Ready for review にする
- 過不足を書かずに Ready for review にする
