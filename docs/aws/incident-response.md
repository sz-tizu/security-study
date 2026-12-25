# インシデント対応

<span class="tag-aws">AWS ドメイン2（14%）</span>

[基礎理論のインシデント対応](../fundamentals/operations.md) の考え方を、AWS でどう実装するかを扱います。クラウドでは、**API で環境を操作できる**ので、隔離や証拠の保全を**自動化**できるのが大きな利点です。

## AWS でのインシデント対応の特徴

| 項目 | オンプレミス | AWS |
|---|---|---|
| 隔離 | LAN ケーブルを抜く | **セキュリティグループの付け替え**（API で数秒） |
| ディスクの証拠保全 | ディスクを取り外してイメージを取る | **EBS スナップショット**（API で） |
| 調査の環境 | 専用の機材 | **フォレンジック専用のアカウント**に、スナップショットを共有して調べる |
| 主な証拠 | ディスク、メモリ、ネットワーク機器のログ | **CloudTrail**、VPC フローログ、DNS ログ、サービスのログ、EBS、メモリ |
| 自動化 | 難しい | **EventBridge + Lambda / SSM / Step Functions** |
| 攻撃の対象 | サーバー | サーバーに加えて、**IAM の認証情報（コントロールプレーン）** |

!!! tip "クラウドで最も多いインシデント"
    AWS での実際のインシデントで多いのは、**IAM の認証情報（アクセスキー）の漏えい**と、**設定ミスによるデータの公開**です。EC2 への侵入よりも、コントロールプレーン（API）が攻撃されるケースへの対応を、まずしっかり押さえましょう。

## 準備：インシデントが起きる前にやっておくこと

```mermaid
flowchart TB
    subgraph PREP["準備"]
        A["ログの有効化<br/>組織の CloudTrail（全リージョン）<br/>VPC フローログ / DNS ログ<br/>S3 データイベント（重要バケット）"]
        B["検知の有効化<br/>GuardDuty / Security Hub<br/>Detective（全アカウント）"]
        C["アカウントの準備<br/>フォレンジック用アカウント<br/>ログアーカイブアカウント"]
        D["アクセスの準備<br/>インシデント対応用のロール<br/>（Break Glass アカウント）"]
        E["手順の準備<br/>プレイブック / ランブック<br/>自動化のコード"]
        F["訓練<br/>机上演習 / GameDay"]
        G["連絡先<br/>AWS サポート（Enterprise なら TAM）<br/>AWS Security Incident Response"]
    end
```

- **AWS のセキュリティ連絡先**を、アカウントの「代替の連絡先」に登録しておきます。AWS は、アクセスキーの漏えい（GitHub で公開されたなど）を検知すると、ここに連絡し、場合によっては `AWSCompromisedKeyQuarantineV3` という**隔離用のポリシーを自動で付けます**。
- **AWS Security Incident Response**（2024年12月〜）：GuardDuty などの検出結果のトリアージ、ケースの管理、**AWS の CIRT（カスタマーインシデント対応チーム）への 24時間の対応依頼**をまとめて提供する有料のサービスです。

## シナリオ1：IAM アクセスキーの漏えい

GitHub にアクセスキーを誤ってコミットした、GuardDuty が `UnauthorizedAccess:IAMUser/...` や `Recon:IAMUser/MaliciousIPCaller` を検出した、などのケースです。

```mermaid
flowchart TB
    S([漏えいを検知]) --> C1["1. 封じ込め<br/>アクセスキーを無効化<br/>（削除ではなく Inactive に：証拠として残す）"]
    C1 --> C2["2. 一時的な認証情報も封じる<br/>このユーザーが作ったセッションの失効<br/>（ユーザーに全拒否のポリシーを付ける）"]
    C2 --> I1["3. 調査<br/>CloudTrail でそのキーの操作を確認<br/>（accessKeyId で検索）"]
    I1 --> I2["4. 攻撃者が作ったものを洗い出す<br/>新しい IAM ユーザー / アクセスキー / ロール<br/>信頼ポリシーの変更 / EC2（マイニング）<br/>Lambda / 全リージョン"]
    I2 --> E1["5. 根絶<br/>攻撃者が作ったリソースの削除<br/>永続化の手段を消す"]
    E1 --> R1["6. 復旧<br/>新しい認証情報の発行（できればロールへ移行）<br/>アプリの更新"]
    R1 --> L["7. 事後対応<br/>漏えいの原因の対策<br/>（git-secrets、シークレットスキャン、<br/>長期キーの廃止）"]
```

