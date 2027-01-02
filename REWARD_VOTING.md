# Reward Voting Workflow

## 決定フロー

1. Work Submission Issueを作成する。
2. Issue上でWorkについて議論する。
3. 該当Domain TeamがReward Proposalを登録する。
4. 投票開始アクションを実行する。
5. Snapshotの確定後にVoteを開始する。
6. 投票期間終了後に集計し、結果を記録する。

## Reward Proposal

議論後、該当Domain TeamのメンバーがIssueに次の形式でコメントします。

```text
/reward-vote propose JPY 10000
```

- 通貨コードは英大文字3文字で指定します。
- 金額は0より大きい数値で指定します。小数は最大6桁です。
- Domain Teamのメンバー以外による提案登録は拒否されます。
- 複数の提案が登録された場合、投票開始前に登録された最新の提案を使用します。
- 提案は `reward-votes/proposals/` に個別のJSON記録として保存されます。
- 投票開始後にReward Proposalを変更することはできません。

## 投票開始

Reward Proposalの登録後、該当Domain TeamのメンバーがIssueに次のコメントを投稿します。

```text
/reward-vote open
```

このアクションが次の処理を一括して実行します。

1. 有効なReward Proposalが存在することを検証する。
2. 投票資格者とProject累積Contributionを取得する。
3. 投票開始時点のContribution Snapshotを作成する。
4. Snapshot PRを作成する。
5. Snapshot PRを自動マージする。
6. main上のマージ済みSnapshotを読み直して検証する。
7. Reward ProposalとSnapshotを参照するVote記録を作成する。
8. 投票受付を開始し、Issueに通知する。

Snapshot PRの作成、マージ、検証のいずれかが失敗した場合、Vote記録は作成せず、投票受付も開始しません。既存の投票資格、Contributionウェイト、14日間の投票期間、定足数、可決条件は変更しません。

## GitHub Appの権限

Reward Proposal登録とSnapshot PRの作成・マージには、`ORG_APP_ID` と `ORG_APP_PRIVATE_KEY` で認証するGitHub AppのInstallation Tokenを使用します。通常の投票受付と締切集計は従来どおり `GITHUB_TOKEN` を使用します。Snapshot PRの作成・マージはGitHub App Tokenで行うため、リポジトリ設定の「Allow GitHub Actions to create and approve pull requests」には依存しません。

GitHub Appには次の権限を付与し、Mine-Sweeper-OrganizationへのInstallationにも反映してください。

| Scope | Permission |
|---|---|
| Repository: Contents | Read and write |
| Repository: Issues | Read and write |
| Repository: Pull requests | Read and write |
| Organization: Members | Read-only |

GitHub AppのInstallationがGovernanceリポジトリにアクセスできることも確認してください。

ブランチ保護で必須レビューや必須チェックが設定されている場合、それらを満たさないSnapshot PRは自動マージされません。その場合はVoteを開始せず、Workflowが失敗理由をIssueに通知します。
