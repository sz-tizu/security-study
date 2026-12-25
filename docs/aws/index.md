# AWS セキュリティ

SCS-C03 の6つのドメインに沿って、AWS のセキュリティを**設計判断ができるレベル**まで掘り下げます。

## 責任共有モデル

AWS のセキュリティを考えるときの出発点です。

```mermaid
flowchart TB
    subgraph CUST["利用者の責任: クラウド「における」セキュリティ"]
        direction TB
        C1["顧客データ"]
        C2["プラットフォーム、アプリケーション、ID とアクセス管理"]
        C3["OS、ネットワーク、ファイアウォールの設定"]
        C4["クライアント側の暗号化 / サーバー側の暗号化 / 通信の保護"]
    end
    subgraph AWS["AWS の責任: クラウド「の」セキュリティ"]
        direction TB
        A1["ソフトウェア: コンピューティング / ストレージ / データベース / ネットワーク"]
        A2["ハードウェア / AWS グローバルインフラストラクチャ<br/>リージョン / AZ / エッジロケーション"]
    end
    CUST --> AWS
```

境界の位置は、**サービスの種類によって変わります**。

| サービスの種類 | 例 | AWS の責任 | 利用者の責任 |
|---|---|---|---|
| インフラストラクチャ（IaaS） | EC2、EBS、VPC | 物理、ハイパーバイザー | **ゲスト OS のパッチ**、ミドルウェア、アプリ、SG、データ |
| コンテナ型（マネージド） | RDS、EMR、Elastic Beanstalk | ＋ OS、DB エンジンのパッチ | DB のユーザーと権限、ネットワークの設定、暗号化の有効化、バックアップの設定 |
| 抽象化（サーバーレス） | S3、DynamoDB、Lambda、KMS | ＋ プラットフォーム全体 | **IAM、データ、暗号化の設定、リソースポリシー**、Lambda のコード |

!!! tip "試験での判断"
    「EC2 の OS のパッチを当てるのは？」→ 利用者。「RDS の DB エンジンのパッチを当てるのは？」→ AWS（ただし、メンテナンスウィンドウの設定は利用者）。「S3 バケットが公開されてしまった」→ **利用者の責任**（設定は利用者が行う）。**どのサービスでも、データと IAM は常に利用者の責任です**。

**共有される統制**：パッチ管理（AWS はインフラ、利用者はゲスト OS とアプリ）、構成管理、意識向上と教育は、それぞれの範囲で両方が責任を持ちます。

## Well-Architected フレームワーク：セキュリティの柱

### 7つの設計原則

1. **強力なアイデンティティ基盤を実装する**：最小権限、職務分離、一元的な ID 管理、**長期的な静的認証情報をなくす**
2. **トレーサビリティを維持する**：すべての操作をリアルタイムで記録・監視し、自動で対応する
3. **すべてのレイヤーでセキュリティを適用する**：多層防御（エッジ、VPC、ロードバランサー、インスタンス、OS、アプリ、コード）
4. **セキュリティのベストプラクティスを自動化する**：コードとして定義し、バージョン管理する
5. **転送中と保管中のデータを保護する**：分類し、暗号化、トークン化、アクセス制御を使う
6. **データに人の手を近づけない**：直接のアクセスや手作業での処理を減らす
7. **セキュリティイベントに備える**：インシデント管理の手順を用意し、シミュレーションで訓練する

### セキュリティの柱の7つの領域

| 領域 | 主なサービス | 本サイトの章 |
|---|---|---|
| セキュリティの基盤 | Organizations、Control Tower | [ガバナンス](governance.md) |
| ID とアクセス管理 | IAM、Identity Center、STS | [IAM](iam.md) |
| 検知 | CloudTrail、Config、GuardDuty、Security Hub | [検知](detection.md) |
| インフラストラクチャの保護 | VPC、WAF、Shield、Network Firewall | [インフラ](infrastructure.md) |
| データの保護 | KMS、Macie、S3、Secrets Manager | [データ保護](data-protection.md) |
| インシデント対応 | EventBridge、Lambda、Detective | [インシデント対応](incident-response.md) |
| アプリケーションのセキュリティ | Inspector、CodeGuru、Signer | [インフラ](infrastructure.md) |

## サービスの全体マップ

```mermaid
flowchart LR
    subgraph IAMG["ID・アクセス"]
        IAM[IAM]
        IDC[IAM Identity Center]
        COG[Cognito]
        STS[STS]
        AA[IAM Access Analyzer]
        VP[Verified Permissions]
        RA[IAM Roles Anywhere]
    end
    subgraph DET["検知"]
        CT[CloudTrail]
        CFG[Config]
        GD[GuardDuty]
        SH[Security Hub]
        DT[Detective]
        INS[Inspector]
        MAC[Macie]
        SL[Security Lake]
    end
    subgraph INF["インフラ"]
        VPC[VPC / SG / NACL]
        NFW[Network Firewall]
        WAF[WAF]
        SHD[Shield]
        FM[Firewall Manager]
        VA[Verified Access]
        SSM[Systems Manager]
    end
    subgraph DATA["データ"]
        KMS[KMS]
        HSM[CloudHSM]
        SM[Secrets Manager]
        ACM[ACM / Private CA]
        BK[AWS Backup]
    end
    subgraph GOV["ガバナンス"]
        ORG[Organizations<br/>SCP / RCP]
        CTW[Control Tower]
        ART[Artifact]
        AM[Audit Manager]
    end
    CT --> SL
    GD --> SH
    INS --> SH
    MAC --> SH
    CFG --> SH
    AA --> SH
    SH -->|EventBridge| AUTO[自動対応<br/>Lambda / SSM Automation]
    GD --> DT
```

## 学習の進め方

1. **[IAM](iam.md)** を最初に完全に理解します。ポリシーの評価ロジックがわからないと、他のすべての問題で迷います。
2. **[データ保護と KMS](data-protection.md)**：キーポリシーと IAM の関係は、IAM の理解が前提です。
3. **[検知](detection.md) → [インシデント対応](incident-response.md)**：「何で検知して、何で自動対応するか」の組み合わせを覚えます。
4. **[インフラストラクチャ保護](infrastructure.md)**
5. **[ガバナンス](governance.md)**：マルチアカウントの全体像で、これまでのサービスがつながります。
6. **[生成 AI](genai.md)**：C03 からの新しい範囲です。
7. **[試験シナリオ演習](scenarios.md)** で仕上げます。

## 参考文献・リンク

- [AWS 責任共有モデル](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Well-Architected Framework – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)：**SCS の考え方の背骨**です。一度は通読する価値があります。
- [AWS Security Reference Architecture（AWS SRA）](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)：マルチアカウントで、どのセキュリティサービスをどのアカウントに置くかの参照設計です。試験の「正解の構成」はほぼこれに沿っています。
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS Security Blog](https://aws.amazon.com/blogs/security/)：新機能と設計のベストプラクティス。
- [AWS セキュリティの「ベストプラクティス」一覧（AWS Startup Security Baseline）](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-startup-security-baseline/welcome.html)
- [AWS re:Inforce の動画（YouTube）](https://www.youtube.com/@AWSEventsChannel)：セキュリティに特化したカンファレンスです。「re:Inforce」で検索してください。
- [AWS Black Belt Online Seminar](https://aws.amazon.com/jp/events/aws-event-resource/archive/)：**日本語**のサービス別解説資料と動画です。各サービスの全体像をつかむのに最適です。
