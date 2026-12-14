---
name: issue
description: KyoeiSSG の共通の開発フローに沿って、GitHub の Issue を起票する。「Issue にして」「起票して」「課題として残して」と言われたとき、Issue のない作業に手を付けようとしていると気づいたとき、PR 1 本に収まらない Issue を子 Issue に分けるときに使う。重複の確認、Issue Type、本文の 4 つの見出し、親子・Blocked by・Relates to・マイルストーン・予定日（Issue Field）を扱う。
---

# Issue の起票

起票は、他の人にも見える操作です。**起票するものをまとめて見せ、承認を得てから起票します。**

```
1. 決まりを読む
2. 依頼を整理する（何を・なぜ・PR 1 本に収まるか）
3. 重複を確かめる
4. Issue Type・本文・付けるものを決める
5. まとめて見せる → 承認を待つ
6. 起票して報告する
```

## 1. 決まりを読む

このスキルには手順だけを書いています。決まりは書き写していないので、始める前に次を読みます。

- 共通の決まり: このプラグインの `${CLAUDE_PLUGIN_ROOT}/CONTRIBUTING.md` の「Issue」「マイルストーン」「公開リポジトリに書かないもの」（読めなければ https://github.com/KyoeiSSG/.github/blob/main/CONTRIBUTING.md ）
- リポジトリごとに決める項目: 作業するリポジトリの AGENTS.md / CLAUDE.md と、そこから参照される文書（README など）の、ラベル・Projects・マイルストーン

リポジトリの文書に項目が見つからないときは、推測で決めずにユーザーに確認します。リポジトリの文書と共通の決まりが食い違うときは、どちらかに黙って従わず、食い違いを伝えて確認します。

GitHub の操作は、できるだけ REST（`gh api`）で書いています。`gh issue` や GraphQL が使えない環境（Claude Code on the web など）でも動くためです。パスの `{owner}/{repo}` は、`gh` がカレントディレクトリのリポジトリから埋めます。

## 2. 依頼を整理する

- 依頼や会話から、「何を」「なぜ」を一文ずつにします。
- PR 1 本で閉じる大きさかを見ます。収まらなければ、親 Issue と子 Issue に分けます（`CONTRIBUTING.md` の「親 Issue と子 Issue」）。子の下に子は作りません。
- 親 Issue は 1 つのリリースに収めます。1 つのリリースに収まらなければ、親 Issue（リリース項目）を分けます。
- 既にある Issue を子 Issue に分けるときは、親を新しく起票せず、その Issue を親にします。
- リポジトリの文書に、時期が決まっていないものの置き場所（Projects など）が決まっていれば、Issue にするか、そちらに置くかも確かめます。
- 依頼から読み取れることは聞き返しません。読み取れず、成果物が大きく変わることだけを、手順 5 でまとめて聞きます。

## 3. 重複を確かめる

起票する前に、同じものがないかを確かめます。キーワードは 2〜3 通り（機能の名前・画面の名前・症状など）で探します。

```bash
gh api -X GET search/issues -F q='repo:{owner}/{repo} is:issue <キーワード> in:title,body' \
  --jq '.items[] | "#\(.number)\t\(.state)\t\(.title)"'
```

| 見つかったもの | すること |
|---|---|
| 開いている Issue | 起票しない。足すことがあれば、その Issue へのコメントを提案する（本文は書き直さない。`CONTRIBUTING.md` の「決めたことの残し方」） |
| 閉じた Issue | 同じものの続きや再発なら、新しく起票し、Relationships の `Relates to` で元の Issue と紐付ける（関係の説明が必要なときだけ「メモ」に補足を書く） |

## 4. Issue Type・本文・付けるものを決める

### Issue Type

`CONTRIBUTING.md` の「起票」の表で、Task / Feature / Bug から 1 つ選びます。

### タイトル

リポジトリの文書に決まりがあれば従います。なければ、何をするかが分かる短い日本語にします（例: 「Claude Code の共通スキルを置く」）。

### 本文

`CONTRIBUTING.md` の「起票」の 4 つの見出し（現状 / 課題・問題 / 期待値 / メモ）で書きます。

```markdown
## 現状

## 課題・問題

## 期待値

## メモ
```

- 親子・関連 Issue・PR との紐付け・着手の順番・入れるリリースは、本文に書かず、GitHub の機能で表します（`CONTRIBUTING.md` の「起票」）。
- 起票した後に変わっていくこと（紐付けた Issue・PR の状態、作業の経過、決めたこと）は、本文に書きません（`CONTRIBUTING.md` の「起票」）。
- 会話を見ていない人が読んでも分かるように書きます。日付は `YYYY-MM-DD` で書きます。
- 決めることがあれば、「メモ」に候補を書きます（決めるのはドラフト PR の対応方針で）。
- 公開リポジトリ（`gh api repos/{owner}/{repo} --jq .visibility` が `public`）では、`CONTRIBUTING.md` の「公開リポジトリに書かないもの」を書きません。
- 本文は、リポジトリの外（一時的なディレクトリなど）のファイルに書きます。

### 付けるもの

