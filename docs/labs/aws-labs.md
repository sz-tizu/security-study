# AWS ラボ

自分の学習用アカウントで、SCS-C03 の重要な仕組みを実際に動かしてみるラボです。各ラボは**30分〜1時間程度**で、ほとんど無料枠か、数十円程度の料金で済むように設計しています（GuardDuty などは最初の30日間の無料トライアルがあります）。

!!! warning "料金とクリーンアップ"
    各ラボの最後に「後片付け」があります。必ず実行してください。料金は 2026年時点の目安で、リージョンや利用量で変わります。

---

## ラボ1：IAM のポリシー評価を体で覚える

**目的**：明示的な Deny、アクセス許可の境界、リソースベースポリシーの関係を、実際の `AccessDenied` で確かめる。

**所要時間**：30分 / **料金**：無料

### 手順

1. **S3 バケットを作る**（例：`iam-lab-<自分の名前>-<乱数>`）。テスト用のファイルを1つアップロードします。

2. **IAM ロール `LabRole` を作る**。信頼ポリシーは、自分のアカウントのユーザー（自分）が引き受けられるようにします。権限ポリシーとして `AmazonS3ReadOnlyAccess` を付けます。

3. **ロールを引き受けて、読めることを確認する**：

    ```bash
    # ロールを引き受ける（CLI のプロファイルを作ると楽です）
    aws sts assume-role --role-arn arn:aws:iam::<ACCOUNT_ID>:role/LabRole \
        --role-session-name lab1

    # 返ってきた認証情報を環境変数に設定してから
    aws sts get-caller-identity
    aws s3 cp s3://iam-lab-xxx/test.txt -
    ```

