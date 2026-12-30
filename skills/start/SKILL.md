---
name: start
description: KyoeiSSG の共通の開発フローに沿って、Issue の作業に着手する。マイルストーンと予定日（Issue Field）の確認、Issue に紐付いた作業ブランチ、空のコミット、ドラフト PR、Issue との紐付けの確認までを行う。PR がない Issue では、実績の日付（Issue Field）を扱う。「着手して」「対応開始」「この Issue の作業を始めて」「ブランチを切って」「ドラフト PR を作って」と言われたときに使う。
---

# 着手（作業ブランチとドラフト PR）

`CONTRIBUTING.md` の「着手時のドラフト PR」を、順に進めます。作業（コード・文書の変更）は、ドラフト PR を作ってから始めます。

```
1. 決まりを読む
2. Issue を確かめる（子 Issue か・マイルストーン（子 Issue なら親 Issue の）・予定日・既にあるブランチ）
3. 作成元とブランチ名を決める → 確認
4. Issue に紐付く方法で、作業ブランチを作る
5. 空のコミットを push する
6. ドラフト PR を作る
7. Issue に紐付いたかを確かめて、報告する
```

## 1. 決まりを読む

このスキルには手順だけを書いています。決まりは書き写していないので、始める前に次を読みます。

- 共通の決まり: このプラグインの `CONTRIBUTING.md`（Claude Code では `${CLAUDE_PLUGIN_ROOT}/CONTRIBUTING.md`、Antigravity ではこのスキルからの相対パス `../../CONTRIBUTING.md`）の「予定日と実績」「マイルストーン」「ブランチ」「Pull Request」（読めなければ https://github.com/KyoeiSSG/.github/blob/main/CONTRIBUTING.md ）
- リポジトリごとに決める項目: 作業するリポジトリの AGENTS.md / CLAUDE.md と、そこから参照される文書（README など）の、ブランチの構成・マイルストーン・PR

リポジトリの文書に項目が見つからないときは、推測で決めずにユーザーに確認します。リポジトリの文書と共通の決まりが食い違うときは、どちらかに黙って従わず、食い違いを伝えて確認します。

GitHub の操作は、できるだけ REST（`gh api`）で書いています。`gh issue` や `gh pr`、GraphQL が使えない環境（Claude Code on the web など）でも動くためです。パスの `{owner}/{repo}` は、`gh` がカレントディレクトリのリポジトリから埋めます。

## 2. Issue を確かめる

```bash
gh api repos/{owner}/{repo}/issues/<番号> \
  --jq '{number, title, state, type: .type.name, milestone: .milestone.title, sub_issues: .sub_issues_summary.total, parent: .parent_issue_url}'
```

| 確かめること | 当てはまったら |
|---|---|
| 閉じている | 止めて報告する |
| 子 Issue がある（`sub_issues` が 1 以上） | 親 Issue なので、ブランチと PR は作らない。どの子 Issue に着手するかを確認する |
| 同じリポジトリに親 Issue がある（子 Issue） | マイルストーンは、親 Issue で確かめる（次の行を、親 Issue に当てはめる）。子 Issue には付けない |
| マイルストーンがない（子 Issue なら、親 Issue に） | 候補を見せて、付けるかを確認する（遅くとも、親 Issue は最初の子 Issue に着手するとき、親がない Issue は着手するときに付ける決まり）。付けるのは、親 Issue（親がなければその Issue。親が別のリポジトリにあれば、その Issue）。リポジトリにマイルストーンが 1 つもなければ、付けずに進め、報告に書く |
| 子 Issue にマイルストーンが付いている（親が同じリポジトリにある） | 親 Issue に移して子 Issue から外すかを確認する。親 Issue に別のマイルストーンが付いていれば、どちらにするかを確認する |
| 予定日（Issue Field の `Start date`・`Target date`）がない | 開始予定日と完了予定日を確認して入れる（遅くとも着手するときに入れる決まり）。開始予定日の候補は今日 |
| リポジトリの外の作業（設定の変更など）だけで閉じる、PR がない Issue | 作業ブランチと PR を作らない（手順 3〜7 を飛ばす）。作業を始める日を `Actual start date` に入れ、作業を終えたら `Actual end date` を入れて Issue を閉じるよう、報告に書く |
| 既に作業ブランチ・PR がある | 新しく作らずに報告する |

