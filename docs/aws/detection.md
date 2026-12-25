# 検知（Detection）

<span class="tag-aws">AWS ドメイン1（16%）</span>

このドメインでは「**どのログやサービスで、何を検知できるか**」と「**それをどう集約し、どう通知・自動対応につなげるか**」が問われます。

## 全体像

```mermaid
flowchart LR
    subgraph SRC["ログ・テレメトリ"]
        CT[CloudTrail<br/>API の操作]
        FL[VPC フローログ<br/>通信のメタデータ]
        DNS[Route 53 Resolver<br/>クエリログ]
        APP[アプリ / OS ログ<br/>CloudWatch エージェント]
        SVC[サービスのログ<br/>ELB / CloudFront /<br/>WAF / S3 アクセスログ]
        CFGS[Config<br/>構成の変更履歴]
    end
    subgraph DETS["検知"]
        GD[GuardDuty<br/>脅威の検知]
        INS[Inspector<br/>脆弱性]
        MAC[Macie<br/>機密データ]
        CFGR[Config ルール<br/>設定の違反]
        AA[Access Analyzer<br/>外部アクセス]
        CW[CloudWatch<br/>メトリクスフィルター<br/>/ アラーム]
    end
    subgraph AGG["集約・分析"]
        SH[Security Hub]
        DT[Detective]
        SL[Security Lake<br/>OCSF]
    end
    CT --> GD
    FL --> GD
    DNS --> GD
    CT --> CW
    APP --> CW
    CFGS --> CFGR
    GD & INS & MAC & CFGR & AA --> SH
    GD --> DT
    CT & FL & DNS & SVC --> SL
    SH --> EB[EventBridge] --> ACT[通知 / 自動対応]
    CW --> EB
```

## AWS CloudTrail

**AWS の API の呼び出し（誰が、いつ、どこから、何をしたか）**を記録します。AWS での調査の中心になるログです。

### イベントの種類

| 種類 | 内容 | 既定 |
|---|---|---|
| **管理イベント** | リソースの作成・変更・削除などのコントロールプレーンの操作（`RunInstances`、`PutBucketPolicy`、`CreateUser`、コンソールへのログイン） | **記録される**（イベント履歴で90日間閲覧できる） |
| **データイベント** | リソースの中のデータの操作（S3 の `GetObject` / `PutObject`、Lambda の `Invoke`、DynamoDB の項目の操作など） | **記録されない**（量が多いので、明示的に有効にする。有料） |
| **ネットワークアクティビティイベント** | **VPC エンドポイント**を経由した API の呼び出し（他のアカウントの認証情報による呼び出しや、エンドポイントポリシーで拒否されたものを含む） | 記録されない |
| **Insights イベント** | API の呼び出し量やエラー率の**異常**（普段の何倍もの `DeleteObject` など） | 記録されない |

!!! warning "イベント履歴とトレイルの違い"
    **イベント履歴**は、管理イベントを90日間だけ、そのリージョンで閲覧できる機能です。長期の保存、データイベントの記録、他のサービスとの連携には、**トレイル**を作って S3 や CloudWatch Logs に送る必要があります。

### ベストプラクティス

- **組織の証跡（Organization Trail）**：管理アカウント（または委任管理者）で作ると、**組織内のすべてのアカウントとリージョン**のイベントを記録します。メンバーアカウントは、その証跡を変更・削除できません。
- **すべてのリージョン**で有効にする：使っていないリージョンで、攻撃者がリソースを作ることがあるからです。
- **ログアーカイブアカウント**の S3 バケットに保存し、**S3 オブジェクトロック**や、削除を拒否するバケットポリシーで保護します。
- **ログファイルの整合性の検証**を有効にします。CloudTrail は1時間ごとに、ログファイルのハッシュ値を含む**ダイジェストファイル**を作り、それに秘密鍵で署名します。後から `aws cloudtrail validate-logs` で、ログが改ざんや削除されていないかを確認できます。
- **SSE-KMS** で暗号化します（CloudTrail がキーを使えるように、キーポリシーで許可が必要です）。
- **CloudWatch Logs に送って**、メトリクスフィルターとアラームで、重要な操作をリアルタイムに検知します。

