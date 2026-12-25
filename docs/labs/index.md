# ハンズオン

セキュリティは、**一度でも自分の手で攻撃と防御をやってみると、理解の深さがまるで変わります**。XSS のペイロードを実際に動かす、GuardDuty の検出結果を実際に発生させる、CloudTrail のログを実際に読む。そうした体験が、試験の問題文を読んだときの「解像度」になります。

!!! danger "必ず守ること"
    - 攻撃の練習は、**自分で管理している環境**、または**明示的に許可された演習環境**（このページで紹介するもの）だけで行ってください。
    - 他人のシステムに許可なく攻撃を試みることは、**不正アクセス禁止法などの法律に違反する**おそれがあります（[法規](../fundamentals/governance.md#不正アクセス禁止法)）。「勉強のため」は理由になりません。
    - 意図的に脆弱なアプリ（Juice Shop など）は、**インターネットに公開しないで**ください。ローカルの環境（localhost）で動かします。

## 環境の準備

### AWS の学習用アカウント

1. 普段の仕事用とは**別の**、個人の学習用アカウントを作ります。
2. **最初に** AWS Budgets で予算のアラート（例：月 10 USD）を設定します。
3. ルートユーザーに MFA を設定し、日常の作業用には IAM Identity Center のユーザーを作ります。
4. 可能なら、Organizations を有効にして、「管理アカウント」と「サンドボックスのメンバーアカウント」に分けます。**SCP や委任管理者の練習**ができるようになります。
5. 使い終わったリソースは必ず削除します（とくに NAT ゲートウェイ、Network Firewall、Shield Advanced、OpenSearch は高額です）。

!!! warning "Shield Advanced は絶対に有効にしない"
    AWS Shield Advanced は、**1年間の契約で月額 3,000 USD** です。練習で有効にしないでください。

### ローカルの演習環境

- **Docker**：脆弱な Web アプリを、安全にローカルで動かせます。
- **Burp Suite Community Edition**：ブラウザとサーバーの間の HTTP リクエストを見て、書き換えるためのプロキシです。Web のセキュリティの学習には必須です。
- **OWASP ZAP**：オープンソースの Web 脆弱性スキャナー兼プロキシ。
- **Wireshark**：パケットキャプチャ。

## ラボの一覧

<div class="grid cards" markdown>

-   :material-aws:{ .lg .middle } **[AWS ラボ](aws-labs.md)**

    ---

    IAM の評価ロジック、GuardDuty から EventBridge への自動対応、KMS のエンベロープ暗号化、CloudTrail のログ分析、意図的に脆弱な AWS 環境（flAWS、CloudGoat）

-   :material-web:{ .lg .middle } **[Web・CTF ラボ](web-labs.md)**

    ---

    PortSwigger Web Security Academy、OWASP Juice Shop、CTF、暗号の演習（Cryptopals）、フォレンジックの演習

</div>

## 学習の段階に合わせた進め方

| 段階 | おすすめ |
|---|---|
| 基礎理論を読みながら | [PortSwigger](https://portswigger.net/web-security) の Apprentice レベルのラボ、[webauthn.io](https://webauthn.io/)、[tls13.xargs.org](https://tls13.xargs.org/) |
| Web を学んだ後 | OWASP Juice Shop、PortSwigger の Practitioner レベル |
| AWS の IAM を学んだ後 | AWS ラボ1（IAM の評価ロジック）、flAWS |
| AWS の検知・対応を学んだ後 | AWS ラボ2（GuardDuty の自動対応）、ラボ4（CloudTrail の分析） |
| 仕上げ | CloudGoat、CTF への参加 |
