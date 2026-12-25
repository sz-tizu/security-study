# データ保護と KMS

<span class="tag-aws">AWS ドメイン5（18%）</span>

このドメインの中心は **AWS KMS** です。[暗号技術](../fundamentals/crypto.md)の章で学んだハイブリッド暗号の考え方が、そのまま KMS の**エンベロープ暗号化**になっています。

## AWS KMS の基本

### KMS キーの種類（管理の主体）

| 種類 | 作成・管理 | キーポリシーの変更 | ローテーション | 料金 | 例 |
|---|---|---|---|---|---|
| **カスタマーマネージドキー** | 利用者 | **できる** | 自動（設定）+ オンデマンド | 月額 + API | 自分で作ったキー |
| **AWS マネージドキー** | AWS（利用者のアカウントに作られる） | **できない** | 自動（毎年） | API のみ | `aws/s3`、`aws/ebs`、`aws/rds` |
| **AWS 所有のキー** | AWS（AWS のアカウントにある） | できない（見えない） | AWS が管理 | 無料 | DynamoDB の既定の暗号化、SSE-S3 の内部 |

!!! warning "AWS マネージドキーの制約"
    AWS マネージドキーは**キーポリシーを変更できない**ので、**他のアカウントに使わせることができません**。クロスアカウントでの共有（スナップショット、S3 のオブジェクト）、細かいアクセス制御、キーの削除などが必要なら、**カスタマーマネージドキー**を使います。試験の定番の論点です。

### キーの種類（暗号の方式）

| 種類 | 用途 | 備考 |
|---|---|---|
| **対称キー**（AES-256-GCM） | 暗号化・復号、データキーの生成 | 既定。**キーは KMS の外に出ない** |
| **非対称キー**（RSA、ECC、ML-DSA） | 暗号化・復号（RSA）、署名・検証（RSA、ECC、ML-DSA）、鍵の合意（ECC） | **公開鍵はダウンロードできる**（KMS の外で検証や暗号化ができる） |
| **HMAC キー** | MAC の生成・検証（`GenerateMac` / `VerifyMac`） | トークンの改ざん防止など |

### KMS の信頼の基盤

- KMS キーの鍵素材は、**FIPS 140-3 セキュリティレベル 3** の認定を受けた HSM の中で生成・使用され、**平文で HSM の外に出ることはありません**。
- AWS の従業員も、鍵素材を取り出せないように設計されています。
- KMS のすべての API の呼び出しは、**CloudTrail に記録されます**。誰が、いつ、どのキーで、何を復号したかが追跡できます。

## エンベロープ暗号化

KMS の `Encrypt` API で直接暗号化できるのは、**最大 4 KB** のデータだけです。大きなデータは、**データキー**で暗号化し、データキーを KMS キーで暗号化します。

```mermaid
sequenceDiagram
    participant App as アプリ（S3、EBS などのサービス）
    participant KMS as AWS KMS
    Note over App,KMS: 暗号化
    App->>KMS: GenerateDataKey(KeyId, EncryptionContext)
    KMS->>KMS: データキーを生成し、KMS キーで暗号化
    KMS->>App: 平文のデータキー + 暗号化されたデータキー
    App->>App: 平文のデータキーでデータを暗号化（AES-GCM）
    App->>App: 平文のデータキーをメモリから消去
    App->>App: 暗号化データ + 暗号化されたデータキー を一緒に保存
    Note over App,KMS: 復号
    App->>KMS: Decrypt(暗号化されたデータキー, EncryptionContext)
    KMS->>KMS: キーポリシー / IAM / グラントを確認
    KMS->>App: 平文のデータキー
    App->>App: データを復号し、データキーを消去
```

**なぜエンベロープ暗号化なのか**：

1. **性能**：大きなデータをネットワーク越しに KMS に送らなくて済みます。暗号化はローカルで、速い共通鍵暗号で行います。
2. **KMS キーが外に出ない**：KMS キーは HSM の中に留まり、扱うのはデータキーだけです。
3. **ローテーションが楽**：KMS キーを新しくしても、データを暗号化し直す必要がありません（古いバージョンのキーも保持されるので、古いデータキーも復号できる）。
4. **アクセス制御と監査が一元化される**：データを読むには `kms:Decrypt` が必要なので、データの保存場所（S3 など）の権限に加えて、**KMS のキーポリシーでもう一段の制御**ができ、すべての復号が CloudTrail に残ります。

