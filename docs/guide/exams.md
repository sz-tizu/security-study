# 試験制度まとめ

!!! warning "情報の鮮度"
    2026年12月時点の情報です。どちらの試験も制度改定が続いています。申込前に必ず公式情報を確認してください。

## AWS Certified Security – Specialty（SCS-C03）

2025年12月2日から **SCS-C03** に切り替わりました（SCS-C02 は 2025年12月1日まで）。

### 基本情報

| 項目 | 内容 |
|---|---|
| 問題数 | 65問（うち15問は採点されない評価用の問題） |
| 試験時間 | 170分 |
| 形式 | 択一、複数選択、並べ替え（ordering）、組み合わせ（matching） |
| 合格ライン | 750 / 1000（スケールスコア） |
| 受験料 | 300 USD |
| 有効期間 | 3年 |
| 受験方法 | テストセンター、またはオンライン監督（OnVUE） |

### ドメインと配点

```mermaid
pie showData
    title SCS-C03 ドメイン配点(%)
    "1. Detection" : 16
    "2. Incident Response" : 14
    "3. Infrastructure Security" : 18
    "4. Identity and Access Management" : 20
    "5. Data Protection" : 18
    "6. Security Foundations and Governance" : 14
```

| ドメイン | 配点 | 本サイトの対応章 |
|---|---|---|
| 1. 検知（Detection） | 16% | [検知](../aws/detection.md) |
| 2. インシデント対応（Incident Response） | 14% | [インシデント対応](../aws/incident-response.md) |
| 3. インフラストラクチャセキュリティ | 18% | [インフラストラクチャ保護](../aws/infrastructure.md) |
| 4. アイデンティティとアクセス管理 | 20% | [IAM とアクセス制御](../aws/iam.md) |
| 5. データ保護 | 18% | [データ保護と KMS](../aws/data-protection.md) |
| 6. セキュリティの基盤とガバナンス | 14% | [ガバナンスとマルチアカウント](../aws/governance.md) |

### C02 から C03 で何が変わったか

- 旧「Threat Detection and Incident Response」と「Security Logging and Monitoring」が、**Detection** と **Incident Response** に組み直されました。
- IAM の配点が **16% → 20%** に上がりました。
- 新しく範囲に入った主なトピック:
    - **生成 AI アプリケーションのガードレール**（Amazon Bedrock Guardrails。OWASP Top 10 for LLM Applications が参照されています）
    - **Amazon Security Lake と OCSF**（Open Cybersecurity Schema Framework）
    - **AWS Verified Access**、**Amazon Verified Permissions**
    - **IAM Roles Anywhere**
    - **リソースコントロールポリシー（RCP）**
    - 機密データのマスキング（CloudWatch Logs のデータ保護ポリシーなど）
    - **MACsec**、**Network Access Analyzer**

!!! tip "C03 の傾向"
    「サービス名を知っているか」より「**複数のサービスを組み合わせて、運用負荷が最小で、要件を満たす構成を選べるか**」が問われます。選択肢には、どれも技術的には動くものが並びます。その中から「最も運用負荷が低い（LEAST operational overhead）」「最もコスト効率が良い」ものを選ぶ問題が多いです。

## 情報処理安全確保支援士試験（SC）

### CBT 化（令和8年度〜）

IPA は2025年8月に、応用情報技術者試験・高度試験・支援士試験を **2026年度（令和8年度）から CBT 方式に移行する**と発表しました。問われる知識・技能の範囲、出題形式、問題数、試験時間は変わりませんが、次の点が変わっています。

| 項目 | 旧（〜令和7年度） | 新（令和8年度〜 CBT） |
|---|---|---|
| 科目名 | 午前I / 午前II / 午後 | **科目A-1 / 科目A-2 / 科目B** |
| 実施時期 | 春期・秋期（年2回） | 前期・後期（年2回） |
| 実施日 | 1日で全科目 | **科目A群と科目B群を別の日に受験** |
| 問題の公開 | 試験後に問題・解答例・採点講評を公開 | **非公開** |

### 科目の構成

| 科目 | 時間 | 形式 | 合格基準 |
|---|---|---|---|
| 科目A-1（旧午前I） | 50分 | 四肢択一 30問 | 60点以上 |
| 科目A-2（旧午前II） | 40分 | 四肢択一 25問 | 60点以上 |
| 科目B（旧午後） | 150分 | 記述式 4問中2問を選択 | 60点以上 |

※ 科目A-1 と A-2 の間に10分の休憩があります。

```mermaid
flowchart LR
    A1["科目A-1<br/>50分・30問<br/>（免除制度あり）"] --> A2["科目A-2<br/>40分・25問"]
    A2 -->|別の日| B["科目B<br/>150分・記述<br/>4問中2問"]
    B --> R{"全科目<br/>60点以上?"}
    R -->|Yes| OK([合格 → 登録で<br/>情報処理安全確保支援士])
    R -->|No| NG([不合格])
```

!!! note "過去問の扱い"
    CBT 化以降の問題は非公開ですが、**令和7年度までの問題・解答例・採点講評は IPA のサイトで引き続き公開**されています。出題範囲・形式は変わらないので、過去問は今でも最良の教材です。特に**採点講評**には「受験者がどこで間違えたか」が書かれていて、記述のコツがつかめます。

!!! info "2027年度以降の見直し"
    IPA は2027年度（令和9年度）以降に向けて、試験制度の見直しの方向性も公表しています。今後の受験予定がある方は、[IPA のニュース](https://www.ipa.go.jp/shiken/index.html)をこまめに確認してください。

### 登録と維持

- 合格後に**登録**すると「情報処理安全確保支援士（登録セキスペ）」を名乗れます（名称独占資格）。
- 登録後は、毎年のオンライン講習と、3年に1回の実践講習（または特定講習）の受講が**義務**です。費用もかかるので、登録するかは目的に合わせて決めましょう。合格の実績は登録しなくても残ります。

## 参考リンク

- [AWS Certified Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/)（公式・試験ガイド）
- [AWS Certified Security – Specialty (SCS-C03) Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html)：**試験ガイドの本文**。タスクステートメントごとの出題範囲が書かれています
- [AWS Certification – Exam Guides 一覧](https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html)
- [IPA 情報処理安全確保支援士試験](https://www.ipa.go.jp/shiken/kubun/sc.html)
- [IPA 過去問題](https://www.ipa.go.jp/shiken/mondai-kaiotu/index.html)
- [CBT-Solutions 応用情報・高度試験 申込ページ](https://cbt-s.com/examinee/examination/ap_koudo_sc_r8cbt_zenki)
- [IPA 情報処理安全確保支援士制度（登録・講習）](https://www.ipa.go.jp/jinzai/riss/index.html)