```bash
# 親 Issue（parent が同じリポジトリの URL のとき）のマイルストーン
gh api <parent の URL> --jq '{number, title, milestone: .milestone.title}'

# マイルストーンの候補と、付け方（子 Issue なら、<番号> は親 Issue の番号）
gh api 'repos/{owner}/{repo}/milestones?state=open' --jq '.[] | "\(.number)\t\(.title)"'
gh api -X PATCH repos/{owner}/{repo}/issues/<番号> -F milestone=<マイルストーンの番号> --jq .milestone.title

# 子 Issue からマイルストーンを外す（-F milestone= では null にできない）
gh api -X PATCH repos/{owner}/{repo}/issues/<番号> --input - <<< '{"milestone": null}' --jq .milestone

# 予定日・実績の日付（Issue Field の値）
gh api repos/{owner}/{repo}/issues/<番号>/issue-field-values -H 'X-GitHub-Api-Version: 2026-03-10'

# 組織の Issue Field の ID と名前（値を入れるときに使う）
gh api orgs/{owner}/issue-fields -H 'X-GitHub-Api-Version: 2026-03-10' --jq '.[] | "\(.id)\t\(.name)"'

# Issue Field に値を入れる（指定したフィールドだけが変わる。PUT はすべての値を置き換えるので使わない）
gh api -X POST repos/{owner}/{repo}/issues/<番号>/issue-field-values \
  -H 'X-GitHub-Api-Version: 2026-03-10' --input - <<'JSON'
{"issue_field_values": [
  {"field_id": <Start date の ID>, "value": "YYYY-MM-DD"},
  {"field_id": <Target date の ID>, "value": "YYYY-MM-DD"}
]}
JSON

# 既にあるブランチ・PR
git ls-remote --heads origin '<番号>/*'
gh api 'repos/{owner}/{repo}/issues/<番号>/timeline?per_page=100' \
  --jq '.[] | select(.event == "connected" or .event == "cross-referenced") | "\(.event)\t\(.source.issue.html_url // "")"'
```

- 組織の Issue Field を読めない・値を入れられない（拒否される）環境では、ユーザーに、Issue のサイドバーの Issue Field から入れてもらいます。

## 3. 作成元とブランチ名を決める

- ブランチ名: `{Issue番号}/{英語の短い説明}`（`CONTRIBUTING.md` の「ブランチ」）。説明は小文字のケバブケースで、2〜4 語にします（例: `4/common-claude-skills`）。
- 作成元: 既定のブランチ（`gh api repos/{owner}/{repo} --jq .default_branch`）。スタック PR にするときは、マージ先にする作業ブランチです。作成元が、そのまま PR のマージ先になります。
- 未コミットの変更があれば、どうするか（新しいブランチに持ち越す・先に今のブランチでコミットする）を聞きます。

依頼で決まっていないものを、まとめて見せて確認します。

```text
Issue: #<番号> <タイトル>（マイルストーン: <名前>（子 Issue なら、親 Issue #<番号> の）、予定日: <開始>〜<完了>）
ブランチ名: <番号>/<説明>
作成元（PR のマージ先）: <ブランチ>
```

## 4. Issue に紐付く方法で、作業ブランチを作る

**`git switch -c` と `git push` では作りません。** git で作ったブランチの PR は、Issue に紐付かないためです（`CONTRIBUTING.md` の「ブランチ」）。使えるものを上から使います。

1. `gh issue develop`

   ```bash
   gh issue develop <番号> --name <ブランチ名> --base <作成元> --checkout
   ```

2. GraphQL の `createLinkedBranch`（`gh issue develop` は使えないが、`gh api graphql` は使える環境）

   ```bash
   repo_id=$(gh api repos/{owner}/{repo} --jq .node_id)
   issue_id=$(gh api repos/{owner}/{repo}/issues/<番号> --jq .node_id)
   oid=$(gh api repos/{owner}/{repo}/git/ref/heads/<作成元> --jq .object.sha)
   gh api graphql -f repo="$repo_id" -f issue="$issue_id" -f oid="$oid" -f name='<ブランチ名>' -f query='
     mutation($repo: ID!, $issue: ID!, $oid: GitObjectID!, $name: String!) {
       createLinkedBranch(input: {repositoryId: $repo, issueId: $issue, oid: $oid, name: $name}) {
         linkedBranch { ref { name } }
       }
     }'
   git fetch origin <ブランチ名>
   git switch -c <ブランチ名> FETCH_HEAD
   ```