**関連する API**：

| API | 内容 |
|---|---|
| `GenerateDataKey` | 平文と暗号化済みのデータキーを返す（すぐに暗号化するとき） |
| `GenerateDataKeyWithoutPlaintext` | 暗号化済みのデータキーだけを返す（後で使うとき。今は平文の鍵を持ちたくないとき） |
| `GenerateDataKeyPair` | 非対称のデータキーのペア |
| `Encrypt` / `Decrypt` | 4 KB までのデータを直接暗号化・復号 |
| `ReEncrypt` | 暗号文を、平文を外に出さずに別のキーで暗号化し直す |
| `GenerateRandom` | 暗号的に安全な乱数 |

**AWS Encryption SDK**：エンベロープ暗号化をアプリで実装するためのライブラリです。データキーのキャッシュ（KMS の API の呼び出しを減らす）や、複数のリージョンのキーで暗号化する機能があります。

## キーのアクセス制御

### キーポリシーが最上位

KMS では、**キーポリシーが必須で、最も重要**です。**キーポリシーで許可しない限り、IAM ポリシーだけではキーを使えません**。これが IAM の他のサービスとの大きな違いです。

既定のキーポリシーには、次の記述が含まれます。

```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111111111111:root"},
  "Action": "kms:*",
  "Resource": "*"
}
```

この文は「アカウントのルートユーザーに全権限を与える」ではなく、「**このアカウントの IAM ポリシーで、このキーへのアクセスを管理することを許可する**」という意味です。この文がないキーは、**キーポリシーに直接書かれたプリンシパルしか使えません**。IAM の `AdministratorAccess` を持っていても使えない、ということが起きます。

```mermaid
flowchart TD
    Q([キーを使うリクエスト]) --> KP{キーポリシーで<br/>プリンシパルを<br/>直接許可?}
    KP -->|Yes| OK([✅ 許可<br/>※ 明示的な Deny や SCP がない場合])
    KP -->|No| ROOT{キーポリシーに<br/>アカウントへの委任<br/>（:root）がある?}
    ROOT -->|No| NG([❌ 拒否<br/>IAM ポリシーがあっても])
    ROOT -->|Yes| IAMP{IAM ポリシーで<br/>許可?}
    IAMP -->|Yes| OK
    IAMP -->|No| GR{グラントで許可?}
    GR -->|Yes| OK
    GR -->|No| NG
```

!!! danger "キーが管理できなくなる事故"
    キーポリシーから、アカウントへの委任と、すべての管理者を削除してしまうと、**誰もそのキーを管理できなくなります**。この場合は AWS サポートに連絡する必要があります。KMS は、キーポリシーの作成時に「この変更で、あなた自身がキーを管理できなくなる」という安全チェック（`BypassPolicyLockoutSafetyCheck`）を行っています。

### 職務分離：キーの管理者とキーの利用者

キーポリシーでは、**キーの管理者**（キーの設定やポリシーの変更、削除のスケジュールはできるが、暗号化・復号はできない）と、**キーの利用者**（暗号化・復号はできるが、キーの管理はできない）を分けるのが推奨です。

```json
[
  {
    "Sid": "KeyAdministrators",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::111111111111:role/KeyAdminRole"},
    "Action": ["kms:Create*", "kms:Describe*", "kms:Enable*", "kms:List*", "kms:Put*",
               "kms:Update*", "kms:Revoke*", "kms:Disable*", "kms:Get*", "kms:Delete*",
               "kms:TagResource", "kms:UntagResource", "kms:ScheduleKeyDeletion",
               "kms:CancelKeyDeletion", "kms:RotateKeyOnDemand"],
    "Resource": "*"
  },
  {
    "Sid": "KeyUsersViaS3Only",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::111111111111:role/AppRole"},
    "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"],
    "Resource": "*",
    "Condition": {"StringEquals": {"kms:ViaService": "s3.ap-northeast-1.amazonaws.com"}}
  }
]
```