### CloudTrail Lake

CloudTrail のイベントを、**SQL で検索できる**マネージドなデータストアに保存する機能です。最大で10年（延長の保持期間を使う場合）保存できます。CloudTrail 以外のイベント（Config の構成項目、外部のログ）も取り込めます。Athena を自分で設定しなくても、すぐに調査に使えます。

### CloudTrail のログの読み方

```json
{
  "eventTime": "2026-12-25T02:14:07Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "PutBucketPolicy",
  "awsRegion": "ap-northeast-1",
  "sourceIPAddress": "198.51.100.23",
  "userAgent": "aws-cli/2.17.0 ...",
  "userIdentity": {
    "type": "AssumedRole",
    "arn": "arn:aws:sts::111111111111:assumed-role/DevRole/alice",
    "accountId": "111111111111",
    "accessKeyId": "ASIA...",
    "sessionContext": {
      "sessionIssuer": {"arn": "arn:aws:iam::111111111111:role/DevRole"},
      "attributes": {"mfaAuthenticated": "false", "creationDate": "2026-12-25T02:01:44Z"}
    }
  },
  "requestParameters": {"bucketName": "customer-data", "bucketPolicy": {"...": "..."}},
  "errorCode": null
}
```

| 確認するところ | 何がわかるか |
|---|---|
| `userIdentity.type` | `Root`、`IAMUser`、`AssumedRole`、`AWSService`、`FederatedUser` など |
| `accessKeyId` の接頭辞 | `AKIA` = 長期のアクセスキー、`ASIA` = 一時的な認証情報（STS） |
| `sessionIssuer` | どのロールを引き受けたか |
| `sourceIPAddress` | 送信元。AWS のサービスが代理で呼んだ場合はサービス名（`s3.amazonaws.com` など）になる |
| `errorCode` | `AccessDenied` が大量に出ていたら、**権限の探索（偵察）**の可能性 |

## AWS Config

AWS のリソースの**構成（設定）と、その変更の履歴**を記録し、**ルールに準拠しているか**を評価します。

| CloudTrail | Config |
|---|---|
| **誰が**何をしたか（操作） | リソースが**どんな状態か**、どう変わったか（設定） |
| 「alice が 14:07 に SG を変更した」 | 「SG の設定が、14:07 に 22番を 0.0.0.0/0 に開く状態に変わった。この設定はルールに違反している」 |

### Config ルール

| 種類 | 内容 |
|---|---|
| **AWS マネージドルール** | AWS が用意したルール（`s3-bucket-public-read-prohibited`、`restricted-ssh`、`encrypted-volumes`、`iam-user-mfa-enabled`、`cloudtrail-enabled` など、数百種類） |
| **カスタムルール** | Lambda か、**Guard**（cfn-guard の DSL）で書く |
| **プロアクティブルール** | リソースを**デプロイする前**に評価する（CloudFormation フックなどと連携） |

評価のタイミングは、**構成の変更時**か、**定期的**（1、3、6、12、24時間ごと）です。

### 自動修復

Config ルールに違反したリソースを、**Systems Manager Automation のランブック**で自動的に直せます。例：`s3-bucket-server-side-encryption-enabled` に違反したら、`AWS-EnableS3BucketEncryption` を実行する。

### コンフォーマンスパック・アグリゲーター

- **コンフォーマンスパック**：複数のルールと修復のアクションを、まとめてデプロイするパッケージ。CIS、PCI DSS、NIST などのテンプレートがあります。Organizations 全体にデプロイできます。
- **アグリゲーター**：複数のアカウントやリージョンの Config のデータを、1か所に集約して見られるようにします。

## Amazon GuardDuty

AWS のマネージドな**脅威検知サービス**です。機械学習、異常検知、脅威インテリジェンスを使って、悪意のある活動を見つけます。

### データソースと保護プラン

