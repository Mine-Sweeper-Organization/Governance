# Domain TeamによるWork審査・加重投票

## 1. 目的と権限

本書は、Workを審議し、Rewardとして評価するため、該当するDomain Teamが行う手続きを定めます。

Domainは専門的な審査単位です。Projectは予算管理単位です。

## 2. 審査・投票の対象者

投票資格を持つのは、次の両方を満たすメンバーです。

- Organization Team `government-member` に所属するGovernment Memberであること。
- Workの種別に対応するDomain Team（`domain-*`）に所属していること。

当該Workが属するProjectに参加していることは、投票資格の条件ではありません。Projectに参加していないDomain Teamメンバーも投票できます。Projectへの累積Contributionは投票資格ではなく、投票ウェイトに反映されます。

## 3. 投票ウェイト

投票資格者全員に投票権を付与し、ウェイトの50%を均等配分、残りの50%を当該Projectの累積Contributionに比例配分します。

投票資格者数をN、各人の当該Projectにおける累積ContributionをC_iとすると、各人の投票ウェイトW_iは次のとおりです。

```
W_i = 0.5 / N + 0.5 × C_i / ΣC_j
```

- Contributionが0のメンバーにも、均等配分分のウェイトが付与されます。
- Contributionの集計はGitHub User IDを単位に行い、loginは表示用に扱います。
- 累積Contributionは投票開始時点で確定済みの台帳イベントだけを対象とします。
- 審査対象Work自身に由来するContributionは、そのWorkのReward投票ウェイトから除外します。
- 投票開始後に確定したContributionは、進行中の投票に反映しません。
- 投票開始時にContribution合計が0、台帳が不整合、または対象Projectの登録が確認できない場合は、投票を開始せずエラーとして扱います。

## 4. 定足数・可決条件・投票期間

- 投票期間は14日間とします。
- 定足数は投票資格者数の2分の1以上です。
- 棄権は定足数に算入します。無投票は定足数に算入しません。
- 可決には、賛成ウェイトが賛成・反対ウェイトの合計の3分の2以上であることを要します。
- 棄権および無投票は賛成率の分母・分子に含めません。
- 賛成・反対の投票が一件もない場合、可決条件を満たさないものとします。

## 5. 投票開始時のスナップショット

投票開始時に、次の情報を保存します。

- Work Submission Issue、対象ProjectのRepository IDとURL、審査担当Domain Team
- 投票開始日時および終了日時
- 投票資格者のGitHub User IDとlogin
- 各投票資格者の当該Project累積Contributionと算出ウェイト
- Contribution台帳の参照コミットSHA
- 審査対象WorkのContributionを除外したことが分かる参照情報
- スナップショット作成者

スナップショットは投票開始時点の確定記録として保存し、投票開始後に編集・再計算しません。訂正が投票資格やウェイトに影響する場合は、原則として投票を停止し、訂正済みスナップショットで投票をやり直します。元記録は削除せず、訂正履歴を残します。

## 6. Contribution台帳

ProjectごとのContributionは、リポジトリ内の `contributions/projects/<GitHub Repository ID>/` に保存します。

- GitHub Repositoryの不変Repository IDでProjectを識別します。
- ContributorはGitHubの不変な数値User IDで識別し、loginを表示用に併記します。
- Project作成時、作成者に100 Contributionを付与します。
- Work Rewardに基づくContributionは、Reward決定が確定した後に記録します。
- Contribution記録はイベント単位の追記専用とし、既存イベントの上書き・削除を禁止します。
- 訂正は元イベントを残したまま、参照先と理由を明記した調整イベントを追加します。
- 投票スナップショットには、参照した台帳コミットSHAを保存します。

台帳の構造とイベント形式は [contributions/README.md](contributions/README.md) に定めます。

## 7. 審査・Rewardの決定

1. Domain TeamメンバーがWorkを確認し、内容と品質について議論します。
2. 審査結果を踏まえ、Rewardを提案します。
3. 投票資格者が、Work評価とRewardについて投票します。
4. 上記の定足数・可決条件に従って結果を確定します。
5. 評価理由、投票結果、決定額をWork Submission Issueおよびリポジトリに記録します。

## 8. GitHub上の記録

確定した決定記録はIssueコメントだけに依存せず、編集履歴を追跡できる形でリポジトリにも保存します。少なくとも投票スナップショット、投票者ごとの選択とウェイト、定足数、賛成率、結果、決定日時を含めます。