`kms:ViaService` の条件で、「このロールは、**S3 を経由したときだけ**このキーを使える（KMS の API を直接呼んで復号することはできない）」と制限しています。

### グラント（Grant）

キーポリシーを変えずに、**特定のプリンシパルに、一時的・限定的に**キーの使用を許可する仕組みです。

- AWS のサービス（EBS、RDS など）が、利用者の代わりにキーを使うときに、内部でグラントを作ります（だから、サービスを使う側に `kms:CreateGrant` の権限が必要になることがあります）。
- グラントは**取り消せます**（`RevokeGrant`、`RetireGrant`）。
- 条件として、暗号化コンテキストを指定できます。
- グラントの反映には最終的な整合性の遅れがあるので、すぐに使いたいときは**グラントトークン**を使います。

### 暗号化コンテキスト

**暗号化コンテキスト**は、暗号化のときに渡す、秘密ではない**キーと値のペア**です。

- 同じ暗号化コンテキストを渡さないと、**復号できません**（AEAD の「関連データ（AAD）」として、暗号文に暗号的に結びつけられる）。
- **CloudTrail に記録される**ので、「何のデータを復号したか」が監査できます。
- キーポリシーや IAM ポリシーの条件（`kms:EncryptionContext:キー`）に使えます。

```json
"Condition": {
  "StringEquals": {"kms:EncryptionContext:tenant-id": "${aws:PrincipalTag/tenant-id}"}
}
```

これで、マルチテナントのアプリで、**テナント A のロールは、テナント A のコンテキストで暗号化されたデータしか復号できない**、という制御ができます。

!!! tip "S3 や EBS も暗号化コンテキストを使っている"
    S3 の SSE-KMS は、暗号化コンテキストとして `aws:s3:arn`（オブジェクトやバケットの ARN）を使います。CloudTrail の KMS の `Decrypt` イベントを見ると、どのオブジェクトの復号だったかがわかります。

## キーのライフサイクル

### ローテーション

| キーの種類 | 自動ローテーション |
|---|---|
| カスタマーマネージドの**対称キー**（KMS で生成した鍵素材） | **有効にできる**。期間は **90〜2,560日**（既定は365日）。**オンデマンドのローテーション**も可能 |
| AWS マネージドキー | 自動（毎年）。変更できない |
| 非対称キー、HMAC キー | 自動ローテーションには**非対応**（手動で新しいキーを作り、エイリアスを付け替える） |
| **インポートした鍵素材**のキー | 自動ローテーションは非対応。オンデマンドで新しい鍵素材をインポートしてローテーションする、または手動ローテーション |
| カスタムキーストアのキー | 自動ローテーションは非対応 |

- ローテーションしても、**キー ID と ARN は変わらず**、古いバージョンの鍵素材も保持されるので、古いデータも復号できます。データを暗号化し直す必要はありません。
- **手動ローテーション**：新しいキーを作り、**エイリアス**（`alias/app-key`）を新しいキーに付け替えます。アプリがエイリアスでキーを参照していれば、コードを変えなくて済みます。古いキーは、古いデータの復号のために残しておきます。

### キーの無効化と削除

- **無効化**（Disable）：すぐに使えなくなりますが、**元に戻せます**。まずはこちら。
- **削除**（ScheduleKeyDeletion）：**7〜30日の待機期間**（既定は30日）の後に削除されます。待機期間中はキャンセルできます。**削除すると、そのキーで暗号化されたデータは、二度と復号できません**。
- 削除の前に、CloudTrail で、そのキーが最近使われていないかを確認します。待機期間中にキーを使おうとした操作を検知するように、CloudWatch のアラームを設定しておくのが推奨です。

### 鍵素材のインポート（BYOK）

自社で生成した鍵素材を KMS にインポートできます。

- 用途：規制で「鍵は自社で生成しなければならない」場合、鍵のコピーを自社でも持っておきたい場合、**有効期限を設定**したい場合、**すぐに鍵素材を削除**したい場合（`DeleteImportedKeyMaterial` はすぐに効く。待機期間なし）。
- 注意：鍵素材の**耐久性は利用者の責任**です。鍵素材が失われる（削除したり期限が切れたりする）と、元の鍵素材を再インポートしない限り、データは復号できません。

