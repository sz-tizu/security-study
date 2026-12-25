---
hide:
  - navigation
---

# セキュリティ深掘りノート

**AWS Certified Security – Specialty（SCS-C03）** と **情報処理安全確保支援士（SC）** に合格できる水準まで、セキュリティを「暗記」ではなく「仕組み」から理解するための学習サイトです。

!!! abstract "このサイトの方針"
    - **理解 > 詰め込み**：各トピックで「なぜそうなっているのか」「破るとしたらどこか」を説明します。
    - **図で掴む**：通信の流れ・評価ロジック・攻撃の連鎖は、できるだけ図にしています。
    - **一次情報へつなぐ**：各章末に、公式ドキュメント・RFC・NIST・IPA・良書・ハンズオン環境へのリンクを厚く付けています。本サイトは「地図」で、「原典」は別にあります。
    - **手を動かす**：[ハンズオン](labs/index.md) で、実際に攻撃・検知・防御を体験できる環境を紹介します。

---

## 全体マップ

```mermaid
flowchart LR
    subgraph F["基礎理論（両試験共通）"]
        R[リスクの考え方] --> C[暗号]
        C --> P[PKI / TLS]
        P --> A[認証・認可]
        A --> N[ネットワーク]
        N --> W[Web]
        W --> K[攻撃手法]
        K --> D[セキュア開発]
        D --> O[運用・IR]
        O --> G[ガバナンス・法規]
    end
    subgraph AWS["AWS（SCS-C03）"]
        I[IAM] --> DT[検知]
        DT --> IR[インシデント対応]
        I --> INF[インフラ保護]
        I --> DP[データ保護 / KMS]
        DP --> GV[ガバナンス]
        GV --> AI[生成AI]
    end
    subgraph SC["支援士（SC）"]
        B[科目Bの解き方] --> CS[ケーススタディ]
        CS --> KW[キーワード]
    end
    F --> AWS
    F --> SC
    AWS -.クラウド問題に効く.-> SC
    SC -.設計の根拠が強くなる.-> AWS
```

## コンテンツ

<div class="grid cards" markdown>

-   :material-map-marker-path:{ .lg .middle } **学習ガイド**

    ---

    どの順で何を読み、何を手で試すか。学習時間の目安と、2つの試験を同時に進める戦略。

    [:octicons-arrow-right-24: 学習ガイド](guide/how-to-study.md) ・ [試験制度まとめ](guide/exams.md)

-   :material-book-open-variant:{ .lg .middle } **基礎理論**

    ---

    リスク、暗号、PKI/TLS、認証、ネットワーク、Web、攻撃手法、セキュア開発、運用、法規まで。支援士の範囲をほぼ網羅し、AWSの土台にもなる部分。

    [:octicons-arrow-right-24: 基礎理論へ](fundamentals/index.md)

-   :material-aws:{ .lg .middle } **AWSセキュリティ**

    ---

    SCS-C03の6ドメインに沿って、IAMの評価ロジック、KMSのエンベロープ暗号化、GuardDuty→EventBridgeの自動対応などを、設計判断のレベルで解説します。

    [:octicons-arrow-right-24: AWSへ](aws/index.md)

-   :material-pencil-ruler:{ .lg .middle } **支援士対策**

    ---

    科目B（旧午後）の記述問題をどう読み、どう書くか。オリジナルのケーススタディと、頻出キーワード集。

    [:octicons-arrow-right-24: 支援士へ](sc/index.md)

-   :material-flask-outline:{ .lg .middle } **ハンズオン**

    ---

    AWSの検知・対応ラボ、脆弱なWebアプリ、CTF。読むだけでは身につかない部分を、安全な環境で体験します。

    [:octicons-arrow-right-24: ハンズオンへ](labs/index.md)

-   :material-bookshelf:{ .lg .middle } **参考文献・リンク集**

    ---

    書籍、公式ドキュメント、標準規格、ブログ、動画、コミュニティ。目的別・レベル別に整理しています。

    [:octicons-arrow-right-24: リンク集へ](references.md)

</div>

## 記号の読み方

| 表記 | 意味 |
|---|---|
| <span class="tag-aws">AWS</span> | SCS-C03 で特に問われやすい |
| <span class="tag-sc">SC</span> | 支援士で特に問われやすい |
| <span class="tag-both">両方</span> | どちらの試験でも重要 |
| !!! tip | 理解を助けるコツや覚え方 |
| !!! warning | 引っかけ・誤解しやすい点 |
| !!! example | 具体例・試験風の問い |
| ??? question "考えてみよう" | 折りたたみの演習問題（クリックで答え） |

!!! warning "免責"
    本サイトは個人の学習ノートです。試験の範囲や制度、各サービスの仕様は変わります。受験や実務の前には、[AWS の試験ガイド](https://aws.amazon.com/certification/certified-security-specialty/) と [IPA の試験情報](https://www.ipa.go.jp/shiken/kubun/sc.html)、各サービスの公式ドキュメントで必ず最新情報を確認してください。紹介している攻撃手法は、**自分で管理する環境、または明示的に許可された環境でのみ**試してください（[不正アクセス禁止法](fundamentals/governance.md#不正アクセス禁止法) に注意）。
