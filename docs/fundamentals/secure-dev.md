# セキュア開発

<span class="tag-sc">SC</span>

脆弱性は、後から見つけて直すより、**最初から作り込まない**ほうがはるかに安上がりです。この章では、設計・実装・テスト・リリースの各段階で、セキュリティをどう組み込むかを整理します。

## シフトレフトと Secure SDLC

```mermaid
flowchart LR
    R["要件定義<br/>セキュリティ要件<br/>（ASVS など）"] --> D["設計<br/>脅威モデリング<br/>セキュア設計の原則"]
    D --> I["実装<br/>セキュアコーディング<br/>SAST / SCA<br/>シークレットスキャン"]
    I --> T["テスト<br/>DAST / IAST<br/>ペネトレーションテスト"]
    T --> RL["リリース<br/>署名 / SBOM<br/>IaC スキャン"]
    RL --> O["運用<br/>脆弱性管理<br/>監視 / WAF"]
    O -.フィードバック.-> R
```

**シフトレフト**は、セキュリティの活動を工程の**より早い段階（左側）**に移すことです。設計の段階で見つかった問題の修正コストは、リリース後の数十分の一から百分の一だと言われます。

**DevSecOps** は、CI/CD パイプラインにセキュリティの検査を自動で組み込み、開発のスピードを落とさずにセキュリティを確保する考え方です。

## セキュア設計の原則

Saltzer と Schroeder が1975年に示した原則は、今でもそのまま通用します。

| 原則 | 意味 | 例 |
|---|---|---|
| 最小権限 | 必要最小限の権限だけを与える | IAM ポリシー、DB アカウント |
| **フェールセーフなデフォルト** | 既定は拒否。判断できないときは安全側に倒す | 認可のチェックで例外が起きたら拒否する |
| **完全な仲介** | すべてのアクセスで毎回チェックする | キャッシュした認可の結果を使い回さない |
| 機構の経済性 | 設計はシンプルに | 複雑な仕組みは検証できない |
| **オープン設計** | 安全性を設計の秘密に頼らない（ケルクホフスの原理） | 独自の暗号は使わない |
| 権限の分離 | 複数の条件を満たして初めて許可する | 職務分離、MFA |
| 共通機構の最小化 | 利用者の間で共有する仕組みを減らす | テナントの分離 |
| 心理的受容性 | 使いやすくないと、利用者は回避する | 面倒な手順は抜け道を生む |

## 脅威モデリング

設計の段階で「**何を作っているのか、何がうまくいかなくなりうるのか、それにどう対処するのか、十分にできたか**」を体系的に考える活動です（Adam Shostack の4つの問い）。

### STRIDE

Microsoft が考案した、脅威を分類するためのフレームワークです。各項目は、セキュリティの性質の**裏返し**になっています。

| 脅威 | 意味 | 侵害される性質 | 例 | 対策の例 |
|---|---|---|---|---|
| **S**poofing | なりすまし | 真正性（認証） | 盗んだパスワードでログイン | MFA |
| **T**ampering | 改ざん | 完全性 | リクエストのパラメータ書き換え | 署名、MAC、サーバー側の検証 |
| **R**epudiation | 否認 | 否認防止 | 「その操作はしていない」 | 監査ログ、署名 |
| **I**nformation Disclosure | 情報漏えい | 機密性 | エラーメッセージからの内部情報の漏えい | 暗号化、アクセス制御 |
| **D**enial of Service | サービス妨害 | 可用性 | 大量リクエスト | レート制限、スケーリング |
| **E**levation of Privilege | 権限昇格 | 認可 | 一般ユーザーが管理者の機能を使う | 認可のチェック |

### データフロー図（DFD）を使った進め方

```mermaid
flowchart LR
    U([利用者]) -->|"HTTPS"| GW
    subgraph TB1["信頼境界: AWS VPC"]
        GW[API Gateway] --> L[Lambda]
        L --> DB[(DynamoDB)]
        L --> S3[(S3)]
    end
    EXT([外部決済API]) <-->|"HTTPS"| L
    style TB1 stroke-dasharray: 5 5
```

1. システムを DFD で描きます（外部エンティティ、プロセス、データストア、データフロー）。
2. **信頼境界**（Trust Boundary：信頼レベルが変わる場所）を引きます。**脅威は信頼境界を越えるところに集中します**。
3. 各要素に STRIDE を当てはめて、脅威を洗い出します。
4. 脅威ごとに対策を決めます（低減、回避、移転、受容）。