| 区分 | 分析するもの | 検知する脅威の例 |
|---|---|---|
| **基本のデータソース** | **CloudTrail の管理イベント**、**VPC フローログ**、**Route 53 Resolver の DNS ログ** | 外部 IP からのロールの認証情報の使用、暗号資産のマイニング、C2 通信、ポートスキャン |
| **S3 Protection** | CloudTrail の S3 データイベント | 異常なデータの取得、公開設定の変更 |
| **EKS Protection** | EKS の監査ログ | 匿名アクセス、特権コンテナの作成 |
| **Runtime Monitoring** | EKS、ECS（Fargate を含む）、EC2 の **OS レベルの挙動**（エージェント） | 怪しいプロセスの実行、リバースシェル、権限昇格 |
| **Malware Protection for EC2** | 検知をきっかけに、**EBS ボリュームのスナップショットをスキャン**（エージェント不要） | マルウェア |
| **Malware Protection for S3** | 新しく**アップロードされたオブジェクト**をスキャン | アップロードされたファイルのマルウェア |
| **RDS Protection** | Aurora / RDS のログインのアクティビティ | 異常なログイン、総当たり |
| **Lambda Protection** | Lambda のネットワークのアクティビティ | 関数からの C2 通信、マイニング |

!!! tip "GuardDuty は自分でログを有効にしなくてよい"
    GuardDuty は、VPC フローログや DNS ログを**利用者が有効にしていなくても**、AWS の内部で独立したデータのストリームとして取得して分析します。また、GuardDuty を有効にしても、利用者のアカウントにフローログが保存されるわけではありません。「GuardDuty を使うために、まず VPC フローログを有効にする」という選択肢は誤りです。

    ただし、**Route 53 Resolver 以外の DNS サーバー**（自前の DNS サーバー）を使っていると、DNS ログの分析はできません。

### 検出結果の形式

```
ThreatPurpose:ResourceTypeAffected/ThreatFamilyName.DetectionMechanism!Artifact
例:
  UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
  CryptoCurrency:EC2/BitcoinTool.B!DNS
  Recon:IAMUser/MaliciousIPCaller
  Backdoor:EC2/C&CActivity.B
  Trojan:EC2/DNSDataExfiltration
  Policy:S3/BucketBlockPublicAccessDisabled
  Discovery:S3/AnomalousBehavior
  AttackSequence:IAM/CompromisedCredentials
```

`InstanceCredentialExfiltration.OutsideAWS` は、**EC2 のロールの認証情報が、AWS の外の IP アドレスから使われた**ことを意味します。SSRF や、インスタンスへの侵入で認証情報が盗まれた可能性が高い、とても重要な検出結果です。

### Extended Threat Detection（攻撃シーケンスの検知）

2024年12月から、GuardDuty は**複数のシグナル（検出結果や API の操作）を関連付けて、一連の攻撃（攻撃シーケンス）として**検知できるようになりました。例えば「認証情報の漏えい → 探索 → 権限昇格 → データの持ち出し」を、1つの重大度 Critical の検出結果（`AttackSequence:...`）として報告します。

### 運用

- **Organizations と統合**し、委任管理者（セキュリティツールのアカウント）で、全アカウントを自動で有効にします。
- **信頼できる IP のリスト**（自社のスキャナーの IP など）と、**脅威リスト**（独自の悪性 IP のリスト）を登録できます。
- **抑制ルール**：誤検知や、想定どおりの検出結果を自動でアーカイブします（検出結果自体は生成されるが、通知されない）。
- 検出結果は **EventBridge** に送られるので、自動対応につなげられます。

## AWS Security Hub

複数のセキュリティサービスの**検出結果を集約**し、**セキュリティ基準に対する自動チェック**を行うサービスです。

!!! info "Security Hub の再設計（2025年）"
    2025年に Security Hub は大きく再設計されました。GuardDuty、Inspector、Macie、設定のチェックの結果を**関連付けて**、「インターネットに公開され、重大な脆弱性があり、強い権限のロールを持つ EC2」のような**露出（Exposure）**として優先順位をつけて示す機能が加わり、検出結果の形式に **OCSF** が使われるようになりました。従来の、セキュリティ基準のチェックを中心とする機能は「**Security Hub CSPM**」という名前になっています。試験の問題や資料では、どちらの名前で出てくるかに注意してください。

