# ガバナンスとマルチアカウント

<span class="tag-aws">AWS ドメイン6（14%）</span>

「セキュリティの基盤とガバナンス」のドメインでは、**多数のアカウントを、一貫したルールで、少ない手間で安全に運用する**ための設計が問われます。これまでの章のサービスが、ここで1つの全体像につながります。

## なぜマルチアカウントか

**AWS アカウントは、最も強力な分離の境界**です。

- **影響範囲（ブラスト半径）の限定**：開発環境が侵害されても、本番環境には波及しない
- **権限の分離**：アカウントごとに、誰がアクセスできるかを分ける
- **請求の分離**：部門やプロダクトごとのコストがわかる
- **サービスクォータの分離**
- **規制への対応**：PCI DSS の対象のシステムだけを、別のアカウントに分ける（監査の範囲を小さくできる）

## 推奨されるアカウントの構成

```mermaid
flowchart TB
    ROOT["Root（Organizations）"]
    MGMT["管理アカウント<br/>Organizations / 請求 / Control Tower<br/>⚠ ワークロードを置かない"]
    ROOT --- MGMT
    ROOT --- SEC
    ROOT --- INFRA
    ROOT --- WL
    ROOT --- SBX
    ROOT --- SUS
    subgraph SEC["Security OU"]
        LOG["ログアーカイブ<br/>CloudTrail / Config / VPC フローログ<br/>（変更不可で長期保存）"]
        AUD["セキュリティツール（Audit）<br/>GuardDuty / Security Hub / Detective /<br/>Inspector / Macie / Access Analyzer の<br/>委任管理者"]
        FOR["フォレンジック（任意）"]
    end
    subgraph INFRA["Infrastructure OU"]
        NET["ネットワーク<br/>Transit Gateway / Network Firewall /<br/>Direct Connect"]
        SS["共有サービス<br/>AD / CI/CD / Identity Center の委任管理者"]
    end
    subgraph WL["Workloads OU"]
        PROD["Prod OU<br/>本番アカウント"]
        DEV["Dev / Test OU"]
    end
    SBX["Sandbox OU<br/>実験用（強い SCP、予算の上限）"]
    SUS["Suspended OU<br/>閉鎖予定のアカウント（すべて拒否する SCP）"]
```

| アカウント | 役割 | ポイント |
|---|---|---|
| **管理アカウント** | Organizations の管理、請求 | **SCP の影響を受けない**ので、ワークロードを置かず、アクセスできる人を最小限にする |
| **ログアーカイブ** | すべてのログの集約と長期保存 | ほとんど誰もアクセスしない。**S3 オブジェクトロック**、削除を拒否するポリシー |
| **セキュリティツール** | セキュリティサービスの**委任管理者** | セキュリティチームが日常的に使う |

### 委任管理者（Delegated Administrator）

GuardDuty、Security Hub、Inspector、Macie、Detective、Access Analyzer、Config、Firewall Manager、IAM Identity Center などは、**管理アカウントではなく、セキュリティツールのアカウントを「委任管理者」に指定**して、そこから組織全体を管理できます。管理アカウントの使用を最小限にするための仕組みです。

## AWS Organizations のポリシー