| 付けるもの | 決め方 |
|---|---|
| Issue Type | 上の「Issue Type」 |
| 親 Issue | 子 Issue なら、その親 |
| Blocked by | 先に済まないと着手できない Issue。親子にはしない |
| Relates to | 親子でも着手の順番でもない関連 Issue（続き・再発の元になった閉じた Issue を含む） |
| マイルストーン | 入れるリリースが決まっていれば、親 Issue（親がなければその Issue）に付ける。子 Issue には付けない（親が別のリポジトリにある子 Issue は、親がない Issue と同じに扱い、付ける）。決まっていなければ、着手するとき（`start`。親 Issue は最初の子 Issue に着手するとき）に付ける。既にある親 Issue に子 Issue を足すときは、親 Issue のマイルストーンを確かめる（閉じた親 Issue には足さず、新しいリリース項目にする） |
| 予定日（Issue Field の `Start date`・`Target date`） | 入れるリリースが決まっていれば、子 Issue（親がなければその Issue）に入れる（`CONTRIBUTING.md` の「予定日と実績」）。親 Issue には入れない。決まっていなければ、着手するとき（`start`）に入れる |
| ラベル | リポジトリの文書で決めた、補助の分類だけ。種類には使わない |
| Projects | リポジトリの文書に従う（Auto-add to project で追加されるなら、何もしない） |

```bash
# 開いているマイルストーン
gh api 'repos/{owner}/{repo}/milestones?state=open' \
  --jq '.[] | "\(.number)\t\(.title)\t\((.description // "") | split("\n")[0])"'
```

## 5. まとめて見せる

起票するものを全部、1 回で見せて、承認を待ちます。

```text
1. [Task] <タイトル>
   親: #<番号> / Blocked by: #<番号> / Relates to: #<番号> / マイルストーン: <名前> / 予定日: <開始>〜<完了> / ラベル: なし
   本文:
   <全文>
```

- 重複の確かめ方（キーワード）と、見つかったものを添えます。
- 迷ったところ（Issue Type・親・マイルストーンなど）は、既定の判断と理由を書いたうえで確認します。

## 6. 起票して報告する

親を先に起票し、子は親の番号を使って付けます。

```bash
# 起票する（マイルストーン・ラベルがなければ、その行を外す）
gh api repos/{owner}/{repo}/issues \
  -f title='<タイトル>' \
  -F body=@<本文のファイル> \
  -f type='<Task / Feature / Bug>' \
  -F milestone=<マイルストーンの番号> \
  -f 'labels[]=<ラベル>' \
  --jq '{number, id, node_id, html_url, type: .type.name}'

# 親 Issue に、子 Issue として付ける（sub_issue_id は子の id。番号ではない）
gh api repos/{owner}/{repo}/issues/<親の番号>/sub_issues -F sub_issue_id=<子の id>

# Blocked by を付ける（issue_id は、先に済ませる Issue の id）
gh api repos/{owner}/{repo}/issues/<番号>/dependencies/blocked_by -F issue_id=<先に済ませる Issue の id>

# Relates to を付ける（REST API がないため GraphQL を使う。id は node_id）
gh api graphql -f issue='<Issue の node_id>' -f related='<関連 Issue の node_id>' -f query='
  mutation($issue: ID!, $related: ID!) {
    addRelatesTo(input: {issueId: $issue, relatedIssueId: $related}) {
      issue { number }
    }
  }'
```

- Issue の id は `gh api repos/{owner}/{repo}/issues/<番号> --jq .id`、node_id は `--jq .node_id` で分かります（別のリポジトリの Issue なら、`{owner}/{repo}` の代わりにそのリポジトリを指定します）。
- GraphQL が使えない（拒否される）環境では、ユーザーに、Issue のサイドバーの Relationships（Relates to）から紐付けてもらいます。

予定日は、起票した後に Issue Field に入れます。Issue Field は組織のものなので、ID を組織から取ります。

```bash
# 組織の Issue Field の ID と名前
gh api orgs/{owner}/issue-fields -H 'X-GitHub-Api-Version: 2026-03-10' --jq '.[] | "\(.id)\t\(.name)"'

# 値を入れる（指定したフィールドだけが変わる。PUT はすべての値を置き換えるので使わない）
gh api -X POST repos/{owner}/{repo}/issues/<番号>/issue-field-values \
  -H 'X-GitHub-Api-Version: 2026-03-10' --input - <<'JSON'
{"issue_field_values": [
  {"field_id": <Start date の ID>, "value": "YYYY-MM-DD"},
  {"field_id": <Target date の ID>, "value": "YYYY-MM-DD"}
]}
JSON

# 入った値を確かめる
gh api repos/{owner}/{repo}/issues/<番号>/issue-field-values -H 'X-GitHub-Api-Version: 2026-03-10'
```

- 組織の Issue Field を読めない・値を入れられない（拒否される）環境では、ユーザーに、Issue のサイドバーの Issue Field から入れてもらいます。

- 起票したら、番号・URL・Issue Type・親・Blocked by・Relates to・マイルストーン・予定日を一覧で報告します。Issue Type が付いていなければ（`type` が `null`）、そのことも報告します。

## やらないこと

- 承認を得ずに起票する
- 重複を確かめずに起票する
- 親子・関連 Issue・PR との紐付け・着手の順番・入れるリリースを、本文に書く
- 紐付けた Issue・PR の状態や、作業の経過を、本文に書く
- 子 Issue の下に子 Issue を作る
- 子 Issue にマイルストーンを付ける（親が別のリポジトリにある子 Issue を除く）
- 親 Issue に予定日を入れる
- 種類をラベルで表す
- 本文のファイルをリポジトリに置く
