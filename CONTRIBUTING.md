# 共通の開発フロー

KyoeiSSG のリポジトリに共通する開発フロー（Issue・マイルストーン・ブランチ・コミット・PR）です。
リポジトリごとに決める項目は、各リポジトリの文書に書きます（「[リポジトリごとに決める項目](#リポジトリごとに決める項目)」）。

このリポジトリは公開されています。社内の情報は、この文書にも、このリポジトリの Issue・PR・コミットにも書きません（「[公開リポジトリに書かないもの](#公開リポジトリに書かないもの)」）。

```mermaid
flowchart LR
  A[Issue を起票] --> B{PR 1 本で<br>収まる?}
  B -- いいえ --> C[子 Issue に分ける]
  C --> D
  B -- はい --> D[着手<br>マイルストーン・予定日<br>+ ブランチ + ドラフト PR]
  D --> E[作業]
  E --> F[過不足を追記<br>Ready for review]
  F --> G[レビュー・マージ<br>Issue が閉じる]
```

## Issue

### 起票

作業（コード・文書・設定）は、Issue に紐付けます。Issue がなければ、作業を始める前に起票します。

種類は Issue Type で表します。ラベルは種類には使いません（領域などの補助の分類に使うかは、リポジトリごとに決めます）。

| Issue Type | 使うとき |
|---|---|
| Task | 課題・作業・検討など、下の 2 つ以外 |
| Feature | 機能の追加・改善の要望 |
| Bug | 不具合 |

本文は、次の 4 つの見出しで書きます。

| 見出し | 書くこと |
|---|---|
| 現状 | いまどうなっているか |
| 課題・問題 | 何が困るか、なぜ対応が必要か |
| 期待値 | どうなっていれば解決といえるか |
| メモ | 参考リンク、決めることの候補、補足など |

画面から起票するときは、Issue Type ごとの Issue フォーム（「[テンプレート](#テンプレート)」）を使います。Issue Type と 4 つの見出しが入ります。API などで起票するときも、同じ見出しで書き、Issue Type を付けます。

GitHub の機能で表せることは、本文に書かず、GitHub の機能で表します。

| 表すこと | 使う機能 |
|---|---|
| 種類 | Issue Type |
| 親子 | Relationships の Parent issue（サブ Issue） |
| PR との紐付け | Development 欄 |
| 着手の順番（A が済まないと B に着手できない） | Relationships の Blocked by / Blocking |
| 入れるリリース | マイルストーン |
| 予定日、PR がない Issue の実績の日付 | Issue Field（「[予定日と実績](#予定日と実績)」） |

### 親 Issue と子 Issue

PR 1 本に収まらない Issue は、子 Issue（サブ Issue）に分けます。次のどれかに当てはまるときも、分けることを勧めます。

- 複数人で分担する
- 1 つのリリースに収まらない
- 独立した領域にまたがる

階層は、親 → 子の 1 段までにします（子の下に子を作りません）。子 Issue は、PR 1 本で閉じる大きさにします。

| | 親 Issue | 子 Issue（親がない Issue も同じ） |
|---|---|---|
| ブランチ・ドラフト PR | 作らない | 作る |
| マイルストーン | 付けない | 付ける |
| 閉じ方 | すべての子が閉じたら、手で閉じる | PR のマージで、自動で閉じる |

### 予定日と実績

予定日と、PR がない Issue の実績の日付は、組織の Issue Field（組織のすべてのリポジトリの Issue で使えるフィールド）に入れます。

| 表すこと | Issue Field | 入れる Issue | 入れるとき |
|---|---|---|---|
| 開始予定日 | `Start date` | 子 Issue（親がなければその Issue） | マイルストーンを付けるとき（遅くとも、着手するとき） |
| 完了予定日 | `Target date` | 子 Issue（親がなければその Issue） | マイルストーンを付けるとき（遅くとも、着手するとき） |
| 実績の開始日 | `Actual start date` | PR がない Issue | 作業を始めたとき |
| 実績の完了日 | `Actual end date` | PR がない Issue | Issue を閉じるとき |

- PR がある Issue の実績は、PR で表します（ドラフト PR を作った日時から、マージした日時まで）。`Actual start date`・`Actual end date` は入れません（二重に持たないため）。
- PR がない Issue は、リポジトリの外の作業（設定の変更など）だけで閉じる Issue です。作業ブランチとドラフト PR を作らず、作業を終えたら手で閉じます。対象外（Not planned・重複）で閉じる Issue には、実績を入れません。
- 親 Issue には、予定日も実績も入れません（子 Issue から分かるため。マイルストーンと同じ理由です）。
- 予定を変えたときは、`Start date`・`Target date` を書き換えます（前の値は、Issue の履歴に残ります）。

### 決めたことの残し方

対応方針や決定事項は、PR を作る前は Issue のコメントに、PR を作った後は PR に残します。Issue の本文は書き直しません（いつ決まったかが残り、本文を書き直さずに済むため）。

## マイルストーン

- マイルストーンは、リリースの単位です。
- 名前は、バージョン番号（`vX.Y.Z`）にします。リリースにタグや GitHub Release を付けるときは、同じ名前にします。
- 説明の 1 行目に、テーマ（そのリリースで何ができるようになるか）を書きます。
- 子 Issue（親がなければその Issue）に付けます。親 Issue と PR には付けません（マイルストーンの進捗を二重に数えないため）。
- 遅くとも、着手するときには付けます。

## ブランチ

- 作業ブランチは、子 Issue（親がなければその Issue）ごとに作ります。
- 名前は `{Issue番号}/{英語の短い説明}` にします（例: `2/common-dev-flow`）。説明は、小文字のケバブケースで書きます。
- 既定のブランチから作ります。スタック PR にするときは、マージ先にする作業ブランチから作ります（「[マージ先とスタック PR](#マージ先とスタック-pr)」）。
- Issue の Development 欄から作ります。ブランチが Issue に紐付き、そのブランチから作った PR も、自動で Issue に紐付きます。
  - 画面: Issue の Development 欄の「Create a branch」で、名前と作成元のブランチを指定します。
  - コマンド: `gh issue develop {Issue番号} --name {ブランチ名} --base {作成元のブランチ} --checkout`（API では GraphQL の `createLinkedBranch`）。
- git で作ったブランチの PR は、Issue に紐付きません。PR の Development 欄から、手で紐付けます。

## コミット

- コミットメッセージは、日本語で書きます。Conventional Commits の型（`feat:` など）と Issue 番号は付けません。
- 1 コミット 1 論点にします。関係のない整形や名前の変更を混ぜません。

## Pull Request

### 着手時のドラフト PR

着手したら、作業を始める前にドラフト PR を作ります。

1. Issue の Development 欄から作業ブランチを作り（「[ブランチ](#ブランチ)」）、空のコミットを push します（差分がないと PR を作れないため）。

   ```sh
   gh issue develop 2 --name 2/common-dev-flow --base main --checkout
   git commit --allow-empty -m "作業開始"
   git push -u origin 2/common-dev-flow
   ```

2. ドラフト PR を作り、PR テンプレート（「[テンプレート](#テンプレート)」）に沿って、対応方針・影響範囲・完了条件を書きます。
   - Issue とは Development 欄で紐付けます（Development 欄から作ったブランチなら、自動で紐付きます）。本文に関連 Issue は書きません。
   - 完了条件は、`- [ ]` のチェックリストで書きます。
3. ドラフトの間に、対応方針と完了条件を検討します。決まったことは PR に残します。

### マージ先とスタック PR

- 作業ブランチの PR のマージ先は、リポジトリの既定のブランチにします。
- 既定でないブランチへの PR は、スタック PR（他の作業ブランチをマージ先にする PR）にします。スタックの大元の PR のマージ先は、既定のブランチにします。
- 長く使うブランチどうしのマージ（リリースなど）は、リポジトリごとのブランチの構成で決めます。

### レビュー依頼とマージ

- 作業が終わったら、PR に過不足（方針からの変更点、追加・未対応の項目）を追記してから、Ready for review にします。
- PR をマージすると、Issue は自動で閉じます。親 Issue は、すべての子 Issue が閉じたら手で閉じます。

## テンプレート

Issue フォームと PR テンプレートは、このリポジトリに置き、組織の既定として使います。

| ファイル | 内容 |
|---|---|
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Issue フォーム（Task / Feature / Bug）。空の Issue は作れないようにしています |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | PR テンプレート（対応方針 / 影響範囲 / 完了条件） |

- 各リポジトリには、自前のテンプレートを置きません。リポジトリに自前の `.github/ISSUE_TEMPLATE/` があると、組織の既定の Issue フォームは 1 つも使われません（PR テンプレートも同じです）。
- リポジトリ固有のこと（PR で確かめることなど）は、テンプレートに入れず、各リポジトリの文書に書きます。
- Issue を Project に自動で追加するときは、Project の組み込みのワークフロー（Auto-add to project）を使います。Issue フォームの `projects:` は使いません（このリポジトリには Project の番号を書かないため）。Auto-add to project なら、フォーム以外（API など）で起票した Issue も追加されます。

## Claude Code のスキル

この文書の手順を Claude Code に守らせるスキルを、このリポジトリに Claude Code のプラグイン `dev-flow` として置いています。スキルには手順だけを書き、決まりは書き写していません。共通の決まりはこの文書から、リポジトリごとに決める項目は各リポジトリの文書から読みます。

| スキル | 呼び方 | 使うとき |
|---|---|---|
| [`issue`](skills/issue/SKILL.md) | `/dev-flow:issue` | Issue を起票する、子 Issue に分ける |
| [`start`](skills/start/SKILL.md) | `/dev-flow:start` | 着手する（マイルストーン、作業ブランチ、ドラフト PR） |
| [`commit`](skills/commit/SKILL.md) | `/dev-flow:commit` | コミットして push する |
| [`ready`](skills/ready/SKILL.md) | `/dev-flow:ready` | 過不足を追記して、Ready for review にする |

呼び方を書かなくても、依頼に合うスキルを Claude Code が使います。

### 各リポジトリで使う

リポジトリの `.claude/settings.json` に次を書いて、コミットします。このリポジトリが、マーケットプレイス `kyoeissg` になります（[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)）。

```json
{
  "extraKnownMarketplaces": {
    "kyoeissg": {
      "source": { "source": "github", "repo": "KyoeiSSG/.github" }
    }
  },
  "enabledPlugins": {
    "dev-flow@kyoeissg": true
  }
}
```

この設定だけでは、プラグインはインストールされません。使う人が、それぞれインストールします。

| 使う場所 | インストールのしかた |
|---|---|
| 手元（CLI・デスクトップアプリ） | リポジトリを信頼すると、マーケットプレイス `kyoeissg` が追加されます。そのあと、リポジトリで `claude plugin install dev-flow@kyoeissg --scope project` を 1 回実行します |
| Claude Code on the web | リポジトリの設定のマーケットプレイスは使われません。claude.ai の設定のプラグインで、「Add」→「Add marketplace」から `KyoeiSSG/.github` を追加し、`dev-flow` をインストールします。次に始めるセッションから使えます |

- このリポジトリの既定のブランチにマージした変更は、マーケットプレイスを更新すると届きます（`/plugin marketplace update kyoeissg`）。公式以外のマーケットプレイスは、既定では自動で更新されません。
- スキルが使う `CONTRIBUTING.md` は、インストールしたプラグインに含まれる版です（プラグインのルートを、このリポジトリのルートにしているため）。スキルと決まりの版は、いつも同じです。

## リポジトリごとに決める項目

次の項目は、各リポジトリの README（AI エージェント向けの決まりは AGENTS.md / CLAUDE.md）に書きます。この文書の決まりは書き写さず、この文書を参照します。Claude Code のスキル（「[Claude Code のスキル](#claude-code-のスキル)」）も、これらの項目を各リポジトリの文書から読みます。書いていない項目は、スキルがユーザーに確認します。

| 項目 | 例 |
|---|---|
| ブランチの構成 | 既定のブランチ、長く使うブランチ、デプロイとの対応 |
| マイルストーン・リリース | マイルストーンを作る単位（マイナーバージョンごとなど）、説明の 2 行目以降、期日、タグ・GitHub Release の手順 |
| ラベル | 領域などの補助の分類 |
| Projects | 追加先（Auto-add to project の設定）、時期が決まっていないものの置き場所 |
| PR | マージの方法（マージコミット / squash）、レビューの決まり、手元で通すコマンド・CI |
| デプロイ | デプロイ先、デプロイのきっかけ |

## 公開リポジトリに書かないもの

このリポジトリ（`KyoeiSSG/.github`）は公開されていて、誰でも読めます。このリポジトリのファイル（この文書・テンプレート・スキル）と、Issue・PR・コミットには、次のものを書きません。必要なものは、各リポジトリに書きます。

- 環境の ID・URL（クラウドのプロジェクト、サービスアカウント、デプロイ先など）
- 社内のドメイン・メールアドレス
- 業務の内容
- Projects の名前・番号

秘密情報（API キー・秘密鍵など）は、どのリポジトリにも書きません。