### セキュリティ基準（CSPM）

| 基準 | 内容 |
|---|---|
| **AWS 基礎セキュリティのベストプラクティス**（FSBP） | AWS が定めた、幅広いチェック |
| **CIS AWS Foundations Benchmark** | CIS の推奨設定 |
| **PCI DSS** | |
| **NIST SP 800-53 Rev.5** | |
| AWS リソースタグ付け基準 | |

これらのチェックは、内部的に **AWS Config のルール**を使っています。**Security Hub CSPM を使うには、Config の記録を有効にする必要があります**。

### その他の機能

- **ASFF**（AWS Security Finding Format）：検出結果の共通の形式。サードパーティの製品の検出結果も取り込めます。
- **自動化ルール**：条件に合う検出結果の重大度を変えたり、抑制したりします。
- **カスタムアクション**：コンソールから、選んだ検出結果を EventBridge に送り、手動で対応を始められます。
- **中央設定**：Organizations 全体の Security Hub の設定を、委任管理者から一元管理します。
- **集約リージョン**：複数のリージョンの検出結果を、1つのリージョンに集約します。

## Amazon Detective

GuardDuty や Security Hub の検出結果を**調査する**ためのサービスです。CloudTrail、VPC フローログ、GuardDuty の検出結果、EKS の監査ログなどから、**グラフのモデル**（どの IP、どのロール、どのインスタンスが、どうつながっているか）を自動で作ります。

- 「このロールは普段どの IP から使われているか、今回の IP は初めてか」
- 「この EC2 は、検知の前後でどこと通信していたか」
- 関連する検出結果を**グループ化**して、1つの攻撃として表示します。

**検知するのは GuardDuty、調べるのは Detective**、という役割分担で覚えましょう。

## Amazon Inspector

**脆弱性の管理**のサービスです。

| 対象 | 方法 | 内容 |
|---|---|---|
| **EC2** | SSM エージェント、または**エージェントレス**（EBS のスナップショットをスキャン） | OS とパッケージの CVE、ネットワークの到達性（インターネットから届くポート） |
| **ECR のコンテナイメージ** | プッシュ時と継続的なスキャン | OS とプログラミング言語のパッケージの CVE |
| **Lambda** | 関数のコードと依存関係 | パッケージの CVE、**コードの脆弱性**（インジェクション、認証情報のハードコードなど） |
| **コードリポジトリ** | GitHub などと連携 | SAST、SCA、IaC のスキャン |

- **Inspector スコア**：CVSS に、**ネットワークの到達性**や攻撃コードの有無を加味して、環境に合わせた重大度を出します。
- **SBOM のエクスポート**（CycloneDX / SPDX）ができます。
- **CIS ベンチマークのスキャン**（EC2 の OS の設定）もできます。
- 新しい CVE が公開されると、**自動で再スキャン**します。

## Amazon Macie

**S3 の中の機密データ**（個人情報、クレジットカード番号、認証情報など）を、機械学習とパターンマッチングで見つけます。

- **自動機密データ検出**：S3 の全体を、サンプリングして継続的に調べ、どのバケットに機密データがありそうかを地図のように示します。
- **機密データ検出ジョブ**：特定のバケットを、詳しく調べます。
- **マネージドデータ識別子**（AWS が用意したもの：氏名、住所、クレジットカード番号、マイナンバーなど）と、**カスタムデータ識別子**（正規表現 + キーワード）。
- **許可リスト**で、誤検知を除外できます。
- **バケットのセキュリティの評価**：公開されているバケット、暗号化されていないバケット、外部と共有されているバケットも報告します。

## Amazon Security Lake

さまざまなセキュリティのログを、**OCSF**（Open Cybersecurity Schema Framework）という共通の形式に変換して、**利用者のアカウントの S3** に集約する、セキュリティ専用のデータレイクです。