### マルチリージョンキー

複数のリージョンで、**同じキー ID と鍵素材**を持つキーです。

- あるリージョンで暗号化したデータを、別のリージョンで、リージョンをまたぐ KMS の呼び出しなしに復号できます。
- 用途：DR、グローバルな DynamoDB テーブル、リージョンをまたいだデータの移動、署名の検証。
- **プライマリキー**と**レプリカキー**があり、キーポリシーやエイリアスはそれぞれ独立しています。
- **必要な場合だけ使う**のが推奨です（データ主権の要件などで、鍵が他のリージョンにあることが問題になる場合があるため）。

### カスタムキーストア

| 種類 | 鍵の保管場所 | 用途 |
|---|---|---|
| **AWS CloudHSM キーストア** | 利用者の CloudHSM クラスター（シングルテナントの HSM） | 「鍵を、自分が専有する HSM に置く」必要がある |
| **外部キーストア**（XKS） | **AWS の外**の、利用者が管理する HSM | 「鍵を、AWS の外に置かなければならない」という厳しい規制。可用性と性能は、外部の鍵管理システムに依存する |

## AWS CloudHSM

| | AWS KMS | AWS CloudHSM |
|---|---|---|
| テナント | マルチテナント（論理的に分離） | **シングルテナント**（専有の HSM） |
| 鍵の管理 | AWS が HSM を運用し、利用者は API で使う | **利用者が HSM のユーザーと鍵を完全に管理**。AWS は鍵にアクセスできない |
| 認定 | FIPS 140-3 レベル 3 | FIPS 140-3 レベル 3 |
| API | KMS の API、AWS のサービスと統合 | **PKCS#11、JCE（Java）、OpenSSL Dynamic Engine、KSP/CNG** などの標準の API |
| 可用性 | AWS が管理 | 利用者が**複数の AZ にクラスター**を作る |
| 用途 | ほとんどのケース | **TLS のオフロード**、**Oracle TDE**、独自の暗号処理、PKI の CA の鍵、**鍵を完全に自分で管理する必要がある**場合 |

!!! tip "試験での判断"
    「鍵を**シングルテナント**の HSM に保存し、**AWS にアクセスさせない**」「**PKCS#11** や JCE を使う既存のアプリを移行したい」→ **CloudHSM**。それ以外は、ほぼ KMS が正解です。

## S3 のデータ保護

### 暗号化の方式

| 方式 | 鍵の管理 | 特徴 |
|---|---|---|
| **SSE-S3** | S3 が管理（AWS 所有のキー） | **2023年1月から、すべての新しいオブジェクトに既定で適用** |
| **SSE-KMS** | KMS のキー | **CloudTrail で鍵の使用を監査できる**、キーポリシーでアクセスを制御できる。KMS の API の料金とスロットリングに注意 |
| **DSSE-KMS** | KMS のキー | **2層の暗号化**（規制の要件のため） |
| **SSE-C** | 利用者が、リクエストごとに鍵を渡す | S3 は鍵を保存しない。**HTTPS が必須**。鍵の管理の負担が大きく、バケットポリシーで SSE-C を禁止する運用も一般的 |
| **クライアント側の暗号化** | 利用者 | S3 に送る前に暗号化する（Encryption SDK、S3 Encryption Client） |

**S3 バケットキー**：SSE-KMS で、オブジェクトごとに KMS を呼ぶ代わりに、**バケット単位の一時的なキー**を作って使い回すことで、**KMS の API の呼び出しを最大 99% 減らし**、料金とスロットリングを抑えます。