!!! warning "見落としやすいポイント"
    - **アクセスキーを無効にしても、それを使って `GetSessionToken` や `AssumeRole` で作られた一時的な認証情報は、有効期限まで使えます**。ユーザー（またはロール）に、`aws:TokenIssueTime` で古いセッションを拒否するポリシーを付けるか、ユーザー自体に全拒否のポリシーを付けます。
    - 攻撃者は**永続化**のために、新しい IAM ユーザーやアクセスキーを作ったり、**ロールの信頼ポリシーに自分のアカウントを追加**したりします。元のキーを無効にするだけでは不十分です。
    - **使っていないリージョン**も含めて、すべてのリージョンで EC2 などのリソースを確認します（マイニング用のインスタンスが大量に起動されていることがあります）。
    - 請求額が急に増えていないかも確認します（Cost Explorer、AWS Budgets のアラート）。

## シナリオ2：EC2 インスタンスの侵害への対応

GuardDuty が `Backdoor:EC2/C&CActivity` や `CryptoCurrency:EC2/BitcoinTool` を検出したケースです。

### 対応の手順

```mermaid
sequenceDiagram
    participant GD as GuardDuty
    participant EB as EventBridge
    participant SF as Step Functions / Lambda
    participant EC2 as 侵害された EC2
    participant FA as フォレンジックアカウント
    GD->>EB: 検出結果
    EB->>SF: 自動対応を開始
    SF->>EC2: 1. タグ付け（調査中）<br/>終了保護を有効化
    SF->>EC2: 2. Auto Scaling グループから切り離す<br/>（または Standby）<br/>ELB のターゲットから外す
    SF->>EC2: 3. メモリの取得（SSM Run Command）<br/>※ 停止や隔離の前に
    SF->>EC2: 4. 隔離用のセキュリティグループに付け替え
    SF->>EC2: 5. インスタンスプロファイル（ロール）を外す<br/>+ ロールの古いセッションを失効
    SF->>EC2: 6. EBS スナップショットを取得
    SF->>FA: 7. スナップショットを共有<br/>（KMS キーの共有も）
    FA->>FA: 8. 分析用のインスタンスにボリュームを接続して調査
```

| 手順 | 理由 |
|---|---|
| **終了保護を有効にする** | 誰かが（または Auto Scaling が）インスタンスを終了させると、メモリとインスタンスストアの証拠が失われる |
| **Auto Scaling グループから切り離す** | 異常なインスタンスとして、Auto Scaling に自動で終了されないように |
| **メモリを先に取る** | 停止したり、ネットワークを遮断してマルウェアの挙動が変わったりする前に。SSM Run Command で、LiME や AVML などのツールを使う |
| **隔離用の SG に付け替える** | 攻撃者の通信と、横展開を止める |
| **ロールを外し、セッションを失効させる** | すでに盗まれた認証情報を使えなくする |
| **EBS スナップショット** | ディスクの証拠の保全。ハッシュ値も記録する |
| **フォレンジックアカウントで分析する** | 侵害された環境から隔離した場所で、安全に調べる。本番の権限と分離する |

### 隔離用セキュリティグループの落とし穴（追跡される接続）

!!! danger "SG を付け替えても、既存の接続は切れないことがある"
    セキュリティグループはステートフルなので、**すでに確立されて追跡（tracked）されている接続**は、新しい SG にルールがなくても、**すぐには切れません**。攻撃者のリバースシェルがつながったままになるおそれがあります。

    AWS のインシデント対応ガイドで紹介されている手順は次のとおりです。

    1. まず、**すべての通信を 0.0.0.0/0 から許可する SG**（インバウンドもアウトバウンドも）に付け替えます。すべてを許可するルールの下では、接続は**追跡されない（untracked）**状態になります。
    2. 次に、**ルールが何もない隔離用の SG** に付け替えます。追跡されていない接続は、ルールがなくなった時点で**すぐに遮断されます**。

    もう1つの方法は、**ネットワーク ACL** でサブネットの通信を拒否することです。ネットワーク ACL はステートレスなので、既存の接続もすぐに止まります。ただし、同じサブネットの他のインスタンスにも影響します。

### Systems Manager を使った調査

隔離した後も、**Systems Manager（SSM）エージェント**が SSM のエンドポイントと通信できれば（VPC エンドポイント経由など）、Run Command でコマンドを実行できます。そのため、隔離用の SG で SSM の VPC エンドポイントへの HTTPS だけを許可しておく設計もあります。

