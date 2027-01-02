# Reward Voting Actions のセットアップ

## 現在の実装範囲

GitHub Actionsで次の3段階を実装しています。

1. `/reward-vote preflight`: Work種別に対応するDomain TeamとGovernment Teamの所属を照合し、投票資格候補者を表示します。
2. `/reward-vote snapshot`: 投票開始前の独立処理として、ProjectのContribution台帳と投票資格者を同一のmainコミットから読み込み、累積Contributionとウェイトを計算したスナップショットを作成するPull Requestを開きます。
3. `/reward-vote open` と投票コマンド: Snapshot PRのマージ後に14日間の投票を開始し、資格者の投票を受け付け、締切後に定足数・賛成率を集計して結果を記録します。

投票資格は次の両方に所属するメンバーです。

- `government-member`
- 該当する `domain-*` Team

コマンド実行者は、該当するDomain Teamのメンバーである必要があります。

**スナップショット作成と投票受付開始は別の処理です。** Snapshot PRを確認・マージした後、該当Domain Teamのメンバーが `/reward-vote open` をコメントすると投票が始まります。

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

Appは対象Organizationにインストールしてください。RepositoryのIssueコメント投稿とSnapshot PR作成にはWorkflowの `GITHUB_TOKEN` を使います。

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

## 4. Contribution Snapshotの作成

Work Submission Issueに対し、該当Domain Teamのメンバーが次をコメントします。

```
/reward-vote snapshot
```

Workflowは次の処理を行います。

1. Work SubmissionからProject Repository URLとWork種別を取得します。
2. GitHub APIでProjectの不変Repository IDを確認します。
3. `government-member` と該当Domain Teamの共通メンバーを、GitHub User IDで特定します。
4. Governanceの `main` のコミットSHAを固定し、そのコミットに含まれるProject台帳だけを読み込みます。
5. イベントの必須項目、Project ID、User ID、イベントID重複、数値を検証します。不整合があれば停止します。
6. 審査対象Work自身を参照するイベントを除外し、投票資格者ごとの累積Contributionを計算します。
7. 均等配分50%とContribution比例配分50%からウェイトを計算します。
8. 台帳コミットSHA、資格者、Contribution、ウェイト、除外イベントをJSONに保存し、Snapshot PRを作成します。

Snapshotは次のパスに作成されます。

`reward-votes/snapshots/issue-<Issue番号>.json`

同じIssueについて既存Snapshotがある場合、上書きせず停止します。Snapshot PRをレビュー・マージした後、その記録を投票ウェイトの確定値として使用します。

**このコマンドは投票受付を開始しません。** Snapshot PRのマージ後、次の「投票受付」で明示的に開始します。

## 5. 投票受付

Snapshot PRをマージした後、該当Domain TeamのメンバーがWork Submission Issueに次をコメントします。

```
/reward-vote open
```

WorkflowはSnapshotを検証し、開始時刻と14日後の締切を記録します。同じIssueで投票を再開始することはできません。

投票資格者は、本人のGitHubアカウントから次のいずれかをIssueにコメントします。

- 賛成: `/reward-vote yes`
- 反対: `/reward-vote no`
- 棄権: `/reward-vote abstain`

投票期間内であれば再投票で選択を変更できます。各投票コメントは別々のJSONイベントとして追記保存し、締切時点で各人の最新の投票を採用します。過去の投票記録は上書きしません。

Workflowは15分ごとに締切済み投票を確認し、投票終了から30分の処理猶予を置いて、定足数・賛成率を集計して結果JSONを保存します。猶予時間中も投票コメントの受付時刻が14日間の投票期間内であることを検証します。投票結果の記録はRewardの支払処理を実行しません。

記録先:
- 開始記録: `reward-votes/votings/issue-<Issue番号>.json`
- 投票履歴: `reward-votes/ballots/issue-<Issue番号>/`
- 結果: `reward-votes/results/issue-<Issue番号>.json`

投票履歴と結果はWorkflowがGovernanceの `main` に直接コミットします。投票履歴は追記専用です。

## 6. 投票ルール

- 投票期間：14日
- 定足数：投票資格者の2分の1以上（棄権を含み、無投票を含まない）
- 可決条件：賛成ウェイトが賛成・反対ウェイト合計の3分の2以上
- ウェイト：50%を投票資格者全員に均等配分し、50%をProject累積Contributionに比例配分
- Contributionが0のメンバーにも均等配分分のウェイトを付与
- 審査対象Work自身のContributionは、そのWorkの投票ウェイトから除外
- 投票開始時点で台帳と資格者をスナップショット化し、投票終了まで固定

算式と詳細は [DOMAIN_REVIEW.md](DOMAIN_REVIEW.md) を参照してください。

## 7. 動作確認

1. Work Submission Issueを作成します。
2. 該当Domain TeamのメンバーがIssueに `/reward-vote preflight` とコメントし、資格候補者を確認します。
3. 同じIssueに `/reward-vote snapshot` とコメントします。
4. Actionsが作成したSnapshot PRの内容を確認し、問題がなければマージします。
5. 該当Domain Teamのメンバーが `/reward-vote open` をコメントします。
6. Snapshotに記録された投票資格者が、上記コマンドで投票します。
7. 14日後の締切処理を待ち、Issueコメントと `reward-votes/results/` の結果記録を確認します。

Team slug、Appのインストール、Secrets、Project台帳が正しくない場合、Workflowは失敗します。