```mermaid
flowchart LR
    subgraph SRC["ソース"]
        A1[CloudTrail]
        A2[VPC フローログ]
        A3[Route 53 ログ]
        A4[Security Hub の検出結果]
        A5[EKS 監査ログ]
        A6[WAF ログ]
        EXT[サードパーティ / 独自のソース]
    end
    SRC -->|OCSF に正規化| SLK[("Security Lake<br/>S3（Apache Parquet / Iceberg）<br/>ロールアップリージョンに集約")]
    SLK -->|"データアクセス（S3）"| SIEM[外部の SIEM]
    SLK -->|"クエリアクセス（Lake Formation）"| ATH[Athena / OpenSearch]
```

- **なぜ OCSF か**：製品ごとにログの形式が違うと、相関分析のたびに変換が必要です。共通の形式にすれば、どの製品のログも同じ項目名で検索できます。
- **サブスクライバー**：データアクセス（S3 から直接読む。SIEM などが使う）と、クエリアクセス（Lake Formation 経由で Athena などから SQL で検索）の2種類。
- **保存期間**と、**ロールアップリージョン**（複数のリージョンのデータを1か所に集める）を設定できます。

## CloudWatch によるリアルタイム検知

**CloudTrail → CloudWatch Logs → メトリクスフィルター → アラーム → SNS** の流れは、CIS ベンチマークでも推奨される古典的なパターンです。

```
# ルートユーザーの使用を検知するメトリクスフィルターのパターン
{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }

# コンソールへの MFA なしのログイン
{ ($.eventName = "ConsoleLogin") && ($.additionalEventData.MFAUsed != "Yes") }

# 認可の失敗
{ ($.errorCode = "*UnauthorizedOperation") || ($.errorCode = "AccessDenied*") }
```

**EventBridge で直接検知する方法**もあります。CloudTrail の管理イベントは EventBridge にも送られるので、ログを CloudWatch Logs に送らなくても、特定の API の呼び出しをきっかけにルールを動かせます。

```json
{
  "source": ["aws.signin"],
  "detail-type": ["AWS Console Sign In via CloudTrail"],
  "detail": {"userIdentity": {"type": ["Root"]}}
}
```

その他の CloudWatch の機能：**Logs Insights**（ログを対話的に検索する）、**異常検出**（メトリクスやログのパターン）、**データ保護ポリシー**（ログの中の機密データを自動でマスキングする）、**サブスクリプションフィルター**（ログを Lambda、Kinesis、Firehose に流す。別のアカウントに集約する）。

## ネットワークのログ

### VPC フローログ

ENI を通る**通信のメタデータ**（送信元と宛先の IP とポート、プロトコル、バイト数、許可されたか拒否されたか）を記録します。

```
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status
2 111111111111 eni-0a1b2c3d 203.0.113.12 10.0.1.5 49152 22 6 20 4249 1735093200 1735093260 REJECT OK
```

- 送り先：CloudWatch Logs、S3、Data Firehose
- VPC、サブネット、ENI の単位で有効にします。
- 追加のフィールド（`pkt-srcaddr`、`tcp-flags`、`flow-direction`、`traffic-path` など）を選べます。
- **記録されないもの**：パケットの**中身**、Amazon DNS サーバーへの通信、IMDS（169.254.169.254）への通信、Amazon Time Sync Service への通信、DHCP、Windows のライセンス認証の通信など。

!!! tip "中身が見たいときは"
    フローログはメタデータだけです。パケットの中身を調べたいときは、**VPC Traffic Mirroring**で ENI の通信をコピーして、IDS やパケットキャプチャのツールに送ります。

### その他のログ

