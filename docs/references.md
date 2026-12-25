# 参考文献・リンク集

各章の末尾にも参考文献を載せていますが、ここでは**目的別・レベル別**に整理しています。「どこから手をつければいいか」に迷ったら、各カテゴリの ⭐ から始めてください。

!!! note "書籍について"
    書籍は版が改まるので、購入するときは最新版を確認してください。試験の対策本は、**SCS-C03 対応**、**支援士の CBT 対応（令和8年度以降）**の版を選んでください。

## 1. 出題範囲の一次情報

まずここを確認します。試験で問われる範囲は、ここに書かれていることがすべてです。

| リソース | 内容 |
|---|---|
| ⭐ [AWS Certified Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/) | 試験ガイド（Exam Guide）、サンプル問題 |
| ⭐ [IPA 情報処理安全確保支援士試験](https://www.ipa.go.jp/shiken/kubun/sc.html) | 試験の概要 |
| ⭐ [IPA 試験要綱・シラバス](https://www.ipa.go.jp/shiken/syllabus/index.html) | 出題範囲と用語の一覧 |
| ⭐ [IPA 過去問題](https://www.ipa.go.jp/shiken/mondai-kaiotu/index.html) | 令和7年度までの問題、解答例、**採点講評** |

## 2. 書籍

### 2.1 基礎を固める（両試験共通）

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| ⭐ 暗号技術入門 第3版 秘密の国のアリス | 結城浩 / SB クリエイティブ | 暗号の最初の1冊。数式なしで仕組みがわかる |
| ⭐ 体系的に学ぶ 安全なWebアプリケーションの作り方 第2版 | 徳丸浩 / SB クリエイティブ | **支援士の受験者は必読**。Web の脆弱性のバイブル |
| マスタリングTCP/IP 入門編 | 井上直也ほか / オーム社 | ネットワークの基礎 |
| プロフェッショナル SSL/TLS | Ivan Ristić（齋藤孝道 監訳）/ ラムダノート | TLS の設計と攻撃の決定版 |
| Webブラウザセキュリティ | 米内貴志 / ラムダノート | SOP、CORS、CSP をブラウザの側から深く |
| 図解即戦力 暗号と認証のしくみと理論がこれ1冊でしっかりわかる教科書 | 光成滋生 / 技術評論社 | 実装寄りの暗号と認証 |
| 情報セキュリティの敗北史 | アンドリュー・スチュワート / 白水社 | なぜセキュリティは失敗し続けるのか。歴史から考える |

### 2.2 認証・ID 連携

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| ⭐ OAuth・OIDC の解説書シリーズ | Auth屋（[BOOTH](https://authya.booth.pm/)） | 日本語で OAuth / OIDC を理解するならこれ |
| OAuth徹底入門 | Justin Richer、Antonio Sanso / 翔泳社 | OAuth 2.0 を実装しながら理解する |
| 認証と認可 Keycloak入門 | 和田広之ほか / リックテレコム | OSS の IdP で、ID 連携を実際に動かす |

### 2.3 設計・開発

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| 脅威モデリング | Adam Shostack / 翔泳社 | 脅威モデリングの決定版 |
| セキュア・バイ・デザイン | Dan Bergh Johnsson ほか / マイナビ出版 | DDD とセキュリティ。Java のコード例 |
| Hacking: 美しき策謀 第2版 | Jon Erickson / オライリー・ジャパン | メモリ破壊の脆弱性を C とアセンブリから |

### 2.4 攻撃・演習

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| ハッキング・ラボのつくりかた 完全版 | IPUSIRON / 翔泳社 | 自宅に演習環境を作る |
| Webセキュリティ担当者のための脆弱性診断スタートガイド 第2版 | 上野宣 / 翔泳社 | Burp Suite を使った診断の入門 |
| 詳解セキュリティコンテスト | 梅内翼ほか / マイナビ出版 | CTF の各ジャンルを体系的に |

### 2.5 運用・インシデント対応

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| インシデントレスポンス 第3版 | Jason T. Luttgens ほか / 日経BP | インシデント対応とフォレンジックの定番 |

### 2.6 試験対策

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| ⭐ 情報処理教科書 情報処理安全確保支援士 | 上原孝之 / 翔泳社 | 支援士の定番の教科書（毎年改訂） |
| 徹底解説 情報処理安全確保支援士 本試験問題 | アイテック | 過去問の詳しい解説 |
| 情報処理安全確保支援士 午後問題の重点対策 | 三好康之 / アイテック | 科目B（旧午後）の読み方と解き方 |
| ポケットスタディ 情報処理安全確保支援士 | 村山直紀 / 秀和システム | 用語の確認に |
| AWS 認定セキュリティ – 専門知識 の対策本 | 各社 | **SCS-C03 対応版**を選ぶ。C02 の本は、ドメインの構成が違うので注意 |

### 2.7 読み物（モチベーションと視野を広げる）

| 書籍 | 著者・出版社 | ひとこと |
|---|---|---|
| サイバー戦争 終末のシナリオ | ニコール・パーロース / 早川書房 | ゼロデイの市場を描いたノンフィクション |
| サンドワーム | アンディ・グリーンバーグ / 角川新書 | 国家による破壊的なサイバー攻撃の記録 |
| カッコウはコンピュータに卵を産む | クリフォード・ストール / 草思社 | 1980年代の、ハッカー追跡の古典。インシデント対応の原点 |

## 3. 公的機関・標準

### 3.1 日本

| リソース | 内容 |
|---|---|
| ⭐ [IPA セキュリティセンター](https://www.ipa.go.jp/security/index.html) | 10大脅威、安全なウェブサイトの作り方、各種ガイドライン |
| ⭐ [IPA 情報セキュリティ10大脅威](https://www.ipa.go.jp/security/10threats/index.html) | 毎年の脅威のランキングと解説 |
| [IPA 安全なウェブサイトの作り方](https://www.ipa.go.jp/security/vuln/websecurity/about.html) | Web の脆弱性と対策 |
| [JPCERT/CC](https://www.jpcert.or.jp/) | 注意喚起、インシデント対応、技術資料 |
| [JPCERT/CC Eyes](https://blogs.jpcert.or.jp/ja/) | 攻撃の技術的な分析 |
| [JVN](https://jvn.jp/) | 日本の脆弱性情報 |
| [NISC / 国家サイバー統括室](https://www.nisc.go.jp/) | 国のサイバーセキュリティ政策 |
| [経済産業省 サイバーセキュリティ政策](https://www.meti.go.jp/policy/netsecurity/) | 経営ガイドライン、SBOM の手引 |
| [個人情報保護委員会](https://www.ppc.go.jp/) | 個人情報保護法のガイドライン |
| [警察庁 サイバー空間をめぐる脅威の情勢等](https://www.npa.go.jp/publications/statistics/cybersecurity/index.html) | ランサムウェアの被害の統計 |
| [CRYPTREC](https://www.cryptrec.go.jp/) | 電子政府推奨暗号 |
| [e-Gov 法令検索](https://laws.e-gov.go.jp/) | 法令の条文 |
| [総務省 国民のためのサイバーセキュリティサイト](https://www.soumu.go.jp/main_sosiki/cybersecurity/kokumin/) | 基礎的な解説 |

### 3.2 海外・国際

| リソース | 内容 |
|---|---|
| ⭐ [NIST CSRC](https://csrc.nist.gov/) | SP 800 シリーズ（800-30、800-53、800-61、800-63、800-207 など） |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | CSF 2.0 |
| [IPA による NIST 文書の日本語訳](https://www.ipa.go.jp/security/reports/oversea/nist/about.html) | 主要な NIST 文書の日本語訳 |
| [CISA](https://www.cisa.gov/) | KEV、勧告、Secure by Design |
| [IETF Datatracker](https://datatracker.ietf.org/) | RFC の検索 |
| [MITRE ATT&CK](https://attack.mitre.org/) / [D3FEND](https://d3fend.mitre.org/) / [ATLAS](https://atlas.mitre.org/) | 攻撃と防御の知識ベース |
| [FIRST](https://www.first.org/) | CVSS、EPSS、CSIRT の国際組織 |
| [CIS](https://www.cisecurity.org/) | CIS Controls、CIS Benchmarks |

## 4. OWASP

| リソース | 内容 |
|---|---|
| ⭐ [OWASP Top 10](https://owasp.org/Top10/) | Web のリスクのランキング |
| ⭐ [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | 脆弱性ごとの具体的な対策 |
| [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) | セキュリティ要件のチェックリスト |
| [OWASP API Security Top 10](https://owasp.org/API-Security/) | API のリスク |
| [OWASP GenAI Security Project](https://genai.owasp.org/) | LLM アプリケーションの Top 10 |
| [OWASP Japan](https://owasp.org/www-chapter-japan/) | 日本の支部。勉強会の情報 |

## 5. AWS

### 5.1 必読のドキュメント・ホワイトペーパー

| リソース | ひとこと |
|---|---|
| ⭐ [Well-Architected Framework – Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) | SCS の考え方の背骨 |
| ⭐ [AWS Security Reference Architecture（SRA）](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) | マルチアカウントでの、セキュリティサービスの配置の参照設計 |
| ⭐ [IAM: Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) | ポリシーの評価ロジック |
| ⭐ [AWS Security Incident Response Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/security-incident-response-guide.html) | インシデント対応の一次情報 |
| [AWS KMS Cryptographic Details](https://docs.aws.amazon.com/kms/latest/cryptographic-details/intro.html) | KMS の内部の仕組み |
| [Organizing Your AWS Environment Using Multiple Accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) | OU の設計 |
| [AWS Best Practices for DDoS Resiliency](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/welcome.html) | DDoS 対策 |
| [Data perimeters on AWS](https://aws.amazon.com/identity/data-perimeters-on-aws/) | データ境界 |
| [Amazon EKS Best Practices Guide](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html) | EKS のセキュリティ |

### 5.2 学習のプラットフォーム

| リソース | ひとこと |
|---|---|
| ⭐ [AWS Skill Builder](https://skillbuilder.aws/) | 公式の練習問題、模擬試験、Exam Prep コース |
| ⭐ [AWS Black Belt Online Seminar](https://aws.amazon.com/jp/events/aws-event-resource/archive/) | **日本語**のサービス別の解説資料と動画 |
| [AWS Workshops](https://catalog.workshops.aws/) | 無料のハンズオン |
| [AWS Security Blog](https://aws.amazon.com/blogs/security/) | 新機能とベストプラクティス |
| [AWS re:Post](https://repost.aws/) | Q&A、ナレッジセンター |
| [AWS Events チャンネル（YouTube）](https://www.youtube.com/@AWSEventsChannel) | re:Invent / re:Inforce の講演 |

### 5.3 GitHub のサンプル

| リポジトリ | 内容 |
|---|---|
| [aws-samples/data-perimeter-policy-examples](https://github.com/aws-samples/data-perimeter-policy-examples) | データ境界のポリシーの例 |
| [aws-samples/service-control-policy-examples](https://github.com/aws-samples/service-control-policy-examples) | SCP の例 |
| [aws-samples/aws-incident-response-playbooks](https://github.com/aws-samples/aws-incident-response-playbooks) | インシデント対応のプレイブック |
| [awslabs/amazon-guardduty-tester](https://github.com/awslabs/amazon-guardduty-tester) | GuardDuty の検出結果を発生させるテスト |

## 6. ハンズオン・演習

詳しくは [ハンズオン](labs/index.md) を参照してください。

| リソース | 分野 |
|---|---|
| ⭐ [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Web |
| ⭐ [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Web |
| ⭐ [flAWS](http://flaws.cloud/) / [flAWS 2](http://flaws2.cloud/) | AWS |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | AWS |
| [The Big IAM Challenge](https://bigiamchallenge.com/) | AWS IAM |
| [picoCTF](https://picoctf.org/) | CTF 入門 |
| [TryHackMe](https://tryhackme.com/) / [Hack The Box](https://www.hackthebox.com/) | 総合 |
| [Cryptopals](https://cryptopals.com/) / [CryptoHack](https://cryptohack.org/) | 暗号 |
| [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/) | ネットワークフォレンジック |
| [CyberDefenders](https://cyberdefenders.org/) | ブルーチーム |

## 7. 図解・可視化で理解するサイト

| リソース | 内容 |
|---|---|
| ⭐ [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) | TLS 1.3 を1バイトずつ図解 |
| [Cloudflare Learning Center](https://www.cloudflare.com/learning/) | DDoS、DNS、TLS、ゼロトラストの図解（日本語あり） |
| [webauthn.io](https://webauthn.io/) | WebAuthn を体験 |
| [jwt.io](https://jwt.io/) | JWT のデコード |
| [crt.sh](https://crt.sh/) | CT ログの検索 |
| [SSL Labs](https://www.ssllabs.com/ssltest/) | TLS 設定の診断 |
| [Cedar Playground](https://www.cedarpolicy.com/) | Cedar のポリシーを試す |
| [OCSF Schema Browser](https://schema.ocsf.io/) | OCSF のスキーマ |

## 8. ブログ・ニュース・ポッドキャスト

### 日本語

| リソース | 内容 |
|---|---|
| [徳丸浩の日記](https://blog.tokumaru.org/) | Web セキュリティの解説、事件の分析 |
| [piyolog](https://piyolog.hatenadiary.jp/) | 国内外のインシデントのまとめ。**支援士の科目B の題材のような実例の宝庫** |
| [Security NEXT](https://www.security-next.com/) | セキュリティのニュース |
| [JPCERT/CC Eyes](https://blogs.jpcert.or.jp/ja/) | 技術的な分析 |

### 英語

| リソース | 内容 |
|---|---|
| [Krebs on Security](https://krebsonsecurity.com/) | サイバー犯罪の調査報道 |
| [Schneier on Security](https://www.schneier.com/) | セキュリティと社会の考察 |
| [Hacking the Cloud](https://hackingthe.cloud/) | クラウドの攻撃のテクニック |
| [Datadog Security Labs](https://securitylabs.datadoghq.com/) | クラウドの脅威の調査 |
| [tl;dr sec](https://tldrsec.com/) | セキュリティのニュースレター（週刊）。クラウドと AppSec の良記事がまとまる |
| [Risky Business（ポッドキャスト）](https://risky.biz/) | 週刊のセキュリティニュース |
| [Darknet Diaries（ポッドキャスト）](https://darknetdiaries.com/) | サイバー事件のストーリー。通勤中に |

## 9. コミュニティ・カンファレンス

| リソース | 内容 |
|---|---|
| [SECCON](https://www.seccon.jp/) | 日本最大のセキュリティのコンテスト・カンファレンス |
| [CODE BLUE](https://codeblue.jp/) | 日本の国際的なセキュリティカンファレンス |
| [セキュリティ・キャンプ](https://www.security-camp.or.jp/) | 若手の育成。講義資料も参考になる |
| [JAWS-UG](https://jawsug.connpass.com/) | AWS のユーザーグループ（Security-JAWS などの専門支部あり） |
| [OWASP Japan](https://owasp.org/www-chapter-japan/) | OWASP の日本支部 |
| [日本シーサート協議会](https://www.nca.gr.jp/) | CSIRT の連携 |
| [JNSA（日本ネットワークセキュリティ協会）](https://www.jnsa.org/) | 調査報告、ワーキンググループ |
| [connpass](https://connpass.com/) | 勉強会の検索（「セキュリティ」「AWS」で検索） |

## 10. ツール

| ツール | 用途 |
|---|---|
| [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Web のプロキシ・診断 |
| [OWASP ZAP](https://www.zaproxy.org/) | Web の脆弱性スキャン |
| [Wireshark](https://www.wireshark.org/) | パケットの解析 |
| [Nmap](https://nmap.org/) | ポートスキャン（**自分の環境のみ**） |
| [CyberChef](https://gchq.github.io/CyberChef/) | エンコード、デコード、暗号、ハッシュの「万能ナイフ」 |
| [Prowler](https://github.com/prowler-cloud/prowler) | AWS のセキュリティの設定の評価（OSS） |
| [Trivy](https://github.com/aquasecurity/trivy) | コンテナ、IaC、依存関係のスキャン |
| [Checkov](https://www.checkov.io/) | IaC のスキャン |
| [gitleaks](https://github.com/gitleaks/gitleaks) | リポジトリの秘密情報の検出 |
