# Reward Voting Actions のセットアップ

## 現在の実装範囲

GitHub Actionsによる投票資格候補者の事前確認を実装済みです。Contribution台帳のデータ構造もこのリポジトリ内に用意しています。

Issueコメントに次を投稿すると、Work種別に対応するDomain TeamとGovernment Teamの所属を照合します。

```
/reward-vote preflight
```

投票資格は次の両方に所属するメンバーです。

- `government-member`
- 該当する `domain-*` Team

コマンド実行者は、該当するDomain Teamのメンバーである必要があります。

**現時点では、preflightは資格候補者を表示するだけで、Contributionスナップショット作成、投票開始、投票受付、集計、Reward決定は行いません。** これらのWorkflowは台帳の運用確認後に段階的に実装します。

## 1. Organization Team

Organizationに次のTeamを用意してください。

- `government-member`: Government Member
- `domain-development`
- `domain-design`
- `domain-documentation`
- `domain-research`
- `domain-testing`
- `domain-infrastructure`
- `domain-maintenance`
- `domain-translation`
- `domain-coordination`

## 2. GitHub AppとActions Secrets

Actionsの標準 `GITHUB_TOKEN` にはOrganization Teamのメンバー一覧を読む権限がないため、OrganizationにインストールしたGitHub Appのトークンを使用します。

GitHub Appに次のOrganization権限を付与してください。

- **Members: Read-only**

AppをOrganizationにインストールし、次のRepository Actions secretsを登録します。

- `ORG_APP_ID`: GitHub App ID
- `ORG_APP_PRIVATE_KEY`: GitHub App private key（PEM）

Appは対象Organizationにインストールしてください。RepositoryのIssueコメント投稿には標準の `GITHUB_TOKEN` を使うため、AppにIssues書き込み権限は不要です。

## 3. Contribution台帳

台帳は `contributions/` 以下に保存します。

- ProjectはGitHub Repositoryの不変Repository IDで識別します。
- ContributorはGitHub User IDで識別し、loginを表示用に保存します。
- Project作成者にはProject作成時に100 Contributionを付与します。
- Reward由来のContributionはReward決定後に記録します。
- 各付与・訂正はイベント単位のJSONファイルとして追加し、既存イベントは変更しません。
- 台帳の変更はPull Request経由で行います。

Project登録時にRepository IDと作成者のGitHub User IDを確認してください。GitHub Repository APIは現在のRepository ownerを返しますが、必ずしもRepositoryを作成した個人を示すものではありません。作成者を確実に特定できない場合は、推測で初期Contributionを付与せず、本人確認可能な記録を添えて手動登録してください。

詳細は [contributions/README.md](contributions/README.md) を参照してください。

## 4. 投票ルール

- 投票期間：14日
- 定足数：投票資格者の2分の1以上（棄権を含み、無投票を含まない）
- 可決条件：賛成ウェイトが賛成・反対ウェイト合計の3分の2以上
- ウェイト：50%を投票資格者全員に均等配分し、50%をProject累積Contributionに比例配分
- Contributionが0のメンバーにも均等配分分のウェイトを付与
- 審査対象Work自身のContributionは、そのWorkの投票ウェイトから除外
- 投票開始時点で台帳と資格者をスナップショット化し、投票終了まで固定

算式と詳細は [DOMAIN_REVIEW.md](DOMAIN_REVIEW.md) を参照してください。

## 5. 動作確認

1. Work Submission Issueを作成します。
2. 該当Domain TeamのメンバーがIssueに `/reward-vote preflight` とコメントします。
3. ActionsがDomain TeamとGovernment Teamの所属を照合し、候補者一覧をIssueに記録します。

Team slug、Appのインストール、Secretsが正しくない場合、Workflowは失敗します。

## 6. 実装上の次の段階

台帳構造を用いたProject登録・Contributionイベント検証を整備した後、投票開始時スナップショット、投票受付、定足数・加重集計、確定結果の保存をWorkflowに追加します。投票処理は、台帳の不整合やContribution合計0を検出した場合に停止し、推測値で続行しません。
