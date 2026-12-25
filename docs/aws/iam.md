# IAM とアクセス制御

<span class="tag-aws">AWS ドメイン4（20%）</span>

SCS-C03 で最も配点が大きいドメインです。そして、他のドメイン（KMS、S3、ログ、インシデント対応）の問題も、結局は**IAM のポリシー評価**で答えが決まることが多いです。ここを完璧にすることが、合格への最短ルートです。

## IAM の基本要素

| 要素 | 説明 | 認証情報 |
|---|---|---|
| **ルートユーザー** | アカウントを作ったときのメールアドレスのユーザー。**すべての権限を持ち、IAM ポリシーで制限できない**（SCP では制限できる） | パスワード、アクセスキー（作らない） |
| **IAM ユーザー** | 長期的な認証情報を持つ個人やアプリ | パスワード、**長期のアクセスキー** |
| **IAM グループ** | ユーザーの集まり。ポリシーをまとめて付ける。**グループはプリンシパルではない**（ポリシーの `Principal` に指定できない） | なし |
| **IAM ロール** | 誰か（人、サービス、他のアカウント）が**一時的に引き受ける**権限のセット | **一時的な認証情報**（STS） |

!!! tip "長期の認証情報をなくす"
    現在のベストプラクティスは、**IAM ユーザーとアクセスキーをできるだけ使わない**ことです。

    - 人 → **IAM Identity Center**（SSO）でロールを引き受ける
    - EC2 → **インスタンスプロファイル**（ロール）
    - Lambda / ECS → **実行ロール / タスクロール**
    - EKS の Pod → **EKS Pod Identity** または **IRSA**
    - オンプレミスのサーバー → **IAM Roles Anywhere**（X.509 証明書）
    - GitHub Actions などの CI → **OIDC フェデレーション**
    - 外部の SaaS → **クロスアカウントロール + 外部 ID**

### ルートユーザーの保護

- **MFA を必ず設定する**（ハードウェアキーやパスキーを推奨）
- **アクセスキーを作らない**
- 日常の作業に使わない
- ルートユーザーでしかできない作業（アカウントの解約、サポートプランの変更、一部の請求設定、S3 バケットポリシーで自分自身を締め出したときの復旧など）のときだけ使う
- **ルートアクセスの一元管理**（2024年〜）：Organizations のメンバーアカウントのルートユーザーの認証情報を**削除**し、管理アカウント（または委任管理者）から `sts:AssumeRoot` で、必要な特権作業だけを短時間行えます。

## ポリシーの種類

```mermaid
flowchart TB
    subgraph ORG["Organizations レベル（ガードレール：許可はしない、上限を決める）"]
        SCP["SCP<br/>サービスコントロールポリシー<br/>プリンシパルの最大権限"]
        RCP["RCP<br/>リソースコントロールポリシー<br/>リソースの最大権限"]
    end
    subgraph ACC["アカウント内"]
        IDP["アイデンティティベースポリシー<br/>ユーザー / グループ / ロールに付ける"]
        RBP["リソースベースポリシー<br/>S3 バケット / KMS キー / SQS など"]
        PB["アクセス許可の境界<br/>Permissions Boundary<br/>ユーザー / ロールの最大権限"]
        SP["セッションポリシー<br/>AssumeRole 時に渡す"]
    end
    ACL["ACL（S3、VPC など）<br/>レガシー"]
```

| ポリシー | 付ける先 | 許可を**与える**か | 役割 |
|---|---|:-:|---|
| アイデンティティベースポリシー | ユーザー、グループ、ロール | ✅ | 「この人は何ができるか」 |
| リソースベースポリシー | S3、KMS、SQS、SNS、Lambda、Secrets Manager など | ✅ | 「このリソースに誰がアクセスできるか」。**`Principal` 要素がある** |
| **アクセス許可の境界** | ユーザー、ロール | ❌（上限のみ） | 権限の委任のための上限 |
| **SCP** | Organizations の OU、アカウント | ❌（上限のみ） | アカウント内の**プリンシパル**の上限 |
| **RCP** | Organizations の OU、アカウント | ❌（上限のみ） | アカウント内の**リソース**の上限 |
| セッションポリシー | AssumeRole などのときに渡す | ❌（上限のみ） | そのセッションだけの上限 |