3. どちらも使えない環境（GraphQL が拒否される環境など）では、ユーザーに、Issue の Development 欄の「Create a branch」から、ブランチ名と作成元を指定して作ってもらいます。作ってもらったら、2 の最後の 2 行と同じく、取得して切り替えます。

- 1 が使えない（コマンドがない・拒否される）ときは 2、2 も使えないときは 3 に進みます。ネットワークのエラーなら、進まずに再試行します。
- 同じ名前のブランチが既にあるときは、作らずに報告します。

## 5. 空のコミットを push する

差分がないと PR を作れないためです。コミットメッセージは「作業開始」です（`CONTRIBUTING.md` の「着手時のドラフト PR」）。

```bash
git commit --allow-empty -m "作業開始"
git push -u origin <ブランチ名>
```

## 6. ドラフト PR を作る

- マージ先: 手順 3 の作成元
- タイトル: 既定は Issue のタイトル
- 本文: PR テンプレートの見出し（対応方針 / 影響範囲 / 完了条件）で書きます。テンプレートは、リポジトリに `.github/pull_request_template.md` があればそれ、なければ組織の既定（このプラグインの `.github/pull_request_template.md`。Claude Code では `${CLAUDE_PLUGIN_ROOT}/.github/pull_request_template.md`、Antigravity ではこのスキルからの相対パス `../../.github/pull_request_template.md`）です。

本文の書き方:

| 見出し | 書くこと |
|---|---|
| 対応方針 | どう解決するか。Issue やそのコメントで既に決まったことは「決まっていたこと」として書く。決めることは、候補（案 A / 案 B …）と推奨の案、それぞれの利点・欠点を書く |
| 影響範囲 | 変更が影響する機能・画面・データ・リポジトリ |
| 完了条件 | `- [ ]` のチェックリスト。何がそろえば閉じられるか |

- 本文に関連 Issue（`Closes #番号` など）は書きません。Issue とは Development 欄で紐付けます。
- PR にマイルストーンは付けません（`CONTRIBUTING.md` の「マイルストーン」）。ラベルなどは、リポジトリの文書に従います。
- 公開リポジトリでは、`CONTRIBUTING.md` の「公開リポジトリに書かないもの」を書きません。
- 本文は、リポジトリの外（一時的なディレクトリなど）のファイルに書きます。

```bash
gh api repos/{owner}/{repo}/pulls \
  -f title='<タイトル>' -f head='<ブランチ名>' -f base='<作成元>' \
  -F draft=true -F body=@<本文のファイル> \
  --jq '{number, html_url, draft}'
```

## 7. Issue に紐付いたかを確かめて、報告する

```bash
gh api 'repos/{owner}/{repo}/issues/<番号>/timeline?per_page=100' \
  --jq '.[] | select(.event == "connected" or .event == "disconnected" or .event == "cross-referenced") | "\(.created_at)\t\(.event)\t\(.source.issue.html_url // "")"'
```

- PR を作った時刻に `connected` があり、その後に `disconnected` がなければ、紐付いています。`connected` には PR が出ないので、同じ時刻の `cross-referenced` で、どの PR かを確かめます。
- イベントが 100 件を超えるときは、`&page=2` と続けて読みます。
- 紐付いていなければ、ユーザーに、PR の Development 欄から Issue を紐付けてもらいます（既にある PR を Issue に紐付ける API は、見つかっていません）。

報告すること:

- ブランチ名・作成元・PR の URL・Issue との紐付け・マイルストーン（付けた Issue）・予定日
- 次にすること: ドラフトのうちに、対応方針の「決めること」と完了条件を、ユーザーと決めます。決まったことは、PR の本文に「決めたこと」として、日付と選ばなかった案も添えて残します（`CONTRIBUTING.md` の「決めたことの残し方」）。

## やらないこと

- 親 Issue に、ブランチ・PR を作る
- `git switch -c` と `git push` で作業ブランチを作る（Issue に紐付かない）
- 同じ名前のブランチを上書きする
- PR の本文に関連 Issue を書く
- PR にマイルストーンを付ける
- 子 Issue にマイルストーンを付ける（親が別のリポジトリにある子 Issue を除く）
- 親 Issue に予定日を入れる
- PR がある Issue に、実績の日付（`Actual start date`・`Actual end date`）を入れる（実績は PR で表す）
- ドラフトでない PR を作る（Ready for review は `ready`）