4. **実験A：バケットポリシーに明示的な Deny を入れる**

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [{
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::iam-lab-xxx/*",
        "Condition": {"Bool": {"aws:SecureTransport": "false"}}
      }]
    }
    ```

    - HTTPS（既定）では読めること、`--endpoint-url http://s3.ap-northeast-1.amazonaws.com` で HTTP を強制すると拒否されることを確認します。

5. **実験B：アクセス許可の境界**
    - `LabRole` に、`s3:ListBucket` しか許可しない境界のポリシーを設定します。
    - `AmazonS3ReadOnlyAccess` が付いていても、`GetObject` が拒否されることを確認します。
    - **IAM ポリシーシミュレーター**でも、同じ結果になることを確認します。

6. **実験C：IAM Access Analyzer**
    - Access Analyzer で、アカウントを信頼ゾーンとする外部アクセスのアナライザーを作ります。
    - バケットポリシーで、**別のアカウント ID**（存在しない番号でも可）に `s3:GetObject` を許可してみて、検出結果が出ることを確認します。

### 振り返りの問い

- 実験B で、境界を外さずに `GetObject` を許可する方法はあるか？（ヒント：同じアカウントのリソースベースポリシーで、**ロールのセッションの ARN** を直接指定した場合）
- CloudTrail のイベント履歴で、`AccessDenied` になった操作がどう記録されているか確認してみましょう。

### 後片付け

バケットの中身とバケット、`LabRole`、境界のポリシー、Access Analyzer のアナライザーを削除します。

---

## ラボ2：GuardDuty の検出結果から自動で通知・対応する

**目的**：検知（GuardDuty）→ イベント（EventBridge）→ 対応（SNS / Lambda）の流れを作る。

**所要時間**：45分 / **料金**：GuardDuty は30日間無料、その他はほぼ無料

```mermaid
flowchart LR
    GD[GuardDuty<br/>サンプルの検出結果] --> EB[EventBridge ルール]
    EB --> SNS[SNS → メール]
    EB --> L[Lambda<br/>検出結果の要約をログに出力]
```

### 手順

1. **GuardDuty を有効にする**。

2. **SNS トピックを作り**、自分のメールアドレスをサブスクライブして、確認メールのリンクをクリックします。

3. **EventBridge のルールを作る**。イベントパターン：

    ```json
    {
      "source": ["aws.guardduty"],
      "detail-type": ["GuardDuty Finding"],
      "detail": {"severity": [{"numeric": [">=", 7]}]}
    }
    ```

    ターゲットに SNS トピックを指定します。**入力トランスフォーマー**で、メールの本文を読みやすくしてみましょう。

    ```
    入力パス:  {"type": "$.detail.type", "sev": "$.detail.severity", "region": "$.region", "id": "$.detail.id"}
    テンプレート: "GuardDuty: <type> (severity <sev>) in <region>. Finding ID: <id>"
    ```

4. **サンプルの検出結果を生成する**：

    ```bash
    DETECTOR_ID=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
    aws guardduty create-sample-findings --detector-id "$DETECTOR_ID" \
        --finding-types "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS"
    ```

5. 数分以内にメールが届くことを確認します。

6. **発展**：ターゲットに Lambda を追加し、検出結果の `resource` の部分を解析して、CloudWatch Logs に出力してみましょう。[インシデント対応の章](../aws/incident-response.md#自動対応の例外部から使われたインスタンスの認証情報)の、セッションを失効させるコードを、**テスト用のロール**に対して動かしてみるのも良い練習です。

### 振り返りの問い

- 重大度の閾値を 7 にしたのはなぜか？ 4〜6.9（Medium）も通知すべきか？
- 本番環境で、検出結果のたびに EC2 を自動で隔離するのは良い設計か？（[インシデント対応](../aws/incident-response.md#自動化の設計)）

### 後片付け

EventBridge のルール、SNS トピック、Lambda を削除。GuardDuty は、使い続けないなら無効にします（30日の無料期間が終わると課金されます）。

---

## ラボ3：KMS のエンベロープ暗号化を手で実装する

**目的**：`GenerateDataKey` の仕組みと、暗号化コンテキストの効果を体験する。

**所要時間**：30分 / **料金**：カスタマーマネージドキー 1 USD/月（日割り）＋ API の料金

### 手順

1. **カスタマーマネージドキーを作る**（対称キー、エイリアス `alias/envelope-lab`）。

2. **Python でエンベロープ暗号化を実装する**：

    ```python
    # envelope_lab.py — 学習用。本番では AWS Encryption SDK を使うこと
    import base64, os, boto3
    from cryptography.hazmat.primitives.ciphers.aead import AESGCM

    kms = boto3.client("kms")
    KEY = "alias/envelope-lab"
    CTX = {"purpose": "lab", "tenant": "A"}  # 暗号化コンテキスト

    def encrypt(plaintext: bytes) -> dict:
        dk = kms.generate_data_key(KeyId=KEY, KeySpec="AES_256", EncryptionContext=CTX)
        nonce = os.urandom(12)
        ct = AESGCM(dk["Plaintext"]).encrypt(nonce, plaintext, None)
        # 平文のデータキーはここで捨てる（Python では確実なメモリ消去は難しい点に注意）
        return {"edk": dk["CiphertextBlob"], "nonce": nonce, "ct": ct}

    def decrypt(blob: dict, ctx=CTX) -> bytes:
        dk = kms.decrypt(CiphertextBlob=blob["edk"], EncryptionContext=ctx)
        return AESGCM(dk["Plaintext"]).decrypt(blob["nonce"], blob["ct"], None)

    blob = encrypt(b"top secret receipt data")
    print(decrypt(blob))                                # 成功する
    print(decrypt(blob, {"purpose": "lab", "tenant": "B"}))  # InvalidCiphertextException
    ```

3. **CloudTrail のイベント履歴**で、`GenerateDataKey` と `Decrypt` のイベントを探し、`requestParameters.encryptionContext` が記録されていることを確認します。

4. **実験**：キーポリシーに、`kms:EncryptionContext:tenant` が `A` の場合だけ `kms:Decrypt` を許可する条件を加えて（自分の IAM ユーザーやロールに対して）、テナント B のコンテキストでは暗号化もできなくなることを確認してみましょう。

### 振り返りの問い

- データキーを KMS の外で使うことの利点と、リスクは何か？
- KMS キーを自動ローテーションしても、`blob` を復号できるのはなぜか？

### 後片付け

キーの**削除をスケジュール**します（最短7日の待機期間があります）。

---

## ラボ4：CloudTrail を Athena で分析する

**目的**：調査のための、CloudTrail のログの読み方を身につける。

**所要時間**：45分 / **料金**：Athena のスキャン量に応じて（少量なら数円）

### 手順

1. **CloudTrail の証跡を作る**（全リージョン、S3 に保存）。いくつかの操作（IAM ユーザーの作成、S3 バケットの作成、失敗する API の呼び出し）をして、ログを溜めます。

2. **CloudTrail のコンソールの「Athena テーブルを作成」**で、テーブルを作ります（または CloudTrail Lake を使います）。

3. **調査のクエリを書く**：

    ```sql
    -- 1. AccessDenied が多いプリンシパル（偵察の兆候）
    SELECT useridentity.arn, eventsource, eventname, count(*) AS cnt
    FROM cloudtrail_logs
    WHERE errorcode IN ('AccessDenied', 'Client.UnauthorizedOperation')
    GROUP BY 1, 2, 3
    ORDER BY cnt DESC
    LIMIT 20;

    -- 2. IAM の変更（永続化の兆候）
    SELECT eventtime, useridentity.arn, eventname, sourceipaddress, requestparameters
    FROM cloudtrail_logs
    WHERE eventsource = 'iam.amazonaws.com'
      AND eventname IN ('CreateUser', 'CreateAccessKey', 'AttachUserPolicy',
                        'PutRolePolicy', 'UpdateAssumeRolePolicy', 'CreateLoginProfile')
    ORDER BY eventtime DESC;

    -- 3. 特定のアクセスキーで行われた操作（漏えいの調査）
    SELECT eventtime, eventsource, eventname, awsregion, sourceipaddress, useragent
    FROM cloudtrail_logs
    WHERE useridentity.accesskeyid = 'AKIA...'
    ORDER BY eventtime;

    -- 4. ルートユーザーの使用
    SELECT eventtime, eventname, sourceipaddress
    FROM cloudtrail_logs
    WHERE useridentity.type = 'Root'
    ORDER BY eventtime DESC;
    ```

### 振り返りの問い

- クエリ3 で、`useragent` から何がわかるか？（攻撃ツールの痕跡が残ることがあります）
- データイベントを有効にしていないと、S3 の漏えいの調査で何がわからないか？

### 後片付け

証跡を削除（または停止）、S3 バケットのログ、Athena のテーブルを削除します。

---

## ラボ5：意図的に脆弱な AWS 環境で攻撃者の視点を学ぶ

AWS の設定ミスを、**攻撃者として**突いていく演習です。攻撃の手口を知ることで、防御の設計の意味がわかります。

| 演習 | 内容 | 費用 |
|---|---|---|
| **[flAWS](http://flaws.cloud/)** | ブラウザだけで遊べる、AWS の設定ミスを突く6レベルのチャレンジ（公開バケット、漏えいしたキー、スナップショット、IMDS など）。**最初の1本に最適** | 無料（作者の環境） |
| **[flAWS 2](http://flaws2.cloud/)** | 攻撃者（Attacker）と防御者（Defender）の2つの道。防御者の道では、CloudTrail のログを分析して侵入を調べる | 無料（作者の環境） |
| **[CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat)**（Rhino Security Labs） | **自分のアカウント**に、脆弱な環境を Terraform でデプロイし、シナリオ（IAM の権限昇格、SSRF、Lambda の悪用など）を攻略する | 自分のアカウントの料金（終わったら必ず destroy） |
| **[Pacu](https://github.com/RhinoSecurityLabs/pacu)** | AWS の攻撃のフレームワーク。CloudGoat と組み合わせて使う。**自分の環境以外に使わないこと** | 無料 |
| **[AWSGoat](https://github.com/ine-labs/AWSGoat)**（INE） | OWASP Top 10 と AWS の設定ミスを組み合わせた、脆弱なアプリケーションの環境 | 自分のアカウントの料金 |
| **[Wiz The Big IAM Challenge](https://bigiamchallenge.com/)** | IAM のポリシーの読み解きに特化したブラウザのチャレンジ | 無料 |
| **[Wiz CTF / Cloud Security Championship](https://www.cloudsecuritychampionship.com/)** | Wiz の、クラウドセキュリティの CTF | 無料 |

!!! tip "flAWS をやった後に考えること"
    各レベルで「**どの設定を変えていれば、この攻撃は成立しなかったか**」と「**この攻撃を、どのサービスで検知できたか**」を書き出してください。それがそのまま、SCS の問題の答えになっています。

---

## AWS 公式のワークショップ

[AWS Workshops](https://catalog.workshops.aws/) には、無料で使える、手順付きのハンズオンが多数あります。「Security」のカテゴリから探すか、次のキーワードで検索してください。

| キーワード | 内容 |
|---|---|
| **AWS Security Workshops** | IAM、検知、データ保護、インシデント対応のワークショップの入り口 |
| **Threat Detection and Response** | GuardDuty、Security Hub、Detective を使った検知と対応 |
| **Data Perimeter** | SCP、RCP、VPC エンドポイントポリシーで、データ境界を作る |
| **Amazon EKS Security** | EKS のセキュリティのベストプラクティスを実装する |
| **AWS Network Firewall** | 集中型の検査アーキテクチャを作る |
| **Amazon Bedrock Guardrails** | 生成 AI のガードレールを設定する |
| **Incident Response Playbooks** | 侵害のシミュレーションと対応 |

AWS のイベント（AWS Summit や re:Inforce）では、**AWS Jam**（チームで課題を解くゲーム形式のハンズオン）や、**GameDay** が開催されることもあります。

## 参考

- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Hacking the Cloud](https://hackingthe.cloud/)：AWS、Azure、GCP の攻撃のテクニックの百科事典です。防御側にも参考になります。
- [Rhino Security Labs ブログ](https://rhinosecuritylabs.com/blog/)：クラウドの攻撃の研究。
- [Datadog Security Labs](https://securitylabs.datadoghq.com/)：クラウドの脅威の調査記事。実際の攻撃者の手口が詳しく書かれています。
- [Stratus Red Team](https://stratus-red-team.cloud/)（Datadog）：クラウドの攻撃のテクニックを、**検知のテストのために**自分の環境で再現するツールです。GuardDuty が何を検知できるかを確かめられます。
