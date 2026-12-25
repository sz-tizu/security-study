# 学習ガイド

## なぜ2つの試験を一緒に学ぶのか

一見すると、AWS Security Specialty（以下 SCS）は「クラウドのサービス知識」、情報処理安全確保支援士（以下 SC）は「日本の汎用セキュリティ知識と法規」で、別物に見えます。でも、中身はかなり重なっています。

| 観点 | SCS-C03 | SC | 重なり |
|---|---|---|---|
| 暗号・鍵管理 | KMS、CloudHSM、エンベロープ暗号化 | 共通鍵/公開鍵、ハイブリッド暗号、鍵管理 | ◎ 同じ原理の実装と理論 |
| 認証・認可 | IAM、STS、Identity Center、Cognito | SAML、OAuth、OIDC、Kerberos、FIDO | ◎ フェデレーションは同じ仕組み |
| ネットワーク | VPC、SG/NACL、WAF、Shield | FW、IDS/IPS、WAF、VPN、DNS | ◎ |
| ログ・検知 | CloudTrail、GuardDuty、Security Hub | SIEM、ログ分析、IDS | ○ |
| インシデント対応 | 自動対応、フォレンジック | CSIRT、NIST SP 800-61、証拠保全 | ○ |
| Web | WAF のルール設計 | XSS/SQLi/CSRF を**コードレベル**で | △ SC の方がずっと深い |
| 法規・管理 | Artifact、コンプライアンス | 法律、ISMS、ガイドライン | △ SC が中心 |

!!! tip "相乗効果"
    SC で「なぜエンベロープ暗号化が必要か（大量データを公開鍵暗号で暗号化すると遅い、鍵の更新が大変）」を理解していると、SCS で KMS の `GenerateDataKey` の問題がすぐ解けます。逆に、AWS の IAM ポリシー評価ロジックを知っていると、SC の「アクセス制御方式（DAC / MAC / RBAC / ABAC）」の問題で具体例が浮かぶようになります。

## 推奨ルート

```mermaid
flowchart TD
    S([スタート]) --> Q{今のレベルは?}
    Q -->|IT基礎はあるが<br/>セキュリティは初学| P1
    Q -->|応用情報レベル| P2
    Q -->|AWS実務あり| P3

    P1["Phase 1: 基礎理論を一周<br/>リスク / 暗号 / PKI / 認証 / NW"] --> P2
    P2["Phase 2: 攻撃と防御<br/>Web / 攻撃手法 / セキュア開発 / 運用"] --> P3
    P3["Phase 3: AWS<br/>IAM → データ保護 → 検知 → IR → インフラ → ガバナンス"] --> P4
    P4["Phase 4: 試験別の仕上げ<br/>SCS: 公式模試・シナリオ / SC: 科目B過去問"] --> E([受験])

    P2 -.並行.-> L1[Webラボ / CTF]
    P3 -.並行.-> L2[AWSラボ]
```

### Phase 1：基礎理論（目安 30〜40時間）

1. [セキュリティとリスクの考え方](../fundamentals/risk.md)：用語の正確な定義から始めます。SC の記述問題は**用語の使い方が正確か**で点が決まります。
2. [暗号技術](../fundamentals/crypto.md) → [PKI と TLS](../fundamentals/pki-tls.md)：ここが全ての土台です。時間をかけてください。
3. [認証・認可・ID連携](../fundamentals/auth.md)
4. [ネットワークセキュリティ](../fundamentals/network.md)

### Phase 2：攻撃と防御（目安 40〜50時間）

5. [Web アプリケーションセキュリティ](../fundamentals/web.md)：SC の科目B で毎回のように出ます。**実際に脆弱なアプリを触る**のが一番の近道です（[Web・CTF ラボ](../labs/web-labs.md)）。
6. [攻撃手法と脅威インテリジェンス](../fundamentals/attacks.md)
7. [セキュア開発](../fundamentals/secure-dev.md)
8. [運用・インシデント対応・フォレンジック](../fundamentals/operations.md)
9. [ガバナンス・法規・フレームワーク](../fundamentals/governance.md)

### Phase 3：AWS（目安 50〜70時間）

AWS は**IAM を最初に**やります。他のすべてのサービスは IAM の上で動いているからです。

10. [IAM とアクセス制御](../aws/iam.md)：SCS-C03 で最大の配点（20%）です。
11. [データ保護と KMS](../aws/data-protection.md)
12. [検知](../aws/detection.md) → [インシデント対応](../aws/incident-response.md)
13. [インフラストラクチャ保護](../aws/infrastructure.md)
14. [ガバナンスとマルチアカウント](../aws/governance.md)
15. [生成 AI のセキュリティ](../aws/genai.md)：C03 で新しく入った範囲です。
16. [試験シナリオ演習](../aws/scenarios.md)