| ログ | 内容 | 保存先 |
|---|---|---|
| **Route 53 Resolver クエリログ** | VPC の中からの DNS クエリ | CloudWatch Logs、S3、Firehose |
| **ELB アクセスログ** | リクエストの詳細（クライアント IP、レイテンシー、パス、ステータスコード） | S3 |
| **CloudFront 標準ログ / リアルタイムログ** | エッジでのリクエスト | S3 / Kinesis |
| **AWS WAF ログ** | 評価されたリクエストと、一致したルール | CloudWatch Logs、S3、Firehose（宛先の名前は `aws-waf-logs-` で始める必要がある） |
| **S3 サーバーアクセスログ** | バケットへのリクエスト（ベストエフォート） | S3（**別のバケットに**送る。同じバケットだとループする） |
| **Network Firewall ログ** | フロー、アラート、TLS | CloudWatch Logs、S3、Firehose |

!!! question "S3 サーバーアクセスログと CloudTrail データイベントの違い"
    **CloudTrail データイベント**は、ほぼリアルタイムに届き、IAM の詳細な情報が含まれ、EventBridge と連携できます。**サーバーアクセスログ**は無料（保存料のみ）ですが、ベストエフォートで、届くまでに時間がかかることがあります。セキュリティの調査や自動対応には CloudTrail データイベントが向いています。

## アラートと自動対応の基本パターン

```mermaid
flowchart LR
    GD[GuardDuty の検出結果] --> EB{EventBridge ルール<br/>重大度 ≥ 7 など}
    SH[Security Hub] --> EB
    CFG[Config の違反] --> EB
    EB --> SNS[SNS → メール / Slack<br/>/ Chatbot]
    EB --> LAM[Lambda<br/>隔離・無効化]
    EB --> SSM[SSM Automation<br/>ランブック]
    EB --> SFN[Step Functions<br/>複数ステップ・承認]
```

詳しい対応の手順は [インシデント対応](incident-response.md) で扱います。

## 理解度チェック

??? question "Q1. 攻撃者が CloudTrail を停止したことを、すぐに知りたい。どう設計する？"
    EventBridge のルールで、`eventSource = cloudtrail.amazonaws.com` かつ `eventName` が `StopLogging`、`DeleteTrail`、`UpdateTrail`、`PutEventSelectors` のものを検知し、SNS で通知します（Lambda で自動的に `StartLogging` する方法もあります）。さらに、**組織の証跡**にしておけば、メンバーアカウントからは停止できませんし、SCP で `cloudtrail:StopLogging` を拒否しておけば、そもそも停止できません。予防（SCP）と検知（EventBridge）を組み合わせます。

??? question "Q2. 「どの S3 バケットに個人情報が入っているかわからない」と言われた。何を使う？"
    **Amazon Macie** の自動機密データ検出を有効にします。組織全体で有効にし、委任管理者で結果を集約します。結果は Security Hub にも送れます。

??? question "Q3. 全アカウントの GuardDuty、Inspector、Config の結果を1か所で見て、重要なものだけをチームに通知したい。運用の負荷を最も小さくするには？"
    Organizations で、セキュリティツールのアカウントを GuardDuty、Inspector、Security Hub の**委任管理者**にし、全アカウントで自動有効化します。結果を **Security Hub** に集約し（集約リージョンも設定）、**EventBridge** のルールで重大度の高いものだけを SNS に送ります。自動化ルールで、既知の誤検知を抑制します。

## 参考文献・リンク

- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) / [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [Amazon GuardDuty finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html)：**検出結果の種類の一覧**です。名前を見て何が起きたかわかるようにしておきましょう。
- [AWS Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
- [Amazon Detective User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html)
- [Amazon Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [Amazon Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [Amazon Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) / [OCSF Schema](https://schema.ocsf.io/)
- [AWS Config Managed Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [AWS Security Hub CSPM controls reference](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-controls-reference.html)：各チェックの意味がわかると、そのまま「AWS のベストプラクティス集」になります。
- [Amazon GuardDuty Tester（GitHub）](https://github.com/awslabs/amazon-guardduty-tester)：GuardDuty の検出結果を、実際に発生させて試せるスクリプトです。
- [AWS Workshop: Threat Detection and Response](https://catalog.workshops.aws/)：「GuardDuty」「Security Hub」で検索すると、ハンズオンのワークショップが見つかります。