| ポリシー | 種類 | 内容 |
|---|---|---|
| **SCP**（サービスコントロールポリシー） | 認可 | プリンシパルの最大権限（[IAM](iam.md#scp-と-rcp)） |
| **RCP**（リソースコントロールポリシー） | 認可 | リソースの最大権限（[IAM](iam.md#rcpリソースコントロールポリシー)） |
| **宣言型ポリシー**（Declarative Policies） | 管理 | EC2 などのサービスの**設定の状態**を、組織全体で強制する（IMDSv2 の必須化、AMI やスナップショットの公開の禁止、VPC のブロックパブリックアクセス、許可された AMI など）。API ではなく**サービスの設定**として適用されるので、新しい API が増えても抜け道ができない |
| **タグポリシー** | 管理 | タグのキーと値の書式を標準化する |
| **バックアップポリシー** | 管理 | AWS Backup の計画を、組織全体に適用する |
| AI サービスのオプトアウトポリシー | 管理 | AWS の AI サービスが、利用者のデータを改善のために使うことを拒否する |
| チャットアプリケーションのポリシー | 管理 | Amazon Q Developer in chat applications（旧 Chatbot）の利用の制限 |

## AWS Control Tower

**ベストプラクティスに沿ったマルチアカウント環境（ランディングゾーン）を、自動で構築・管理する**サービスです。

```mermaid
flowchart LR
    CT[Control Tower] --> LZ["ランディングゾーン<br/>Organizations / OU /<br/>ログアーカイブ / 監査アカウント /<br/>Identity Center / 組織の CloudTrail"]
    CT --> CTRL["コントロール（ガードレール）"]
    CT --> AF["Account Factory<br/>新しいアカウントの払い出し<br/>（Service Catalog / AFT）"]
    CTRL --> PREV["予防的<br/>SCP / RCP / 宣言型ポリシー<br/>禁止する"]
    CTRL --> DETC["検出的<br/>Config ルール<br/>違反を見つける"]
    CTRL --> PROA["プロアクティブ<br/>CloudFormation フック<br/>デプロイ前に止める"]
```

| コントロールの種類 | 仕組み | 例 |
|---|---|---|
| **予防的**（Preventive） | SCP、RCP、宣言型ポリシー | ログアーカイブの削除を禁止、リージョンの制限 |
| **検出的**（Detective） | AWS Config のルール | MFA が有効でないルートユーザーを検出、公開されている S3 バケットを検出 |
| **プロアクティブ**（Proactive） | CloudFormation フック | 暗号化されていない S3 バケットを作るテンプレートを、デプロイ前に拒否 |

- コントロールの**ガイダンス**：必須（Mandatory）、強く推奨（Strongly recommended）、選択的（Elective）
- **Account Factory**：決まった設定の新しいアカウントを、セルフサービスで作れます。**AFT**（Account Factory for Terraform）は、Terraform で、アカウントの作成とカスタマイズを GitOps で管理します。
- **ドリフトの検出**：Control Tower の外で設定が変えられたことを検出します。
- **リージョンの拒否**のコントロールで、使わないリージョンを禁止できます。

!!! tip "試験での判断"
    「新しい AWS 環境を、**ベストプラクティスに沿ったマルチアカウント構成で、最小限の手間で**立ち上げたい」→ **Control Tower**。「既存の組織に、組織全体の予防的なルールを追加したい」→ **SCP / RCP**（Control Tower を使っていれば、そのコントロールとして）。

## コンプライアンスの評価と証跡

### AWS Config（組織での使い方）

- **アグリゲーター**：全アカウント・全リージョンの設定とコンプライアンスの状態を、1か所に集約します。
- **コンフォーマンスパック**：ルールのセットを組織全体にデプロイします（例：「Operational Best Practices for CIS」「for PCI DSS」「for NIST 800-53」）。
- **組織の Config ルール**：管理アカウント（または委任管理者）から、全アカウントにルールをデプロイします。

### AWS Audit Manager

監査のための**証拠を自動で収集**し、**フレームワーク**（PCI DSS、HIPAA、GDPR、SOC 2、CIS、NIST など）に対応付けて、**監査レポート**を作るサービスです。

- 証拠の元：Config、Security Hub、CloudTrail、API の呼び出しの結果（スナップショット）、手動でアップロードした資料
- 「監査のたびに、スクリーンショットや設定の一覧を手作業で集めている」→ **Audit Manager**

### AWS Artifact

**AWS 自身の**コンプライアンスのレポートと契約を、オンデマンドで入手できるポータルです。

- **Artifact Reports**：SOC 1/2/3、PCI DSS の AOC、ISO 27001/27017/27018 の認証書、ISMAP、C5 などの**第三者による監査のレポート**
- **Artifact Agreements**：**BAA**（HIPAA の業務提携契約）、NDA などの契約を、確認・受諾する

!!! tip "Audit Manager と Artifact の違い"
    - **Artifact**：**AWS の側**の統制の証拠（「AWS は SOC 2 の監査を受けています」）。責任共有モデルの、AWS の責任の部分。
    - **Audit Manager**：**利用者の側**の統制の証拠を集める（「私たちは、S3 の暗号化を有効にしています」）。

### AWS Trusted Advisor

コスト、性能、**セキュリティ**、耐障害性、サービスクォータ、運用上の優秀性の観点で、アカウントをチェックして推奨事項を示します。

- すべての利用者が使えるセキュリティのチェック：**S3 バケットの権限**、**セキュリティグループで無制限に開いているポート**、**ルートユーザーの MFA**、IAM の使用状況、EBS / RDS のパブリックスナップショット
- **ビジネスサポート以上**のプランで、すべてのチェックと、API / EventBridge での連携が使えます。
- **露出したアクセスキー**のチェック：AWS が、GitHub などで公開されたアクセスキーを検知します。

## インフラストラクチャのコード化とガードレール

| 道具 | 役割 |
|---|---|
| **CloudFormation StackSets** | 複数のアカウント・リージョンに、同じスタックを一括でデプロイする（セキュリティの設定のロールや、Config ルールの配布など） |
| **CloudFormation フック / Guard** | デプロイの前に、テンプレートをポリシーで検査する |
| **Service Catalog** | 承認済みの製品（テンプレート）を、利用者がセルフサービスで使えるようにする。利用者に直接の作成権限を与えず、**起動制約のロール**でデプロイする |
| **AWS RAM**（Resource Access Manager） | サブネット、Transit Gateway、Route 53 Resolver のルール、Private CA などを、他のアカウントと**安全に共有**する |
| **IAM Access Analyzer のカスタムポリシーチェック** | CI/CD で、ポリシーの権限が広がっていないかを確認する |

## タグ付けの戦略

タグは、コストの配分だけでなく、**セキュリティ**にも使われます。

- **ABAC**：`Project`、`Environment`、`DataClassification` のタグで、アクセスを制御する
- **自動化**：`DataClassification=Confidential` のリソースに、Macie のスキャンや追加の監視を適用する
- **インシデント対応**：侵害されたリソースに `Quarantine=true` を付け、SCP やポリシーで操作を制限する
- **タグポリシー**で書式を統一し、**SCP** でタグなしのリソースの作成を禁止し、**タグの変更を限られた人だけに**許可する

## セキュリティのガバナンスの全体像

```mermaid
flowchart LR
    subgraph PREVENT["予防"]
        A1[SCP / RCP]
        A2[宣言型ポリシー]
        A3[IAM の境界]
        A4[CloudFormation フック]
    end
    subgraph DETECT["検知"]
        B1[Config ルール]
        B2[Security Hub CSPM]
        B3[GuardDuty]
        B4[Access Analyzer]
    end
    subgraph RESPOND["対応"]
        C1[EventBridge]
        C2[Config の自動修復]
        C3[SSM Automation]
    end
    subgraph EVIDENCE["証跡・監査"]
        D1[CloudTrail]
        D2[Audit Manager]
        D3[Artifact]
    end
    PREVENT --> DETECT --> RESPOND
    DETECT --> EVIDENCE
```

予防（できないようにする）、検知（起きたら見つける）、対応（自動で直す）、証跡（後から証明する）の4つをそろえるのが、ガバナンスの基本の形です。

## 理解度チェック

??? question "Q1. 組織内のどのアカウントでも、誰も CloudTrail を停止できないようにし、さらに停止の試みがあれば通知したい。"
    **SCP** で `cloudtrail:StopLogging`、`cloudtrail:DeleteTrail` などを拒否します（予防）。ただし SCP は管理アカウントには効かないので、**組織の証跡**を使い、管理アカウントのアクセスを厳しく制限します。さらに、EventBridge で、これらの API の呼び出し（拒否されたものを含めて CloudTrail に記録される）を検知し、SNS で通知します（検知）。Control Tower を使っていれば、必須のコントロールとして組み込まれています。

??? question "Q2. 監査人から、AWS のデータセンターの物理的なセキュリティの証拠を求められた。どうする？"
    データセンターの物理的なセキュリティは **AWS の責任の範囲**なので、利用者は直接の証拠を持っていません。**AWS Artifact** から、SOC 2 Type II のレポートや ISO 27001 の認証書をダウンロードして提出します。

??? question "Q3. 開発者に、自分で VPC やサブネットを作らせず、ネットワークチームが管理する共通のサブネットを使わせたい。"
    ネットワークアカウントで VPC を作り、**AWS RAM** でサブネットを各アカウントに共有します（共有 VPC）。開発者のアカウントには、SCP で VPC やサブネット、IGW の作成を禁止します。開発者は、共有されたサブネットに EC2 や RDS を作れますが、ネットワークの設定は変えられません。

## 参考文献・リンク

- [Organizing Your AWS Environment Using Multiple Accounts（ホワイトペーパー）](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)：OU の設計の一次情報です。
- [AWS Security Reference Architecture（AWS SRA）](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)：どのセキュリティサービスを、どのアカウントに置くかの参照設計です。図が豊富です。
- [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) / [Controls reference](https://docs.aws.amazon.com/controltower/latest/controlreference/introduction.html)
- [AWS Organizations – Authorization policies / Management policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies.html)
- [Declarative policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html)
- [AWS Audit Manager](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html) / [AWS Artifact](https://aws.amazon.com/artifact/)
- [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/)：AWS が対応しているコンプライアンスの一覧です。
- [Landing Zone Accelerator on AWS](https://aws.amazon.com/solutions/implementations/landing-zone-accelerator-on-aws/)：規制の厳しい業界向けの、ランディングゾーンの構築のソリューションです。
- [AWS ブログ：Best practices for AWS Organizations service control policies in a multi-account environment](https://aws.amazon.com/blogs/industries/best-practices-for-aws-organizations-service-control-policies-in-a-multi-account-environment/)