### Phase 4：仕上げ

=== "SCS-C03"

    - AWS Skill Builder の **公式練習問題（Official Practice Question Set）** と **公式模擬試験（Official Practice Exam）** を解きます。
    - 間違えた問題は「どのサービスの、どの仕様を知らなかったか」を必ず公式ドキュメントで確認します。
    - [試験シナリオ演習](../aws/scenarios.md) の「選択肢を削る思考法」を身につけます。
    - 本番は 65問 / 170分 と長丁場です。英語の原文表示に切り替えられるので、日本語訳が不自然な問題は原文で読むのが鉄則です。

=== "支援士"

    - **科目A-1（旧午前I）**：応用情報技術者試験に合格済み、または前回の SC で科目A-1 に合格している等の条件で免除されます。条件は IPA で確認してください。
    - **科目A-2（旧午前II）**：過去問の繰り返しで十分戦えます。[過去問道場](https://www.sc-siken.com/sckakomon.php) が定番です。
    - **科目B（旧午後）**：最も重要です。CBT 化で新しい問題は非公開になりましたが、**令和7年度までの過去問は IPA で公開されています**。最低でも直近5年分を、時間を計って解きます。解き方は [科目Bの解き方](../sc/kamoku-b.md) で。

## 学習の進め方のコツ

### 1. 「説明できるか」でチェックする

各章を読み終えたら、何も見ずに次のように説明できるか確かめてください。

- 「TLS 1.3 のハンドシェイクで、なぜ前方秘匿性が得られるのか」
- 「IAM でポリシーの明示的 Deny と SCP がどう組み合わさって、最終的な許可が決まるのか」
- 「CSRF 対策のトークンは、なぜ攻撃者に推測されてはいけないのか。SameSite=Lax の Cookie だけで十分か」

説明できない部分が、まだ理解していない部分です。SC の記述問題は、まさにこの「短い説明」を書かせる試験です。

### 2. 攻撃者の視点を持つ

防御策は、**どんな攻撃のどの段階を止めるのか**とセットで覚えると忘れにくくなります。例えば「WAF を入れる」ではなく「WAF は L7 の入力パターンで攻撃を検知するので、正規の通信に紛れた SQLi は止められるが、認可の不備（IDOR）は止められない」まで考えます。

### 3. 手を動かす

- AWS は**個人の学習用アカウント**を作り、Organizations で SCP を書き、GuardDuty のサンプル検出結果を EventBridge に流してみる。これを一度でもやると、試験問題の解像度が大きく変わります。
- 予算アラート（AWS Budgets）の設定を**最初に**やっておきましょう。

### 4. 一次情報を読む習慣

試験対策本はとても役に立ちますが、要約です。本サイトの各章末にある「参考文献」から、RFC・NIST SP・AWS ドキュメントの該当箇所を一度は開いてみてください。原典を読むと「なぜそう決まっているのか」が書いてあることが多く、理解がぐっと深まります。

## 時間の目安

| 前提 | SC | SCS-C03 | 両方 |
|---|---|---|---|
| 応用情報合格 + AWS 実務1年以上 | 120〜200h | 60〜100h | 170〜270h |
| 応用情報合格 + AWS 未経験 | 120〜200h | 120〜180h | 220〜340h |
| 基本情報レベル | 250〜350h | 150〜200h | 350〜480h |

あくまで目安です。科目B は「解き方」の比重が大きいので、知識量よりも演習量が効いてきます。

## 参考：学習計画に使えるリソース

- [AWS Certified Security – Specialty 公式ページ](https://aws.amazon.com/certification/certified-security-specialty/) / [SCS-C03 試験ガイド](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html)：**出題範囲の一次情報**です。
- [AWS Skill Builder](https://skillbuilder.aws/)：公式の練習問題・模擬試験・Exam Prep コース。
- [IPA 情報処理安全確保支援士試験](https://www.ipa.go.jp/shiken/kubun/sc.html)：試験要綱・シラバス・過去問題。
- [IPA 試験要綱・シラバス](https://www.ipa.go.jp/shiken/syllabus/index.html)：出題範囲の一次情報。**シラバスの用語リストは、そのまま学習チェックリストに使えます**。
- [情報処理安全確保支援士 過去問道場](https://www.sc-siken.com/)：科目A-2 対策の定番です。