### ポリシーの書き方

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadReportsFromCorpNetwork",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::example-reports",
        "arn:aws:s3:::example-reports/*"
      ],
      "Condition": {
        "IpAddress": {"aws:SourceIp": "203.0.113.0/24"},
        "Bool": {"aws:SecureTransport": "true"}
      }
    }
  ]
}
```

!!! warning "S3 の ARN の落とし穴"
    `s3:ListBucket` は**バケット**（`arn:aws:s3:::example-reports`）に対する操作、`s3:GetObject` は**オブジェクト**（`arn:aws:s3:::example-reports/*`）に対する操作です。どちらか片方の ARN しか書いていないと、アクセスが拒否されます。試験でもよく出るひっかけです。

**Condition の評価**：

- 1つの条件演算子の中に**複数のキー**がある → **AND**
- 1つのキーに**複数の値**がある → **OR**
- `ForAllValues` / `ForAnyValue`：複数の値を持つキー（タグのキーの一覧など）に使う
- `...IfExists`：そのキーがリクエストに存在しなければ true

### 注意が必要な要素

| 要素 | 意味 | 注意点 |
|---|---|---|
| `NotAction` | 指定したアクション**以外** | `Allow` + `NotAction` は、**新しいサービスにも自動で許可が広がる**。`Deny` + `NotAction`（「これ以外は拒否」）として使うのが一般的 |
| `NotResource` | 指定したリソース以外 | |
| `NotPrincipal` | 指定したプリンシパル以外 | 使い方が難しいので、AWS は**条件キー（`aws:PrincipalArn`）の使用を推奨** |
| `"Principal": "*"` | 誰でも（匿名を含む） | 条件（`aws:PrincipalOrgID` など）なしで使うと**公開**になる |

## ポリシーの評価ロジック（最重要）

### 同じアカウント内の評価

```mermaid
flowchart TD
    START([リクエスト]) --> D1{どこかに<br/>明示的な Deny が<br/>あるか?}
    D1 -->|Yes| DENY([❌ 拒否])
    D1 -->|No| RCP{RCP で<br/>許可されているか?<br/>※ Organizations 利用時}
    RCP -->|No| DENY
    RCP -->|Yes| SCP{SCP で<br/>許可されているか?<br/>※ Organizations 利用時}
    SCP -->|No| DENY
    SCP -->|Yes| RBP{リソースベースポリシーで<br/>許可されているか?}
    RBP -->|"Yes（プリンシパルを直接指定）"| ALLOW([✅ 許可])
    RBP -->|No| IDP{アイデンティティベース<br/>ポリシーで<br/>許可されているか?}
    IDP -->|No| DENY
    IDP -->|Yes| PB{アクセス許可の<br/>境界があるなら<br/>境界で許可されているか?}
    PB -->|No| DENY
    PB -->|Yes| SESS{セッションポリシーが<br/>あるなら<br/>それで許可されているか?}
    SESS -->|No| DENY
    SESS -->|Yes| ALLOW
```

**覚え方**：

1. **デフォルトは拒否**（暗黙的な拒否）。
2. **明示的な Deny は、何があっても最優先**。
3. **上限系（RCP、SCP、境界、セッションポリシー）は「許可を与えない」**。上限の範囲内で、アイデンティティベースかリソースベースのポリシーが**実際に許可**して初めて許可になる。
4. 最終的な権限 = **すべての上限の共通部分（AND）** ∩ **実際に許可したもの**。

!!! info "リソースベースポリシーと境界の細かいルール"
    同じアカウント内で、リソースベースポリシーが **IAM ユーザーや、ロールのセッションの ARN を直接**プリンシパルに指定して許可している場合は、アイデンティティベースのポリシーがなくても許可されます。このとき、アクセス許可の境界やセッションポリシーの暗黙的な拒否は影響しません。一方、リソースベースポリシーが**ロールの ARN**を指定している場合は、境界やセッションポリシーで制限されます。試験で問われるのはまれですが、「なぜか許可されている」という調査の問題の答えになることがあります。

### 上限の重なりのイメージ

```mermaid
flowchart LR
    subgraph ALL["すべての AWS アクション"]
        subgraph S["SCP が許す範囲"]
            subgraph B["境界が許す範囲"]
                E(["実際の権限 =<br/>アイデンティティポリシーの許可<br/>∩ 境界 ∩ SCP"])
            end
        end
    end
```

### クロスアカウントの評価

別のアカウントのリソースにアクセスするときは、**両方のアカウントで許可が必要**です。

```mermaid
flowchart LR
    subgraph A["アカウント A（111111111111）"]
        R["ロール app-role<br/>アイデンティティポリシー:<br/>s3:GetObject on<br/>arn:aws:s3:::b-bucket/*"]
    end
    subgraph B["アカウント B（222222222222）"]
        S3[("b-bucket<br/>バケットポリシー:<br/>Principal: arn:aws:iam::111111111111:role/app-role<br/>Allow s3:GetObject")]
    end
    R -->|"両方で Allow → 許可<br/>どちらかが欠ける → 拒否"| S3
```

| アカウント A のアイデンティティポリシー | アカウント B のリソースポリシー | 結果 |
|:-:|:-:|:-:|
| Allow | Allow | ✅ |
| Allow | なし | ❌ |
| なし | Allow | ❌ |

**もう1つの方法**：アカウント B に**ロール**を作り、アカウント A のプリンシパルがそれを**引き受ける**（AssumeRole）。この場合、アクセスするときのプリンシパルはアカウント B のロールなので、アカウント B の中の評価になります。

| 方法 | 特徴 |
|---|---|
| リソースベースポリシー | 呼び出し元は**自分の権限を保ったまま**アクセスする。リソースベースポリシーをサポートするサービスでしか使えない |
| ロールを引き受ける | 呼び出し元は**元の権限を一時的に手放す**。どのサービスでも使える |

!!! warning "KMS のクロスアカウントは両方必要"
    KMS キーを別のアカウントから使うには、(1) **キーポリシー**で、そのアカウント（またはプリンシパル）を許可し、(2) 使う側のアカウントの **IAM ポリシー**で、そのキーの ARN に対する `kms:Decrypt` などを許可する必要があります。S3 の SSE-KMS で暗号化されたオブジェクトをクロスアカウントで読むときは、**S3 のバケットポリシー、KMS のキーポリシー、呼び出し元の IAM ポリシーの3つ**がそろっている必要があります。

## STS とロール

### AssumeRole の流れ

```mermaid
sequenceDiagram
    participant U as 呼び出し元<br/>（アカウント A のユーザー）
    participant STS as AWS STS
    participant R as ロール（アカウント B）
    participant S as AWS サービス（アカウント B）
    U->>STS: AssumeRole(RoleArn, RoleSessionName,<br/>ExternalId?, SerialNumber+TokenCode?, Policy?)
    STS->>R: 信頼ポリシーを確認<br/>Principal に A が含まれるか? 条件は?
    STS->>STS: 呼び出し元の権限ポリシーで<br/>sts:AssumeRole が許可されているか?
    STS->>U: 一時的な認証情報<br/>AccessKeyId / SecretAccessKey / SessionToken<br/>（既定 1時間、最大 12時間）
    U->>S: 一時的な認証情報で API 呼び出し
```

ロールには2つのポリシーがあります。

| ポリシー | 役割 | 例 |
|---|---|---|
| **信頼ポリシー**（Trust Policy） | **誰が**このロールを引き受けられるか。ロールの**リソースベースポリシー** | `"Principal": {"AWS": "arn:aws:iam::111111111111:root"}` |
| **権限ポリシー** | 引き受けた後に**何ができるか** | `s3:GetObject` など |

!!! warning "信頼ポリシーの `:root` の意味"
    `"Principal": {"AWS": "arn:aws:iam::111111111111:root"}` は「アカウント 111111111111 の**ルートユーザー**」ではなく、「**アカウント 111111111111 全体**（そのアカウントの管理者が IAM ポリシーで許可したプリンシパル）」を意味します。アカウント A の側で、誰に `sts:AssumeRole` を許可するかを管理します。

### 混乱した代理問題（Confused Deputy）と外部 ID

```mermaid
sequenceDiagram
    participant ATK as 攻撃者（SaaS の別の顧客）
    participant SaaS as SaaS 事業者<br/>（代理人 Deputy）
    participant V as 被害者のアカウント<br/>（SaaS 用のロールあり）
    ATK->>SaaS: 「私のロールはこれです」と<br/>被害者のロールの ARN を登録
    SaaS->>V: AssumeRole（被害者のロール）
    Note over V: 信頼ポリシーは SaaS 事業者を信頼しているので成功してしまう
    SaaS->>ATK: 被害者のデータを攻撃者に提供
```

**対策**：被害者はロールの信頼ポリシーに、**SaaS 事業者が顧客ごとに発行する一意な外部 ID**（`sts:ExternalId`）を条件として入れます。攻撃者は被害者の外部 ID を指定できない（SaaS 事業者は、攻撃者のアカウントに紐づく外部 ID しか使わない）ので、引き受けに失敗します。

```json
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::999999999999:root"},
  "Action": "sts:AssumeRole",
  "Condition": {"StringEquals": {"sts:ExternalId": "customer-7f3a9b"}}
}
```

**AWS のサービスによる混乱した代理問題**：AWS のサービス（例：S3 のイベント通知が SNS に発行する）がリソースにアクセスするときは、リソースベースポリシーで `aws:SourceArn` や `aws:SourceAccount` を条件に入れて、**自分のリソースからの呼び出しだけ**に限定します。

### その他の STS API

| API | 用途 |
|---|---|
| `AssumeRole` | IAM のプリンシパルがロールを引き受ける |
| `AssumeRoleWithSAML` | SAML の IdP で認証した利用者がロールを引き受ける |
| `AssumeRoleWithWebIdentity` | OIDC の IdP（Cognito、Google、GitHub Actions、EKS の IRSA など）のトークンでロールを引き受ける |
| `GetSessionToken` | IAM ユーザーが **MFA 付き**の一時的な認証情報を取得する（MFA 必須の API を CLI から呼ぶとき） |
| `GetFederationToken` | 代理で、フェデレーションユーザーの一時的な認証情報を発行する（レガシー） |
| `AssumeRoot` | メンバーアカウントのルートの特権作業を一時的に行う |
| `GetCallerIdentity` | 「自分は誰か」を確認する（**権限がなくても常に成功**する） |

### iam:PassRole

EC2 にロールを付けたり、Lambda に実行ロールを設定したりするには、**`iam:PassRole`** の権限が必要です。

!!! danger "PassRole による権限昇格"
    `ec2:RunInstances` と、**管理者ロールに対する** `iam:PassRole` を持つユーザーは、管理者ロールを付けた EC2 を起動し、その中から管理者として操作できてしまいます。`iam:PassRole` は、**渡せるロールを `Resource` で限定し**、`iam:PassedToService` の条件で渡せるサービスも限定します。

```json
{
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::111111111111:role/app-ec2-*",
  "Condition": {"StringEquals": {"iam:PassedToService": "ec2.amazonaws.com"}}
}
```

### セッションの失効

一時的な認証情報は、**発行された後に個別に無効化できません**。ロールの認証情報が盗まれた場合は：

1. ロールに、**`aws:TokenIssueTime` が特定の時刻より前のセッションをすべて拒否する**ポリシーを付けます。コンソールの「アクティブなセッションを無効化」（Revoke active sessions）ボタンが、まさにこれ（`AWSRevokeOlderSessions` というインラインポリシー）を追加します。
2. 根本的な原因（盗まれた経路）を塞ぎます。

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {"DateLessThan": {"aws:TokenIssueTime": "2026-12-25T09:00:00Z"}}
}
```

## 重要な条件キー

| 条件キー | 用途 |
|---|---|
| `aws:PrincipalOrgID` | **自分の組織（Organizations）内のプリンシパルだけ**を許可する。バケットポリシーで、アカウントを1つずつ列挙しなくて済む |
| `aws:PrincipalOrgPaths` | 特定の OU 配下のプリンシパルだけを許可する |
| `aws:ResourceOrgID` | 自分の組織内の**リソース**にだけアクセスを許可する（データの持ち出し対策） |
| `aws:SourceIp` | 送信元の IP アドレス。**VPC エンドポイント経由の通信では使えない**（プライベート IP になるため） |
| `aws:SourceVpc` / `aws:SourceVpce` | 特定の VPC / VPC エンドポイントから来たリクエストだけを許可する |
| `aws:VpcSourceIp` | VPC エンドポイント経由のときの、送信元のプライベート IP |
| `aws:SecureTransport` | TLS を使っているか。**`false` なら Deny** で HTTPS を強制する |
| `aws:MultiFactorAuthPresent` | MFA で認証したか。※ 長期のアクセスキーでの呼び出しでは**キー自体が存在しない**ので、`BoolIfExists` を使う |
| `aws:MultiFactorAuthAge` | MFA で認証してからの秒数 |
| `aws:RequestedRegion` | 使えるリージョンを制限する（SCP でよく使う） |
| `aws:PrincipalTag/キー` / `aws:ResourceTag/キー` / `aws:RequestTag/キー` | ABAC |
| `aws:CalledVia` / `aws:ViaAWSService` | AWS のサービスが代理で呼び出したか（例：CloudFormation 経由のときだけ許可する） |
| `aws:PrincipalArn` | プリンシパルの ARN。SCP で「特定の管理用ロールは例外にする」のに使う |
| `aws:PrincipalIsAWSService` | 呼び出し元が AWS のサービスか |
| `kms:ViaService` | **特定のサービス経由**でだけ KMS キーを使わせる（例：S3 経由でだけ復号できる） |
| `kms:EncryptionContext:キー` | 暗号化コンテキストで制限する |
| `s3:x-amz-server-side-encryption` | アップロード時の暗号化方式を強制する |

### データ境界（Data Perimeter）

`aws:PrincipalOrgID`、`aws:ResourceOrgID`、`aws:SourceVpce` などを組み合わせて、「**信頼できる ID** が、**信頼できるリソース**に、**想定したネットワーク**からだけアクセスできる」という境界を作る考え方です。

```mermaid
flowchart TB
    subgraph PER["データ境界"]
        ID["信頼できる ID<br/>自組織のプリンシパル<br/>（aws:PrincipalOrgID）"]
        RES["信頼できるリソース<br/>自組織のリソース<br/>（aws:ResourceOrgID）"]
        NET["想定したネットワーク<br/>自社の VPC / IP<br/>（aws:SourceVpc, aws:SourceIp）"]
    end
    ID -->|"SCP: 組織外のリソースへのアクセスを拒否"| RES
    RES -->|"RCP / リソースポリシー: 組織外のプリンシパルを拒否"| ID
    NET -->|"VPC エンドポイントポリシー"| RES
```

| 制御 | 実装 |
|---|---|
| 自分のリソースに、**外部の ID** がアクセスできないように | **RCP** またはリソースポリシーで、`aws:PrincipalOrgID` が自組織でない場合を Deny |
| 自分の ID が、**外部のリソース**（攻撃者のバケット）にデータを持ち出せないように | **SCP** または **VPC エンドポイントポリシー**で、`aws:ResourceOrgID` が自組織でない場合を Deny |
| 自分のリソースに、**想定外のネットワーク**からアクセスできないように | リソースポリシーや RCP で、`aws:SourceVpc` / `aws:SourceIp` 以外を Deny |

## SCP と RCP

### SCP（サービスコントロールポリシー）

- **プリンシパル**（IAM ユーザー、ロール、ルートユーザー）の最大権限を決めます。
- **管理アカウントには影響しません**（だから、管理アカウントではワークロードを動かしてはいけません）。
- **サービスにリンクされたロールには影響しません**。
- SCP は許可を与えません。既定の `FullAWSAccess` が付いているので、普通は**拒否リスト方式**（Deny を書く）で運用します。

よく使う SCP の例：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyLeaveOrgAndDisableSecurity",
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization",
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromMasterAccount",
        "config:StopConfigurationRecorder",
        "config:DeleteConfigurationRecorder"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {"aws:PrincipalArn": "arn:aws:iam::*:role/SecurityAdminRole"}
      }
    },
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "NotAction": ["iam:*", "sts:*", "organizations:*", "cloudfront:*", "route53:*", "support:*"],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {"aws:RequestedRegion": ["ap-northeast-1", "ap-northeast-3"]}
      }
    }
  ]
}
```

!!! tip "リージョン制限の SCP に NotAction がある理由"
    IAM、STS、CloudFront、Route 53 などの**グローバルサービス**は、`us-east-1` のエンドポイントで処理されます。これらを除外しないと、東京リージョンしか許可しない SCP で、IAM の操作までできなくなります。

### RCP（リソースコントロールポリシー）

2024年11月に追加された、**リソース側**の最大権限を決めるポリシーです。

- 対応するサービスのリソースに適用されます（**S3、STS、KMS、SQS、Secrets Manager** など。対応サービスは順次増えています）。
- **組織の外のプリンシパル**からのアクセスにも効きます（SCP は自組織のプリンシパルにしか効きません）。
- 管理アカウントのリソースと、サービスにリンクされたロールには影響しません。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceOrgIdentities",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:*", "sqs:*", "kms:*", "secretsmanager:*", "sts:AssumeRole"],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {"aws:PrincipalOrgID": "o-exampleorg"},
        "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
      }
    }
  ]
}
```

**SCP と RCP の使い分け**：

| | SCP | RCP |
|---|---|---|
| 制限の対象 | 自組織の**プリンシパル**が何をできるか | 自組織の**リソース**に、誰が何をできるか |
| 典型的な用途 | セキュリティサービスの停止を禁止、リージョンの制限 | **外部のアカウントからのアクセスを禁止**、TLS の強制 |
| 外部のプリンシパルへの効果 | なし | あり |

## アクセス許可の境界（Permissions Boundary）

**権限の委任**のための仕組みです。

**典型的なシナリオ**：開発者に「自分でロールを作って Lambda に付けてよい」という権限を与えたい。でも、開発者が `AdministratorAccess` を付けたロールを作ると、権限昇格になってしまう。

```json
{
  "Sid": "AllowCreateRoleOnlyWithBoundary",
  "Effect": "Allow",
  "Action": ["iam:CreateRole", "iam:AttachRolePolicy", "iam:PutRolePolicy"],
  "Resource": "arn:aws:iam::111111111111:role/dev-*",
  "Condition": {
    "StringEquals": {
      "iam:PermissionsBoundary": "arn:aws:iam::111111111111:policy/DevBoundary"
    }
  }
}
```

開発者は「`DevBoundary` を境界として付けたロール」しか作れません。そのロールにどんなポリシーを付けても、`DevBoundary` の範囲を超えられません。さらに、開発者が境界を外したり、境界のポリシーそのものを書き換えたりできないように、`iam:DeleteRolePermissionsBoundary` や、`DevBoundary` への `iam:CreatePolicyVersion` を Deny しておきます。

## フェデレーション

### IAM Identity Center（旧 AWS SSO）

**複数のアカウントへの人のアクセスを管理する推奨の方法**です。

```mermaid
flowchart LR
    IdP["外部 IdP<br/>Entra ID / Okta / Google<br/>（SAML 2.0 + SCIM）"] -->|"認証 / ユーザーとグループの同期"| IDC
    subgraph MGMT["管理アカウント or 委任管理者"]
        IDC["IAM Identity Center<br/>ユーザー / グループ<br/>許可セット（Permission Set）"]
    end
    IDC -->|"許可セット → 各アカウントに<br/>ロールとして自動作成"| A1["本番アカウント<br/>AWSReservedSSO_ReadOnly_..."]
    IDC --> A2["開発アカウント<br/>AWSReservedSSO_Developer_..."]
    IDC --> A3["セキュリティアカウント<br/>AWSReservedSSO_SecurityAudit_..."]
    U([利用者]) -->|"AWS アクセスポータル<br/>/ aws sso login"| IDC
```

- **許可セット**（Permission Set）：ポリシーのテンプレート。アカウントに割り当てると、そのアカウントに IAM ロールが自動で作られます。
- ID ソースは、Identity Center のディレクトリ、**Active Directory**（AWS Managed Microsoft AD、AD Connector）、**外部の IdP**（SAML 2.0。ユーザーとグループの自動プロビジョニングには **SCIM**）から選べます。
- **ABAC**：IdP の属性（部署、コストセンター）をセッションタグとして渡せます。
- **一時的な昇格アクセス**（TEAM などのソリューション）や、CLI の `aws sso login` にも対応しています。

### IAM の SAML / OIDC ID プロバイダー

Identity Center を使わずに、各アカウントの IAM に直接 IdP を登録する方法です。単一のアカウントや、特殊な要件の場合に使います。

### Amazon Cognito

**アプリケーションの利用者（顧客）**の認証のためのサービスです。

| 機能 | 役割 | 出力 |
|---|---|---|
| **ユーザープール** | **認証**：ユーザーディレクトリ、サインアップ・サインイン、MFA、ソーシャルログイン、SAML/OIDC 連携、Lambda トリガー | **JWT**（ID トークン、アクセストークン、リフレッシュトークン） |
| **アイデンティティプール**（フェデレーテッドアイデンティティ） | **AWS の認証情報の発行**：ユーザープールや外部の IdP のトークンを、AWS の一時的な認証情報に交換する | **AWS の一時的な認証情報**（STS） |

```mermaid
sequenceDiagram
    participant App as モバイルアプリ
    participant UP as Cognito ユーザープール
    participant IP as Cognito アイデンティティプール
    participant STS as STS
    participant S3 as S3
    App->>UP: サインイン（ID / パスワード + MFA）
    UP->>App: ID トークン（JWT）
    App->>IP: ID トークンを提示
    IP->>STS: AssumeRoleWithWebIdentity<br/>（認証済みロール）
    STS->>IP: 一時的な認証情報
    IP->>App: 一時的な認証情報
    App->>S3: 自分のフォルダだけにアクセス<br/>（ポリシー変数 ${cognito-identity.amazonaws.com:sub}）
```

!!! tip "試験での使い分け"
    - 「アプリの利用者にサインアップとログインの機能を付けたい」→ **ユーザープール**
    - 「モバイルアプリから、利用者ごとに S3 に直接アップロードさせたい」→ **アイデンティティプール**（＋ユーザープール）
    - 「API Gateway の API を、ログインした利用者だけに使わせたい」→ **ユーザープール + API Gateway の Cognito オーソライザー**
    - 「社員が AWS コンソールに SSO したい」→ Cognito ではなく **IAM Identity Center**

    Cognito ユーザープールには、**脅威保護**（旧アドバンストセキュリティ：漏えいした認証情報の検出、リスクに応じた適応型認証）の機能があります。

### IAM Roles Anywhere

**AWS の外**（オンプレミスのサーバー、他のクラウド）で動くワークロードが、**X.509 証明書**を使って、IAM ロールの一時的な認証情報を取得する仕組みです。

- **トラストアンカー**として、AWS Private CA か、自社の CA の証明書を登録します。
- **プロファイル**で、引き受けられるロールを指定します。
- 長期のアクセスキーをオンプレミスのサーバーに置かなくて済みます。

### EKS のワークロードの認証

| 方式 | 仕組み | 特徴 |
|---|---|---|
| **IRSA**（IAM Roles for Service Accounts） | クラスターの **OIDC プロバイダー**を IAM に登録し、Kubernetes のサービスアカウントのトークンで `AssumeRoleWithWebIdentity` する | 以前からの方式。ロールの信頼ポリシーに、クラスターの OIDC プロバイダーとサービスアカウント名を書く |
| **EKS Pod Identity** | EKS の Pod Identity Agent が、`pods.eks.amazonaws.com` のサービスプリンシパルで認証情報を発行する | 2023年からの新しい方式。**OIDC プロバイダーの登録が不要**、信頼ポリシーが共通、ロールのセッションタグで ABAC ができる |

!!! warning "ノードのロールに頼らない"
    Pod にロールを割り当てずに、**ノード（EC2）のインスタンスロール**に権限を付けると、そのノードで動くすべての Pod がその権限を使えてしまいます。また、Pod から IMDS にアクセスしてノードの認証情報を取れないように、IMDSv2 のホップ数の制限（`HttpPutResponseHopLimit = 1`）を検討します。

また、Kubernetes 側の認可（誰が `kubectl` で何をできるか）は、以前の `aws-auth` ConfigMap に代わって、**EKS アクセスエントリ**（Access Entries）で IAM のプリンシパルと Kubernetes の権限を対応付けるのが推奨です。

## ABAC（属性ベースアクセス制御）

**プリンシパルのタグ**と**リソースのタグ**が一致するときに許可する、という書き方をします。

```json
{
  "Effect": "Allow",
  "Action": ["ec2:StartInstances", "ec2:StopInstances"],
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringEquals": {"aws:ResourceTag/Project": "${aws:PrincipalTag/Project}"}
  }
}
```

| | RBAC（従来） | ABAC |
|---|---|---|
| 新しいプロジェクトが増えたら | ポリシーを追加・修正する | **タグを付けるだけ**（ポリシーは変えない） |
| ポリシーの数 | プロジェクトやチームの数だけ増える | 少ない |
| 注意点 | | **タグを付け替えられないように**する（`aws:RequestTag` と `aws:TagKeys` で、タグの作成と変更を制限する） |

!!! danger "ABAC の落とし穴：タグの書き換え"
    利用者が自分で `ec2:CreateTags` を使って、他のプロジェクトのインスタンスのタグを書き換えられると、ABAC は意味がなくなります。タグの変更を、管理者だけに限定するか、「自分のプロジェクトのタグしか付けられない」ように条件で制限します。SCP で、特定のタグキーの変更を禁止する方法もあります。

## Amazon Verified Permissions

**アプリケーションの中の**認可（「このユーザーは、この文書を編集できるか」）を、外部のポリシーエンジンに任せるサービスです。

- ポリシーは **Cedar** という言語で書きます（AWS がオープンソースで公開）。
- RBAC と ABAC の両方を表現できます。
- Cognito や外部の IdP のトークンと連携できます。
- **IAM との違い**：IAM は「AWS のリソースへのアクセス」の認可、Verified Permissions は「**自分のアプリの中のリソース**へのアクセス」の認可です。

```
permit (
  principal in Role::"editor",
  action == Action::"editDocument",
  resource
)
when { resource.owner == principal || resource.department == principal.department };
```

## IAM Access Analyzer

| 機能 | 内容 |
|---|---|
| **外部アクセスの検出** | リソースポリシーを**数学的な推論（自動推論）**で分析し、**信頼ゾーン（アカウントまたは組織）の外部**からアクセスできるリソースを見つける。S3、IAM ロール、KMS、Lambda、SQS、Secrets Manager、SNS、EBS スナップショット、RDS スナップショット、ECR、DynamoDB など |
| **内部アクセスの検出** | 組織の**内部**の、どのプリンシパルが重要なリソースにアクセスできるかを見つける |
| **未使用のアクセスの検出**（有料） | 使われていないロール、アクセスキー、パスワード、**使われていない権限**を見つける |
| **ポリシーの検証** | ポリシーの文法エラーや、ベストプラクティスに反する書き方（`NotPrincipal` の使用など）を指摘する |
| **カスタムポリシーチェック** | 「このポリシーは、以前より権限を広げていないか（`CheckNoNewAccess`）」「特定の危険なアクションを許可していないか（`CheckAccessNotGranted`）」「公開アクセスを許可していないか（`CheckNoPublicAccess`）」を、**CI/CD の中で**自動で確認する |
| **ポリシーの生成** | **CloudTrail のログ**から、実際に使われたアクションに基づいて、最小権限のポリシーを生成する |

!!! tip "最小権限への道筋"
    1. 最初は少し広めの権限（AWS 管理ポリシー）で始める
    2. **Access Analyzer のポリシー生成**で、実際に使ったアクションからポリシーを作る
    3. **未使用のアクセスの検出**や **IAM の最終アクセス情報**（Access Advisor）で、使っていない権限を削る
    4. **カスタムポリシーチェック**を CI/CD に入れて、権限が勝手に広がらないようにする

### その他の確認の道具

- **IAM 認証情報レポート**：アカウントのすべての IAM ユーザーの、パスワード、アクセスキー、MFA の状態の一覧（CSV）
- **最終アクセス情報**（Access Advisor）：ユーザーやロールが、各サービスに最後にアクセスした日時
- **IAM ポリシーシミュレーター**：ポリシーで特定の操作が許可されるかを試す
- **CloudTrail**：実際に誰が何をしたか

## 理解度チェック

??? question "Q1. 開発者のロールに `AdministratorAccess` が付いているのに、S3 バケットのオブジェクトを読めない。考えられる原因を4つ挙げて。"
    (1) **バケットポリシーに明示的な Deny** がある（例：特定の VPC エンドポイント以外からのアクセスを拒否）。(2) **SCP や RCP** で拒否されている。(3) オブジェクトが **SSE-KMS で暗号化**されていて、**KMS のキーポリシー**でそのロールが許可されていない（`AdministratorAccess` は IAM のポリシーなので、キーポリシーがアカウントへの委任を許可していなければ効かない）。(4) **アクセス許可の境界**やセッションポリシーで制限されている。他にも、オブジェクトの所有者が別のアカウントで ACL が有効な場合などがあります。

??? question "Q2. 組織内のすべてのアカウントから読めるバケットを作りたい。アカウントは頻繁に増える。バケットポリシーをどう書く？"
    `"Principal": "*"` とし、条件に `"StringEquals": {"aws:PrincipalOrgID": "o-xxxxxxxx"}` を入れます。アカウントを列挙しなくても、組織に新しく加わったアカウントにも自動で適用されます。アカウントの側でも、IAM ポリシーで `s3:GetObject` を許可する必要がある点に注意してください（クロスアカウントなので両方が必要）。

??? question "Q3. ある SaaS に、自社アカウントの監視のためのロールを作って渡した。どんな条件を信頼ポリシーに入れるべき？"
    SaaS 事業者が発行した**外部 ID**（`sts:ExternalId`）の条件を入れます。これで、他の顧客が自社のロールの ARN を指定しても、SaaS 事業者がそのロールを引き受けられなくなり、混乱した代理問題を防げます。権限ポリシーは、監視に必要な読み取り専用の範囲に絞ります。

??? question "Q4. EC2 インスタンスのロールの認証情報が漏えいし、外部の IP アドレスから使われていることを GuardDuty が検知した。すぐにすべきことは？"
    (1) ロールに、**`aws:TokenIssueTime` が現在より前のセッションをすべて拒否する**ポリシーを付けます（「アクティブなセッションを無効化」）。一時的な認証情報は個別に無効化できないので、この方法を使います。正規のインスタンスは新しい認証情報を自動で取り直すので、業務への影響は小さく済みます。(2) 漏えいの原因（SSRF、IMDSv1、インスタンスへの侵入）を調べ、IMDSv2 を必須にするなどの対策をします。(3) CloudTrail で、盗まれた認証情報で何が行われたかを調べます。

## 参考文献・リンク

- [IAM User Guide: Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)：**評価ロジックの一次情報**です。フローチャートがあります。必読。
- [IAM User Guide: Cross-account policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html)
- [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)：条件キーの完全な一覧です。
- [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)：サービスごとのアクション、リソース、条件キーの一覧。ポリシーを書くときの辞書です。
- [The confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [Data perimeters on AWS](https://aws.amazon.com/identity/data-perimeters-on-aws/) / [data-perimeter-policy-examples（GitHub）](https://github.com/aws-samples/data-perimeter-policy-examples)：SCP、RCP、VPC エンドポイントポリシーの実例集です。
- [service-control-policy-examples（GitHub）](https://github.com/aws-samples/service-control-policy-examples)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [Cedar Policy Language](https://www.cedarpolicy.com/)：ブラウザで試せる Playground があります。
- [EKS Best Practices Guide – Identity and Access Management](https://docs.aws.amazon.com/eks/latest/best-practices/identity-and-access-management.html)
- [AWS re:Inforce / re:Invent の講演 "IAM policy evaluation deep dive"](https://www.youtube.com/results?search_query=aws+iam+policy+evaluation+deep+dive)：YouTube で検索してください。毎年のように深掘りの講演があります。
- [Rhino Security Labs: AWS IAM Privilege Escalation Methods](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/)：攻撃者の視点での、IAM の権限昇格の手口の一覧です。
- [IAM Policy Simulator](https://policysim.aws.amazon.com/)
