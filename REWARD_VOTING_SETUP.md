# Reward Voting Actions のセットアップ

## 現在の実装範囲

この仕組みはGitHub Actionsで動作します。最初の段階では、Work Submission Issueに対する投票資格候補者の事前確認だけを行います。

Issueコメントに次を投稿すると起動します。

```
/reward-vote preflight
```

Work 種別から審査Domain Teamを判定し、次の両方に所属するGitHubアカウントを候補者として表示します。

- `government-members`
- 該当する `domain-*` Team

コマンド実行者は、該当するDomain Teamのメンバーである必要があります。

**この段階では投票を開始せず、Contributionウェイトの計算、投票受付、集計、Reward決定も行いません。** これらはDOMAIN_REVIEW.mdに記載された未決定事項が確定した後に実装します。

## 1. Organization Team

Organizationに次のTeamを用意してください。

- `government-members`: Government Member
- `domain-development`
- `domain-design`
- `domain-documentation`
- `domain-research`
- `domain-testing`
- `domain-infrastructure`
- `domain-maintenance`
- `domain-translation`
- `domain-coordination`

Domain Teamのslugは既存のWork Submission通知Workflowと一致させます。

## 2. GitHub AppとActions Secrets

Actionsの標準 `GITHUB_TOKEN` にはOrganization Teamのメンバー一覧を読む権限がないため、OrganizationにインストールしたGitHub Appのトークンを使用します。

GitHub Appに次のOrganization権限を付与してください。

- **Members: Read-only**

AppをOrganizationにインストールし、次のRepository Actions secretsを登録します。

- `ORG_APP_ID`: GitHub App ID
- `ORG_APP_PRIVATE_KEY`: GitHub App private key（PEM）

Appは対象Organizationにインストールしてください。RepositoryのIssueコメント投稿には標準の `GITHUB_TOKEN` を使うため、AppにIssues書き込み権限は不要です。

## 3. 動作確認

1. Work Submission Issueを作成します。
2. 該当Domain TeamのメンバーがIssueに `/reward-vote preflight` とコメントします。
3. ActionsがDomain TeamとGovernment Teamの所属を照合し、候補者一覧をIssueに記録します。

Team slug、Appのインストール、Secretsが正しくない場合、Workflowは失敗します。

## 4. 投票機能を有効にする前に必要な決定

- Project別累積Contributionの信頼できる記録元と確定条件
- Contributionウェイトの算式と、累積Contributionがないメンバーの基本ウェイト
- 投票の選択肢と集計方式
- 可決閾値、定足数、投票期間
- 棄権・無投票、利益相反、訂正・再投票の扱い
- 投票開始時スナップショットと確定結果を保存する形式

これらを定めた後、資格検証、スナップショット、投票受付、集計、決定記録へ段階的に拡張します。