### 暗号化と TLS を強制するバケットポリシー

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::secure-bucket", "arn:aws:s3:::secure-bucket/*"],
      "Condition": {"Bool": {"aws:SecureTransport": "false"}}
    },
    {
      "Sid": "DenyWrongKmsKey",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::secure-bucket/*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "s3:x-amz-server-side-encryption-aws-kms-key-id":
            "arn:aws:kms:ap-northeast-1:111111111111:key/1234abcd-..."
        }
      }
    }
  ]
}
```

（バケットの**既定の暗号化**を SSE-KMS に設定しておけば、ヘッダーなしのアップロードも自動で暗号化されます。ポリシーは「別のキーを指定したアップロード」を防ぐためのものです。）

### アクセス制御の層

| 機能 | 内容 |
|---|---|
| **ブロックパブリックアクセス**（BPA） | アカウント単位とバケット単位で、公開を**一括で禁止**する。新しいバケットでは既定で有効。**アカウントレベルで有効にし、SCP で無効化を禁止する**のが推奨 |
| **オブジェクト所有者**（Object Ownership） | 「**バケット所有者の強制**」（既定）にすると **ACL が無効**になり、アクセス制御はポリシーだけで行う。他のアカウントがアップロードしたオブジェクトも、バケットの所有者のものになる |
| バケットポリシー | リソースベースポリシー |
| **S3 アクセスポイント** | バケットに、用途ごとの入り口（独自のポリシーと、VPC からのアクセスの限定）を作る。共有データセットのアクセス管理を、1つの巨大なバケットポリシーから分離できる |
| **S3 Access Grants** | Identity Center のユーザーやグループ、IAM のプリンシパルに、S3 のプレフィックス単位でアクセスを付与する |
| **署名付き URL** | 一時的なアクセス |

### データの保全

| 機能 | 内容 |
|---|---|
| **バージョニング** | 上書きや削除から守る（削除は「削除マーカー」になる） |
| **MFA Delete** | バージョンの完全な削除と、バージョニングの無効化に MFA を要求する（**ルートユーザーだけが設定できる**） |
| **S3 オブジェクトロック** | **WORM**（Write Once Read Many）。保持期間中は削除・上書きできない |
| - ガバナンスモード | 特別な権限（`s3:BypassGovernanceRetention`）を持つユーザーは、保持設定を変えたり削除したりできる |
| - **コンプライアンスモード** | **ルートユーザーを含めて誰も**、保持期間が終わるまで削除できない。保持期間の短縮もできない |
| - リーガルホールド | 期限なしで保持する（訴訟など）。解除できる |
| **レプリケーション** | 別のリージョンやアカウントにコピーする（バックアップ、DR）。暗号化されたオブジェクトのレプリケーションには KMS の設定が必要 |

!!! tip "ランサムウェア対策のバックアップ"
    「管理者の認証情報が盗まれても、バックアップを消されないようにしたい」→ **S3 オブジェクトロックのコンプライアンスモード**、または **AWS Backup Vault Lock（コンプライアンスモード）**。さらに、**別のアカウント**（バックアップ専用）にコピーし、組織の SCP で保護します。**論理的にエアギャップされたボールト**（AWS Backup）も選択肢です。

## 秘密情報の管理

| | AWS Secrets Manager | SSM Parameter Store |
|---|---|---|
| 主な用途 | **DB の認証情報、API キー**などの秘密情報 | **設定値**全般（SecureString で秘密情報も可） |
| **自動ローテーション** | **あり**（RDS、Aurora、Redshift、DocumentDB はマネージドなローテーション。その他は Lambda で） | なし（自分で仕組みを作る） |
| リージョンをまたいだ複製 | あり | なし |
| リソースベースポリシー（クロスアカウント） | あり | なし（Advanced パラメータの共有は RAM で） |
| 暗号化 | KMS（必須） | SecureString は KMS |
| 料金 | 秘密情報ごとに月額 + API | Standard は無料、Advanced は有料 |
| サイズ | 64 KB | 4 KB（Standard）/ 8 KB（Advanced） |

!!! tip "試験での判断"
    「DB のパスワードを**自動でローテーション**したい」→ **Secrets Manager**。「アプリの設定値を、安く、階層的に管理したい」→ **Parameter Store**。RDS では、**マスターユーザーのパスワードを Secrets Manager で管理する**オプションを有効にすると、RDS が自動でローテーションしてくれます。

### ローテーションの仕組み（Lambda）

Secrets Manager のローテーションは、4つのステップで行われます：`createSecret`（新しいパスワードを作って `AWSPENDING` として保存）→ `setSecret`（DB のパスワードを変更）→ `testSecret`（新しいパスワードで接続できるか確認）→ `finishSecret`（`AWSCURRENT` を新しいバージョンに移す）。**交代ユーザー方式**（2つのユーザーを交互にローテーションする）にすると、切り替えの瞬間の接続エラーを防げます。

## 証明書の管理

| サービス | 内容 |
|---|---|
| **AWS Certificate Manager（ACM）** | **パブリック証明書を無料**で発行。**DNS 検証なら自動で更新**。ELB、CloudFront、API Gateway などに統合。CloudFront で使う証明書は **us-east-1** で発行する必要がある。2025年からは、追加料金でパブリック証明書の**エクスポート**も可能に |
| **AWS Private CA** | **プライベートな CA** を運用する。社内のサービス、mTLS、IoT、IAM Roles Anywhere のトラストアンカーに。ルート CA と下位 CA の階層を作れる |

- ACM に、外部で発行した証明書をインポートすることもできますが、**インポートした証明書は自動で更新されません**（期限切れに注意。ACM は期限の45日前から EventBridge にイベントを送ります）。
- 「ACM の証明書を EC2 に直接インストールしたい」→ 従来はできませんでしたが、エクスポート可能なパブリック証明書や、**ACM for Nitro Enclaves** を使う方法があります。

## その他のサービスの暗号化

| サービス | ポイント |
|---|---|
| **EBS** | **リージョンごとに「既定で暗号化」を有効にできる**。暗号化されていないボリュームを暗号化するには、スナップショットを暗号化してコピーし、そこからボリュームを作る |
| **RDS** | **作成時にしか暗号化を有効にできない**。既存の暗号化されていない DB を暗号化するには、スナップショットを取り、**暗号化してコピー**し、そこから復元する。リードレプリカは、元と同じ暗号化の状態になる |
| **DynamoDB** | 常に暗号化。AWS 所有のキー（既定）、AWS マネージドキー、カスタマーマネージドキーから選ぶ |
| **EFS** | 保管時の暗号化は**作成時に**有効にする。転送時の暗号化は、マウント時に TLS を指定する |
| **SQS / SNS** | SSE-SQS（既定）、SSE-KMS |
| **CloudWatch Logs** | ロググループに KMS キーを関連付けられる |
| **Redshift / ElastiCache / OpenSearch** | 保管時と転送時の暗号化を、それぞれ有効にする |

## 転送中のデータの保護

- **TLS**：ELB のセキュリティポリシー（TLS 1.2 以上、TLS 1.3 対応のポリシーを選ぶ）、CloudFront のセキュリティポリシー、`aws:SecureTransport` での強制
- **ALB での TLS の終端と再暗号化**：ALB で TLS を終端した後、ターゲットへの通信も HTTPS にする（エンドツーエンドの暗号化）。ALB で終端したくない場合は **NLB の TCP パススルー**
- **VPN / MACsec**（[インフラ](infrastructure.md#ハイブリッド接続の暗号化)）
- **耐量子暗号**：KMS、ACM、Secrets Manager のエンドポイントは、**ML-KEM を使ったハイブリッドの鍵交換**に対応しています

## Nitro Enclaves

EC2 インスタンスの中に、**完全に隔離された実行環境**（エンクレーブ）を作ります。

- エンクレーブには、**永続ストレージも、外部のネットワークも、対話的なアクセスもありません**。親のインスタンスの root ユーザーでも、中のメモリにアクセスできません。
- **暗号学的な構成証明（アテステーション）**：エンクレーブのイメージのハッシュ値（PCR）を、KMS のキーポリシーの条件（`kms:RecipientAttestation:ImageSha384` など）に使えます。「**この特定のコードが動くエンクレーブの中でだけ**、このデータを復号できる」という制御ができます。
- 用途：個人情報やカード情報の処理、秘密鍵の取り扱い、マルチパーティの計算。

## データのマスキングと分類

- **Macie**：S3 の機密データの検出（[検知](detection.md#amazon-macie)）
- **CloudWatch Logs のデータ保護ポリシー**：ログの中の機密データ（メールアドレス、クレジットカード番号など）を検出し、**マスキング**します。マスキングを解除して見るには、`logs:Unmask` の権限が必要です。
- **Glue の機密データ検出**：ETL の処理の中で、機密データを検出してマスキングやハッシュ化をする。
- **データの分類**：タグで分類（Confidential など）し、ABAC やタグポリシーで制御する。

## 理解度チェック

??? question "Q1. 別のアカウントのロールが、自分のアカウントの SSE-KMS で暗号化された S3 オブジェクトを読もうとして、AccessDenied になった。バケットポリシーではそのロールを許可している。何が足りない？"
    (1) **KMS のキーポリシー**で、そのロール（または相手のアカウント）に `kms:Decrypt` を許可する必要があります。(2) **相手のアカウントの IAM ポリシー**で、そのロールに、バケットへの `s3:GetObject` と、**KMS キーの ARN への `kms:Decrypt`** を許可する必要があります。(3) キーが **AWS マネージドキー（`aws/s3`）** だった場合は、キーポリシーを変更できないので、カスタマーマネージドキーで暗号化し直す必要があります。

??? question "Q2. KMS キーを削除してしまいそうになったが、取り消したい。また、本当に不要か確かめるにはどうする？"
    待機期間中なら `CancelKeyDeletion` で取り消せます（キーは無効の状態になるので、有効にし直す）。不要かどうかは、**CloudTrail で、そのキーの最近の使用（`Decrypt`、`GenerateDataKey` など）を確認**します。さらに、削除をスケジュールした後も、キーを使おうとする操作（待機中のキーへのリクエストは失敗し、CloudTrail に記録される）を検知する CloudWatch のアラームを設定しておくと、見落としていた利用者に気づけます。まずは**無効化**して様子を見るのが安全です。

??? question "Q3. 法令で、バックアップを7年間、誰にも削除・変更できない状態で保存する必要がある。どうする？"
    **S3 オブジェクトロックのコンプライアンスモード**で、保持期間を7年に設定します（または **AWS Backup Vault Lock** のコンプライアンスモード）。コンプライアンスモードでは、ルートユーザーを含めて誰も、保持期間中にオブジェクトを削除したり、保持期間を短くしたりできません。ガバナンスモードでは、特別な権限を持つユーザーが解除できてしまうので、この要件を満たしません。

??? question "Q4. マルチテナントの SaaS で、テナントごとにデータを暗号化し、他のテナントのデータを復号できないようにしたい。キーをテナントごとに作ると数が多すぎる。どうする？"
    1つのキーを共有し、**暗号化コンテキスト**にテナント ID を入れて暗号化します。キーポリシーや IAM ポリシーで、`kms:EncryptionContext:tenant-id` が、呼び出し元のプリンシパルタグ（`aws:PrincipalTag/tenant-id`）と一致する場合だけ復号を許可します。CloudTrail にもテナント ID が記録されるので、監査もできます。要件によっては、重要なテナントだけ専用のキーを使う、という組み合わせもあります。

## 参考文献・リンク

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS Cryptographic Details（ホワイトペーパー）](https://docs.aws.amazon.com/kms/latest/cryptographic-details/intro.html)：KMS の内部の仕組み（HSM、鍵の階層、ドメイン）の一次情報です。深く知りたい人向け。
- [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html) / [Default key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html)
- [Encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html)
- [AWS KMS Best Practices（Prescriptive Guidance）](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/introduction.html)
- [AWS CloudHSM User Guide](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html)
- [Amazon S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS Secrets Manager rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/introduction.html)
- [AWS Nitro Enclaves User Guide](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave.html)
- [AWS Black Belt: AWS Key Management Service（日本語）](https://aws.amazon.com/jp/events/aws-event-resource/archive/)：「KMS」で検索してください。
- [AWS ブログ：How to use the AWS KMS encryption context](https://aws.amazon.com/blogs/security/how-to-protect-the-integrity-of-your-encrypted-data-by-using-aws-key-management-service-and-encryptioncontext/)
