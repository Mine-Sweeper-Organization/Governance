# Project Contribution Ledger

このディレクトリは、ProjectごとのContributionをGitHubアカウントに紐づけて記録する正本です。投票ウェイトの計算は、この台帳から投票開始時点で確定しているイベントだけを集計して行います。

## 保存単位

ProjectはGitHub Repositoryで識別します。ディレクトリ名にはRepositoryの不変IDを使用しています。

```text
contributions/
  README.md
  event.schema.json
  projects/
    <github-repository-id>/
      project.json
      events/
        <event-id>.json
```

## アカウント識別

login変更後も同一人物のContributionを集計できるようContributorはGitHubの数値User IDを主キーとして記録します。loginは表示用スナップショットとして併記します。

## イベント方式

Contributionは既存イベントを書き換えず、イベントファイルを追加して記録します。

- `initial_contribution`: Project作成時に作成者へ100 Contributionを付与
- `work_reward`: Work Rewardの確定に伴うContribution付与
- `adjustment`: 訂正。元イベントを変更せず、差分と理由を新規イベントとして記録

イベントファイルは追記専用です。誤りがあっても削除・上書きせず、必ず訂正イベントを追加します。各イベントには関連Issue、決定記録、または訂正対象イベントへの参照を含めます。

## Projectの初期登録

Project登録時にGitHub Repository APIからRepository ID、完全修飾名、URL、作成者の数値User IDを確認します。既に登録済みのRepositoryではないRepositoryの初期登録イベントには作成者に対する100 Contributionを記録します。

Project作成者をGitHub APIで確定できない場合や、Repository情報を検証できない場合は、自動登録を停止して手動確認を求めます。

## 集計

あるアカウントのProject累積Contributionは、当該Project確定済イベントのContributionの差分をGitHub User IDごとに合計した値です。投票スナップショットでは、投票資格者全員を記録し、台帳にContributionがないアカウントは0として扱います。

Reward投票のウェイト計算では、審査対象Work自身に由来するContributionイベントを除外します。投票開始後に追加されたイベントも除外します。

Snapshot Workflowは、台帳を読み込む前にGovernance `main` のコミットSHAを固定します。Snapshotには参照SHA、投票資格者のGitHub User ID、Contribution、算出ウェイト、審査対象Workとして除外したイベントIDを保存します。イベントの `source.reference` は、関連するWork SubmissionのIssue番号またはIssue URLを記録してください。

## 監査と保護

- イベントは1件1ファイルで保存し、既存イベントを更新しない。
- 付与・訂正の根拠を必ず記録する。
- Gitのコミット履歴とPull Requestを監査履歴として残す。
- 投票開始時には、集計結果だけでなく参照した台帳コミットSHAもスナップショットに保存する。
- Projectの移転・改名時はRepository IDを維持し、project.jsonの表示情報を別途履歴付きで更新する。ContributionイベントのProject IDは変更しない。

この台帳の変更は、原則としてPull Request経由で行います。Workflowによる自動書き込みを導入する場合も、同じ追記専用ルールが適用されます。