その他の手法：**PASTA**（リスク中心の7段階）、**LINDDUN**（プライバシーの脅威）、**攻撃ツリー**（攻撃の目標を根にして、手段を枝分かれさせる）。

## セキュアコーディング

### 入力の扱いの原則

1. **信頼境界を越えるすべての入力を検証する**：外部からの入力だけでなく、DB や他のサービスから来るデータも。
2. **許可リスト（ホワイトリスト）で検証する**：「危険な文字を除く」ではなく、「期待する形式だけを受け入れる」。
3. **正規化してから検証する**：`%2e%2e%2f`（URL エンコードされた `../`）や Unicode の正規化で、検証をすり抜けられないように。
4. **出力するときは、出力先に合わせてエスケープする**（[XSS](web.md#クロスサイトスクリプティングxss)）。
5. **クライアント側の検証はセキュリティ対策にならない**：使いやすさのためのもので、サーバー側で必ず検証します。

### エラー処理

- 利用者に見せるエラーは一般的な内容にし、詳細（スタックトレース、SQL 文）はログにだけ出します。
- **ログインの失敗時は「ID またはパスワードが違います」とする**：「パスワードが違います」と出すと、ID が存在することがわかります（アカウントの列挙）。ただし、登録画面やパスワードリセット画面でも列挙できてしまうことがあるので、全体で一貫させます。
- 例外が起きたときは、**安全側（拒否）**に倒します。

### C/C++ のメモリ安全性の問題

SC では、C 言語のコードを読んで脆弱性を見つける問題が出ることがあります。

#### バッファオーバーフロー

```c
void greet(const char *name) {
    char buf[16];
    strcpy(buf, name);   // 長さをチェックしていない!
    printf("Hello, %s\n", buf);
}
```

`name` が16バイトを超えると、スタック上の `buf` の後ろにある**リターンアドレス**を上書きできます。攻撃者はリターンアドレスを、自分が送り込んだコード（シェルコード）や、既存のコードの断片（ROP ガジェット）を指すように書き換えて、任意のコードを実行させます。

```mermaid
flowchart TB
    subgraph Stack["スタック（上位アドレスが下）"]
        direction TB
        B["buf[16]  ← 書き込みはここから下へ進む"]
        SFP["保存されたフレームポインタ"]
        RET["リターンアドレス ← 上書きされると制御を奪われる"]
        ARG["引数 name"]
    end
    B --> SFP --> RET --> ARG
```

| 対策 | 仕組み |
|---|---|
| 境界チェックのある関数 | `strcpy` → `strncpy` / `strlcpy` / `snprintf`、`gets` は使用禁止 |
| **スタックカナリア**（SSP） | リターンアドレスの手前にランダムな値を置き、関数から戻る前に変化していないか確認する |
| **DEP / NX ビット** | スタックやヒープのメモリを実行不可にする |
| **ASLR** | スタック、ヒープ、ライブラリの配置アドレスをランダムにする |
| CFI（制御フローの完全性） | 間接ジャンプの飛び先を正規のものに限定する |
| **メモリ安全な言語** | Rust、Go、Java、C# など。CISA や NSA も移行を推奨している |

#### その他のメモリの問題

- **整数オーバーフロー**：`size * count` が桁あふれして小さな値になり、確保するバッファが足りなくなる。
- **書式文字列攻撃**：`printf(user_input)` のように、利用者の入力を書式文字列として使うと、`%x` でメモリを読み出し、`%n` で書き込めてしまう。`printf("%s", user_input)` とする。
- **Use-After-Free**：解放したメモリを使ってしまう。ブラウザの脆弱性で多い。
- **NULL ポインタ参照**、**二重解放**

### Java のセキュアコーディング

Java/Spring で開発する人向けに、よくある落とし穴をまとめます。

| 問題 | 危険なコード | 安全な方法 |
|---|---|---|
| SQL インジェクション | `"... WHERE id = '" + id + "'"`、JPQL の文字列連結 | `PreparedStatement`、JPA の名前付きパラメータ、Spring Data のメソッドクエリ |
| 安全でないデシリアライズ | `ObjectInputStream.readObject()` に外部からのデータ | 使わない。JSON（Jackson）を使い、**Polymorphic Typing（`enableDefaultTyping`）を無効**にする |
| XXE | `DocumentBuilderFactory` の既定の設定 | `setFeature("http://apache.org/xml/features/disallow-doctype-decl", true)` |
| 弱い乱数 | `new Random()` でトークンを作る | `SecureRandom` |
| パストラバーサル | `new File(baseDir, userInput)` | `Path.normalize()` した後に `startsWith(baseDir)` を確認 |
| 式言語インジェクション | SpEL に利用者の入力を渡す | 利用者の入力を式として評価しない |
| Mass Assignment | `@ModelAttribute` でエンティティに直接バインド | DTO を使う。`@InitBinder` で許可するフィールドを指定する |

!!! example "Spring Security のデフォルトに頼れるところ・頼れないところ"
    Spring Security は、CSRF トークン、セッション固定の対策（ログイン時にセッション ID を変える）、セキュリティヘッダー（`X-Content-Type-Options`、`X-Frame-Options`、`Cache-Control`）を**既定で有効**にしています。一方、**認可の判断（このユーザーがこの注文を見てよいか）は自分で書く必要があります**。`@PreAuthorize("@orderSecurity.isOwner(#orderId)")` のように、オブジェクト単位の認可を書き忘れないようにしましょう。

## セキュリティテスト

| 手法 | タイミング | 内容 | 長所 | 短所 |
|---|---|---|---|---|
| **SAST**（静的解析） | 実装中・CI | ソースコードを解析して、危険なパターンを見つける | 早い段階で見つかる。行番号がわかる | 誤検知が多い。実行時の設定の問題は見つからない |
| **DAST**（動的解析） | テスト環境 | 動いているアプリに攻撃のリクエストを送る | 実際に悪用できる脆弱性が見つかる | 遅い。コードのどこが原因かわからない |
| **IAST** | テスト環境 | アプリの内部にエージェントを入れ、テスト中の動きを観察する | 精度が高い | 言語や環境の制約 |
| **SCA**（ソフトウェア構成分析） | CI | 依存ライブラリの既知の脆弱性とライセンスを調べる | 簡単に導入できる | 未知の脆弱性は見つからない |
| **ファジング** | テスト | 異常なデータや、ランダムなデータを大量に入力して、異常終了を探す | 未知の脆弱性が見つかる | 結果の分析に手間がかかる |
| **ペネトレーションテスト** | リリース前・定期 | 専門家が、攻撃者の視点で侵入を試みる | 複数の弱点を組み合わせた攻撃がわかる | 費用がかかる。その時点の結果でしかない |
| **ソースコードレビュー** | 実装中 | 人がコードを読む | ロジックの欠陥が見つかる | 人に依存する |

**脆弱性診断とペネトレーションテストの違い**：脆弱性診断は「網羅的に脆弱性を洗い出す」のが目的で、ペネトレーションテストは「特定の目的（例：顧客 DB の情報を盗めるか）を達成できるかを試す」のが目的です。**レッドチーム演習**は、さらに組織の検知と対応の能力まで含めて評価します。

## ソフトウェアサプライチェーンセキュリティ

### SBOM（ソフトウェア部品表）

ソフトウェアに含まれるコンポーネント（ライブラリ、バージョン、ライセンス、依存関係）の一覧です。

- 形式：**SPDX**（Linux Foundation、ISO/IEC 5962）、**CycloneDX**（OWASP）
- 目的：新しい脆弱性（Log4Shell のような）が公開されたときに、**影響を受けるシステムをすぐに特定する**こと。
- 日本では経済産業省が「ソフトウェア管理に向けたSBOM（Software Bill of Materials）の導入に関する手引」を公開しています。
- AWS では、**Amazon Inspector** で SBOM を出力できます（CycloneDX、SPDX）。

### SLSA（Supply-chain Levels for Software Artifacts）

ビルドの過程の完全性を段階的に高めるためのフレームワークです。**来歴（Provenance）**、つまり「このバイナリは、どのソースから、どのビルド環境で、どう作られたか」を検証可能な形で記録します。

### その他の対策

- **依存関係の固定**：ロックファイル（`package-lock.json`、`poetry.lock`）、ハッシュ値の検証
- **プライベートリポジトリの優先**：依存関係の混乱への対策（AWS では **CodeArtifact** のアップストリーム設定）
- **成果物への署名**：**Sigstore / cosign** でコンテナイメージに署名し、デプロイ時に検証する。AWS では **AWS Signer**。
- **CI/CD の保護**：パイプラインの認証情報を短命にする（GitHub Actions から AWS へは、**OIDC でロールを引き受ける**。長期のアクセスキーを保存しない）、サードパーティの Action をコミットハッシュで固定する
- **シークレットスキャン**：`git-secrets`、`gitleaks`、GitHub の Secret Scanning と Push Protection

### IaC のセキュリティ

Terraform や CloudFormation のコードを、デプロイの前に検査します。

- ツール：**Checkov**、**tfsec / Trivy**、**cfn-nag**、**cfn-guard**（AWS）
- 例：「S3 バケットの暗号化が無効」「セキュリティグループが 0.0.0.0/0 の 22 番を許可」をデプロイの前に止める。
- デプロイ後のドリフト（手作業での変更）は、**AWS Config** で検知します。

## 理解度チェック

??? question "Q1. SAST を CI に組み込んだら、警告が数百件出て、開発者が誰も見なくなった。どう改善する？"
    (1) まず重大度の高いルールだけを有効にして、少しずつ増やす。(2) 既存のコードの警告はベースラインとして記録し、**新しく追加されたコードの警告だけ**でビルドを止める。(3) 誤検知はルールを調整するか、抑制の理由を記録して管理する。(4) 開発者が修正方法を理解できるよう、警告に修正例のリンクを付ける。ツールを入れるだけでなく、運用まで設計することが大切です。

??? question "Q2. Log4Shell の公開時、「自社のどのシステムが影響を受けるか」を特定するのに数週間かかった。何があれば早かったか？"
    **SBOM** です。全システムの SBOM を一元的に管理していれば、`log4j-core` の該当バージョンを含むシステムを検索するだけで、すぐに特定できました。直接の依存だけでなく、**推移的な依存**や、コンテナイメージの中のライブラリも含めて管理することが重要です。

??? question "Q3. STRIDE で「API Gateway → Lambda」のデータフローを分析した。考えられる脅威を2つ挙げて。"
    例：(1) **Spoofing**：Lambda の関数 URL が公開されていて、API Gateway の認証を経由せずに直接呼ばれる。→ 関数 URL を無効にし、リソースベースポリシーで API Gateway からの呼び出しだけを許可する。(2) **Tampering / Elevation of Privilege**：リクエストの本文に含まれるユーザー ID を信用して、他人のデータを操作される。→ ユーザー ID はリクエストの本文からではなく、オーソライザーが検証したトークンのクレームから取る。

## 参考文献・リンク

- 書籍：『脅威モデリング セキュアなシステムの設計と実装』（Adam Shostack 著、翔泳社）：脅威モデリングの決定版です。
- 書籍：『セキュア・バイ・デザイン』（Dan Bergh Johnsson ほか著、マイナビ出版）：ドメイン駆動設計とセキュリティの組み合わせ。Java のコード例が豊富です。
- 書籍：『Hacking: 美しき策謀 第2版』（Jon Erickson、オライリー・ジャパン）：バッファオーバーフローや書式文字列攻撃を、C とアセンブリで基礎から理解できます。
- 書籍：『ふつうのLinuxプログラミング』『[試して理解]Linuxのしくみ』：OS のメモリ管理を理解すると、メモリ破壊の脆弱性がわかりやすくなります。
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) / [OWASP SAMM](https://owaspsamm.org/)（ソフトウェアセキュリティの成熟度モデル）
- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)：無料の脅威モデリングツールです。
- [Microsoft Threat Modeling Tool](https://learn.microsoft.com/azure/security/develop/threat-modeling-tool)
- [NIST SP 800-218 Secure Software Development Framework（SSDF）](https://csrc.nist.gov/pubs/sp/800/218/final)
- [SLSA](https://slsa.dev/) / [Sigstore](https://www.sigstore.dev/) / [OpenSSF Scorecard](https://securityscorecards.dev/)
- [経済産業省 ソフトウェア管理に向けたSBOMの導入に関する手引](https://www.meti.go.jp/policy/netsecurity/sbom.html)（2024年に ver2.0）
- [JPCERT/CC Java セキュアコーディングスタンダード CERT/Oracle 版](https://www.jpcert.or.jp/java-rules/)：Java の安全なコーディングのルール集です。
- [SEI CERT Coding Standards](https://cmu-sei.github.io/secure-coding-standards/)：C/C++/Java の安全なコーディングのルール集の原典。
- [AWS Well-Architected：DevSecOps ガイダンス](https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/devops-guidance.html)
- [GitHub Docs: Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)：GitHub Actions から長期のキーなしで AWS にデプロイする方法です。