## シナリオ3：S3 バケットからのデータ漏えい

```mermaid
flowchart LR
    D["検知<br/>GuardDuty S3 Protection<br/>Access Analyzer<br/>Macie / Config"] --> C["封じ込め<br/>ブロックパブリックアクセスを有効化<br/>バケットポリシーの修正<br/>漏えいした認証情報の無効化"]
    C --> I["調査<br/>CloudTrail データイベント<br/>S3 サーバーアクセスログ<br/>何が・いつ・誰に取られたか"]
    I --> N["影響の評価<br/>Macie で中身を確認<br/>個人情報なら報告義務"]
```

- **アカウントレベルのブロックパブリックアクセス**を有効にすれば、一瞬で全バケットの公開を止められます（Organizations の SCP で、BPA の無効化を禁止しておくのが予防策）。
- **何が取られたかを知るには、CloudTrail のデータイベント（`GetObject`）か S3 サーバーアクセスログが必要**です。事前に有効にしていなければ、漏えいの範囲を特定できません。ここでも「準備」が重要です。

## シナリオ4：ルートユーザーの侵害

1. パスワードをリセットする（メールアドレスの管理権限があれば）
2. MFA を再設定する
3. ルートのアクセスキーがあれば削除する
4. IAM のすべてのユーザー、ロール、ポリシーを確認する（攻撃者が作った管理者がいないか）
5. 請求情報、連絡先、アカウントの設定の変更を確認する
6. AWS サポートに連絡する（メールアドレスも乗っ取られていた場合）

予防策：Organizations の**ルートアクセスの一元管理**で、メンバーアカウントのルートの認証情報をそもそも持たない、SCP でルートの操作を制限する。

## シナリオ5：Lambda / コンテナの侵害

| 対象 | 封じ込め | 証拠保全 |
|---|---|---|
| **Lambda** | 同時実行数を **0** に設定して実行を止める（スロットリング）。実行ロールの権限を外す | 関数のコードとバージョンを保存、CloudWatch Logs、CloudTrail |
| **EKS の Pod** | ネットワークポリシーで隔離する、ノードを cordon して新しい Pod が置かれないようにする、Pod のラベルを外して Service から外す | コンテナのファイルシステムのスナップショット、ノードの EBS スナップショット、EKS の監査ログ、GuardDuty Runtime Monitoring の検出結果 |
| **ECS タスク** | タスクを隔離用の SG に移す、サービスから外す | |

## 自動化の設計

### 自動化のパターン

| 仕組み | 向いている用途 |
|---|---|
| **EventBridge → Lambda** | 単純で速い対応（キーの無効化、SG の付け替え） |
| **EventBridge → SSM Automation** | AWS が用意したランブック（`AWS-DisableS3BucketPublicReadWrite`、`AWSSupport-ContainEC2Instance` など）を使う。承認のステップも入れられる |
| **EventBridge → Step Functions** | 複数のステップ、分岐、待機、**人の承認**を含む対応 |
| **Security Hub の自動化ルール / カスタムアクション** | 検出結果の重大度の調整、人の判断をきっかけにした対応 |
| **Config の自動修復** | 設定の違反の自動修正 |

!!! warning "全部を自動化すればよいわけではない"
    誤検知で本番のインスタンスが自動で隔離されると、業務が止まります。**確度が高く、影響が小さいもの**（公開されたバケットを非公開にする、使われていないアクセスキーを無効にする）は自動化し、**影響が大きいもの**（本番の EC2 の隔離）は**人の承認**を挟む、と使い分けます。試験でも「最も運用負荷が低く、かつ安全な」対応が問われます。

### 自動対応の例：外部から使われたインスタンスの認証情報

```python
# EventBridge ルール:
#   source = aws.guardduty
#   detail.type = UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
import boto3, datetime, json

iam = boto3.client("iam")

def handler(event, context):
    detail = event["detail"]
    # 検出結果から、悪用されたロールの名前を取り出す
    role_name = detail["resource"]["accessKeyDetails"]["userName"]
    now = datetime.datetime.now(datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    # 今より前に発行されたセッションをすべて拒否する（＝盗まれた認証情報を無効化）
    iam.put_role_policy(
        RoleName=role_name,
        PolicyName="RevokeOlderSessions",
        PolicyDocument=json.dumps({
            "Version": "2012-10-17",
            "Statement": [{
                "Effect": "Deny", "Action": "*", "Resource": "*",
                "Condition": {"DateLessThan": {"aws:TokenIssueTime": now}}
            }]
        }),
    )
    return {"revoked": role_name, "before": now}
```

## フォレンジックアカウントの設計

```mermaid
flowchart LR
    subgraph PROD["本番アカウント（侵害あり）"]
        EC2[侵害された EC2] --> SNAP[EBS スナップショット<br/>KMS で暗号化]
    end
    subgraph FOR["フォレンジックアカウント"]
        direction TB
        VPC["隔離された VPC<br/>（インターネットへの出口なし）"]
        WS["分析用インスタンス<br/>（ツール入りの AMI）"]
        S3E[("証拠の保管用 S3<br/>オブジェクトロック<br/>バージョニング")]
        VPC --- WS
        WS --> S3E
    end
    SNAP -->|"スナップショットを共有<br/>+ KMS キーポリシーで<br/>フォレンジックアカウントに許可"| WS
```

- **暗号化されたスナップショットを共有するには、KMS のカスタマーマネージドキーが必要**です。**AWS マネージドキー（`aws/ebs`）で暗号化されたスナップショットは、他のアカウントと共有できません**。その場合は、カスタマーマネージドキーで暗号化し直したコピーを作ってから共有します。これは試験の頻出ポイントです。
- 分析用のインスタンスは、インターネットに出られない VPC に置き、マルウェアが外と通信できないようにします。
- 証拠は、オブジェクトロックをかけた S3 に、ハッシュ値と一緒に保存します。

## 理解度チェック

??? question "Q1. 侵害された EC2 を調査のために停止しようとしている同僚がいる。止めるべきか？"
    停止の前に、**メモリを取得すべき**です。停止すると、メモリの中の証拠（実行中のプロセス、ネットワークの接続、メモリだけで動くマルウェア）と、**インスタンスストア**のデータが失われます。終了保護を有効にし、Auto Scaling から切り離し、メモリを取得してから、隔離とスナップショットに進みます。

??? question "Q2. AWS マネージドキーで暗号化された EBS スナップショットを、フォレンジックアカウントに共有しようとしたら失敗した。なぜ？どうする？"
    AWS マネージドキー（`aws/ebs`）のキーポリシーは変更できず、他のアカウントに使用を許可できないからです。本番アカウントで、**カスタマーマネージドキー**を使ってスナップショットをコピーし（暗号化し直し）、そのキーのキーポリシーでフォレンジックアカウントに `kms:Decrypt`、`kms:CreateGrant` などを許可してから、コピーしたスナップショットを共有します。

??? question "Q3. 侵害されたインスタンスのセキュリティグループを、ルールが空の SG に付け替えた。しかし、攻撃者との通信が続いている。なぜ？"
    既存の接続は**追跡（tracked）されている**ため、SG を変えても、すぐには遮断されないからです。いったんすべてを許可する SG に付け替えて接続を「追跡されない」状態にしてから、空の SG に付け替えるか、ネットワーク ACL でサブネットの通信を遮断します。

## 参考文献・リンク

- [AWS Security Incident Response Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/security-incident-response-guide.html)：**このドメインの一次情報**です。必読。隔離の SG の手順もここにあります。
- [AWS Security Incident Response（サービス）](https://aws.amazon.com/security-incident-response/)
- [Security Group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)：追跡される接続と、追跡されない接続の条件です。
- [AWS Incident Response Playbook Samples（GitHub）](https://github.com/aws-samples/aws-incident-response-playbooks)：漏えいしたキー、ランサムウェア、マイニングなどのプレイブックの例です。
- [AWS Customer Playbook Framework（GitHub）](https://github.com/aws-samples/aws-customer-playbook-framework)
- [What to do if you notice unauthorized activity in your AWS account](https://repost.aws/knowledge-center/potential-account-compromise)：アカウントが侵害されたときの公式の手順です。
- [AWS Systems Manager Automation runbook reference](https://docs.aws.amazon.com/systems-manager-automation-runbooks/latest/userguide/automation-runbook-reference.html)
- [Invictus IR – Cloud Incident Response Blog](https://www.invictus-ir.com/news)：クラウドのインシデント対応の実践的なブログです。
- ワークショップ：[AWS Workshops](https://catalog.workshops.aws/) で「incident response」を検索すると、侵害のシミュレーションと対応を体験できるワークショップがあります。
