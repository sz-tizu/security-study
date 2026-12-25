# インフラストラクチャ保護

<span class="tag-aws">AWS ドメイン3（18%）</span>

ネットワークの境界（エッジ）、VPC の中、コンピューティング（EC2、コンテナ、Lambda）のそれぞれの層で、どう守るかを扱います。

## 多層防御の全体像

```mermaid
flowchart LR
    U((利用者 /<br/>攻撃者)) --> EDGE
    subgraph EDGE["エッジ"]
        R53[Route 53<br/>DNS Firewall は VPC 内向け]
        CF[CloudFront]
        SHD[Shield]
        WAF1[WAF]
    end
    EDGE --> VPCB
    subgraph VPCB["VPC"]
        IGW[IGW] --> NFW[Network Firewall<br/>検査用サブネット]
        NFW --> ALB[ALB + WAF]
        ALB --> APP[アプリ層<br/>プライベートサブネット<br/>SG]
        APP --> DB[(DB 層<br/>SG: アプリ層の SG からのみ)]
        APP --> VPCE[VPC エンドポイント<br/>S3 / KMS / SSM]
        NACL[[ネットワーク ACL<br/>サブネットの境界]]
    end
    subgraph HOST["ホスト"]
        IMDS[IMDSv2]
        SSMM[SSM Session Manager<br/>SSH 不要]
        INSP[Inspector / Patch Manager]
    end
    APP -.- HOST
```

## VPC の基本設計

- **パブリックサブネット**：IGW へのルートがある。ALB、NAT ゲートウェイ、（必要なら）踏み台を置く。
- **プライベートサブネット**：IGW へのルートがない。アプリ、DB を置く。外への通信は NAT ゲートウェイ経由。
- **分離されたサブネット**：外への出口がまったくない。DB や機密データの処理。AWS のサービスへは **VPC エンドポイント**経由で。
- **複数の AZ** に分散して、可用性を確保します。

## セキュリティグループとネットワーク ACL

| | セキュリティグループ（SG） | ネットワーク ACL |
|---|---|---|
| 適用先 | **ENI**（インスタンスなど） | **サブネット** |
| 状態 | **ステートフル**（戻りの通信は自動で許可） | **ステートレス**（戻りの通信も明示的に許可が必要） |
| ルール | **許可のみ** | **許可と拒否** |
| 評価 | すべてのルールを評価（どれかに一致すれば許可） | **番号の小さい順に評価し、最初に一致したルールで決定** |
| 既定 | インバウンドはすべて拒否、アウトバウンドはすべて許可 | 既定の NACL はすべて許可。カスタムの NACL はすべて拒否 |
| 参照 | **他の SG を送信元として指定できる** | CIDR のみ |

!!! tip "使い分け"
    - 基本の制御は **SG** で行います。「DB の SG は、アプリの SG からの 5432 番だけを許可する」のように、**SG を参照**すると、IP アドレスが変わっても設定を変えなくて済みます。
    - **特定の IP アドレスを拒否したい**とき（攻撃元の IP をブロックする）は、SG では拒否ルールを書けないので、**ネットワーク ACL**（または WAF、Network Firewall）を使います。試験の定番です。
    - ネットワーク ACL では、戻りの通信のために**エフェメラルポート（1024-65535）**の許可を忘れないようにします。

## AWS Network Firewall

VPC のための、マネージドな**ステートフル・インラインのファイアウォールと IPS** です。

| ルールグループ | 内容 |
|---|---|
| **ステートレス** | 5タプル（送信元・宛先の IP とポート、プロトコル）で、パケット単位で評価。高速。「ステートフルエンジンに渡す」「通す」「落とす」を決める |
| **ステートフル** | 接続の状態を見る。**Suricata 互換の IPS ルール**、**ドメインリスト**（SNI や HTTP の Host ヘッダーで `.example.com` への通信を許可・拒否）、5タプルのルール |

- **TLS インスペクション**：ACM の証明書を使って、TLS の通信を復号して中身を検査できます。
- **マネージドな脅威シグネチャ**：AWS が管理するルールグループ（マルウェアのドメイン、ボットネットの C2 など）。
- **アウトバウンドのドメインフィルタリング**（エグレスフィルタリング）は、典型的な使い方です。「プライベートサブネットのインスタンスは、`.amazonaws.com` と、許可したパッケージリポジトリにだけ通信できる」のように、データの持ち出しや C2 通信を防ぎます。

### 配置のパターン

```mermaid
flowchart TB
    subgraph DIST["分散型: VPC ごとに配置"]
        I1[IGW] --> F1[Firewall エンドポイント] --> W1[ワークロード]
    end
    subgraph CENT["集中型: 検査用 VPC に集約"]
        V1[VPC A] --> TGW[Transit Gateway]
        V2[VPC B] --> TGW
        TGW --> INSP["検査用 VPC<br/>Network Firewall"]
        INSP --> EG["出口用 VPC<br/>NAT GW → IGW"]
    end
```

**集中型**は、Transit Gateway を使って、VPC 間の通信（East-West）とインターネットへの通信（North-South）を、1か所の検査用 VPC で検査します。管理しやすい一方、Transit Gateway のデータ処理料金がかかります。

**Gateway Load Balancer（GWLB）**：**サードパーティの仮想アプライアンス**（Palo Alto、Fortinet などのファイアウォール）を、透過的に通信経路に挟み、スケールさせるための仕組みです。GENEVE プロトコルでパケットをそのまま転送します。「既存の他社製ファイアウォールを AWS でも使いたい」という問題の答えです。

## Route 53 Resolver DNS Firewall

VPC の中からの **DNS クエリ**をフィルタリングします。

- 悪性ドメイン（AWS のマネージドなドメインリスト：マルウェア、ボットネット、**DNS トンネリングや DGA（ドメイン生成アルゴリズム）のドメイン**など）への名前解決をブロックします。
- 許可リスト方式で、決めたドメイン以外の名前解決をすべて拒否することもできます。
- **Network Firewall のドメインリストとの違い**：DNS Firewall は名前解決の段階で止め、Network Firewall は実際の通信（SNI / Host）の段階で止めます。IP アドレスを直接指定した通信は DNS Firewall では止められません。両方を組み合わせるのが多層防御です。

## AWS WAF

[Web の章の WAF](../fundamentals/web.md#waf-の役割と限界) で概要を説明しました。ここでは AWS 固有の設計のポイントです。

| 要素 | 内容 |
|---|---|
| **Web ACL** | ルールの集まり。CloudFront、ALB、API Gateway（REST）、AppSync、Cognito ユーザープール、App Runner、Verified Access、Amplify に関連付ける |
| **ルール** | 一致の条件（IP セット、地域、文字列、正規表現、SQLi、XSS、サイズ、ラベル）と、アクション（Allow、Block、Count、**CAPTCHA**、**Challenge**） |
| **マネージドルールグループ** | AWS や AWS Marketplace の販売者が管理するルール |
| **レートベースルール** | IP（や、ヘッダー、Cookie などのキーの組み合わせ）ごとのリクエスト数で制限する |
| **WCU**（Web ACL Capacity Units） | ルールの複雑さの単位。Web ACL ごとに上限がある |
| **ラベル** | ルールが一致したときにラベルを付け、後のルールでそのラベルを条件に使う |
| **カスタムレスポンス** | ブロックしたときに返すステータスコードや本文 |

| 主なマネージドルール | 内容 |
|---|---|
| Core rule set（CRS） | OWASP Top 10 の一般的な攻撃 |
| Known bad inputs | Log4Shell など、既知の悪い入力 |
| SQL database / Linux / Windows / PHP | 特定の環境向けの攻撃 |
| Amazon IP reputation list / Anonymous IP list | 悪性の IP、VPN、Tor、ホスティング事業者の IP |
| **Bot Control** | ボットの検知（Common / Targeted） |
| **Account Takeover Prevention（ATP）** | ログインページへのクレデンシャルスタッフィング |
| **Account Creation Fraud Prevention（ACFP）** | 偽のアカウントの大量作成 |

## AWS Shield と DDoS 対策

| | Shield Standard | Shield Advanced |
|---|---|---|
| 料金 | **無料**（全利用者に自動適用） | 月額 3,000 USD〜（組織で1つの契約）＋ データ転送料 |
| 保護 | L3/L4 の一般的な攻撃（SYN フラッド、UDP リフレクションなど） | ＋ **L7 の DDoS の自動緩和**（WAF のルールを自動で作成） |
| 対象 | すべて | CloudFront、Route 53、Global Accelerator、ELB、**EC2 の Elastic IP** |
| 支援 | なし | **SRT（Shield Response Team）**による 24時間の支援、プロアクティブなエンゲージメント |
| 費用の保護 | なし | **DDoS によるスケーリングの費用の補償**（クレジット） |
| 可視化 | なし | 攻撃の詳細なレポート、CloudWatch メトリクス |
| WAF | 別料金 | Shield Advanced で保護しているリソースの **WAF の料金が含まれる** |

### DDoS に強いアーキテクチャ

1. **エッジで受ける**：CloudFront、Route 53、Global Accelerator は、AWS の巨大なエッジのネットワークで攻撃を吸収します。
2. **攻撃対象の面を減らす**：オリジン（ALB、EC2）を直接インターネットに公開しない。CloudFront からの通信だけを受け付ける（ALB の SG で **CloudFront のマネージドプレフィックスリスト**を許可し、さらにカスタムヘッダーで確認する。または **CloudFront の VPC オリジン**を使う）。
3. **スケールする**：Auto Scaling、サーバーレス。
4. **L7 を守る**：WAF のレートベースルール、Bot Control。

## CloudFront のセキュリティ機能

| 機能 | 内容 |
|---|---|
| **OAC（オリジンアクセスコントロール）** | S3 バケットを CloudFront 経由でだけ読めるようにする。バケットポリシーで、CloudFront のサービスプリンシパルと `aws:SourceArn`（ディストリビューションの ARN）を条件に許可する。旧方式の OAI より推奨。**SSE-KMS の暗号化にも対応** |
| **署名付き URL / 署名付き Cookie** | 有料コンテンツなど、**限られた利用者にだけ**配信する。署名付き URL は1つのファイル、署名付き Cookie は複数のファイル。鍵は**信頼されたキーグループ**で管理 |
| **地理的制限** | 国単位で配信を許可・拒否する |
| **フィールドレベル暗号化** | フォームの特定の項目（クレジットカード番号など）を、エッジで公開鍵で暗号化し、オリジンの特定のアプリだけが復号できるようにする |
| **レスポンスヘッダーポリシー** | HSTS、CSP、X-Frame-Options などのセキュリティヘッダーを付ける |
| **ビューワープロトコルポリシー** | HTTP を HTTPS にリダイレクトする、HTTPS だけにする |
| **セキュリティポリシー** | 利用者との間の TLS の最低バージョンと暗号スイート |
| **オリジンとの通信** | オリジンへの接続も HTTPS にする |

!!! tip "S3 の署名付き URL と CloudFront の署名付き URL の違い"
    **S3 の署名付き URL**は、URL を作った IAM のプリンシパルの権限で、S3 のオブジェクトに一時的にアクセスさせるものです（最大7日間。作成者の認証情報の有効期限に依存）。**CloudFront の署名付き URL** は、CloudFront のキーで署名し、有効期限、送信元の IP の範囲などを細かく指定でき、キャッシュも効きます。大量の利用者への配信には CloudFront を使います。

## VPC エンドポイントと PrivateLink

プライベートサブネットから AWS のサービスに、**インターネットを経由せずに**アクセスするための仕組みです。

| 種類 | 対応サービス | 仕組み | 料金 |
|---|---|---|---|
| **ゲートウェイエンドポイント** | **S3 と DynamoDB だけ** | ルートテーブルにルート（プレフィックスリスト）を追加 | **無料** |
| **インターフェイスエンドポイント**（PrivateLink） | ほとんどのサービス（KMS、SSM、STS、Secrets Manager、S3 も可） | サブネットに **ENI** を作り、プライベート IP でアクセス。SG で制御できる。プライベート DNS | 有料（時間 + データ量） |

!!! tip "オンプレミスから S3 にプライベートに接続するには"
    ゲートウェイエンドポイントは、VPC の**ルートテーブル**でしか使えないので、**Direct Connect や VPN の先のオンプレミスからは使えません**。オンプレミスからプライベートに S3 にアクセスするには、**S3 のインターフェイスエンドポイント**を使います。

### エンドポイントポリシー

VPC エンドポイントには、**そのエンドポイントを通して何ができるか**を制限するポリシー（リソースベースポリシーの一種）を付けられます。

```json
{
  "Statement": [{
    "Sid": "OnlyOrgBuckets",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": "*",
    "Condition": {"StringEquals": {"aws:ResourceOrgID": "o-exampleorg"}}
  }]
}
```

これで、VPC の中から**組織の外のバケット**（攻撃者のバケット）にデータをアップロードすることを防げます（データ境界）。

逆に、バケットポリシーで `aws:SourceVpce` を条件にすると、**特定の VPC エンドポイントを経由したアクセスだけ**を許可できます。

### PrivateLink で自分のサービスを公開する

**エンドポイントサービス**を作ると、自分の VPC の中のサービス（NLB や GWLB の後ろ）を、**他の VPC やアカウントにプライベートに**提供できます。VPC ピアリングと違って、**CIDR が重なっていても使え**、公開するのはサービスだけ（VPC 全体ではない）なので、攻撃対象の面が小さくなります。

## AWS Verified Access

**VPN を使わずに**、社内のアプリケーションへのアクセスを、**ゼロトラスト**の原則で制御するサービスです。

- アクセスのたびに、**ID**（IAM Identity Center や OIDC の IdP）と**デバイスの状態**（CrowdStrike、Jamf、JumpCloud などの信頼プロバイダー）を確認します。
- ポリシーは **Cedar** で書きます。
- HTTP(S) のアプリに加えて、TCP（SSH、RDP、DB）にも対応しています。
- WAF と統合できます。

```
permit(principal, action, resource)
when {
  context.idc.groups has "<engineering-group-id>" &&
  context.jamf.risk == "LOW"
};
```

## AWS Firewall Manager

**Organizations 全体**に、セキュリティのルールを一元的に適用・管理するサービスです。

- 管理できるもの：**AWS WAF**、**Shield Advanced**、**セキュリティグループ**（共通の SG の適用、過度に許可的な SG の監査）、**Network Firewall**、**Route 53 Resolver DNS Firewall**、ネットワーク ACL、サードパーティのファイアウォール
- **新しいアカウントやリソースにも自動で適用**されます。
- 前提条件：**Organizations**、Firewall Manager の管理者アカウントの指定、**AWS Config** の有効化

!!! tip "試験でのキーワード"
    「組織のすべてのアカウントの ALB に、共通の WAF ルールを適用し、新しいアカウントにも自動で適用したい」→ **Firewall Manager**。

## ネットワークの分析ツール

| ツール | 内容 |
|---|---|
| **Reachability Analyzer** | 2つのリソースの間の経路を分析し、**届くか、届かないなら何が原因か**（どの SG、NACL、ルートテーブルか）を示す。実際にパケットは送らない |
| **Network Access Analyzer** | 「インターネットから DB に届く経路はないか」「本番の VPC から開発の VPC に届く経路はないか」のように、**意図しないネットワークアクセス**を見つける |

## ハイブリッド接続の暗号化

| 接続 | 暗号化 |
|---|---|
| **Site-to-Site VPN** | IPsec で暗号化 |
| **Direct Connect** | **既定では暗号化されない**（専用線だが、暗号化はされていない） |
| Direct Connect + VPN | Direct Connect の上で IPsec VPN を張る（パブリック VIF か、トランジット VIF 経由）。L3 の暗号化 |
| **Direct Connect + MACsec** | **L2 の暗号化**（IEEE 802.1AE）。10 Gbps / 100 Gbps / 400 Gbps の専用接続で使える。高速で、ラインレートを保てる |
| Client VPN | OpenVPN ベースのリモートアクセス VPN。証明書、AD、SAML で認証 |

## EC2 の保護

### IMDSv2

[SSRF の説明](../fundamentals/web.md#ssrfサーバーサイドリクエストフォージェリ)を参照してください。

- **IMDSv2 を必須にする**（`HttpTokens = required`）
- アカウントの既定値として IMDSv2 必須を設定できます。
- AMI 自体に「IMDSv2 必須」を設定できます。
- SCP や IAM ポリシーで、`ec2:MetadataHttpTokens` の条件を使って、IMDSv1 のインスタンスの起動を禁止できます。
- **ホップ数の制限**（`HttpPutResponseHopLimit`）：コンテナからアクセスさせたくない場合は 1、必要な場合は 2。
- **宣言型ポリシー**（Organizations、2024年〜）で、組織全体の EC2 の IMDS の設定や、AMI の公開の禁止、スナップショットの公開アクセスのブロックなどを宣言的に強制できます。

### SSH を使わない運用：Systems Manager

| 機能 | 内容 |
|---|---|
| **Session Manager** | **インバウンドのポートを開けずに**、ブラウザや CLI からシェルにアクセスする。SSM エージェントが外向きに HTTPS で接続する。**セッションのログを S3 や CloudWatch Logs に保存**、KMS で暗号化、IAM で誰がどのインスタンスに入れるかを制御、ポートフォワーディング |
| **Run Command** | 複数のインスタンスで、コマンドを一斉に実行する |
| **Patch Manager** | パッチのベースラインと、メンテナンスウィンドウでの自動適用 |
| **State Manager** | 構成を望ましい状態に保つ |
| **Inventory** | インストールされたソフトウェアの一覧 |
| **Parameter Store** | 設定値と、SecureString（KMS で暗号化）での秘密情報 |
| **Automation** | ランブックの実行 |

!!! tip "踏み台サーバーをなくす"
    「プライベートサブネットのインスタンスに、SSH のポートを開けずに、操作のログを残して安全にアクセスしたい」→ **Session Manager**。インスタンスに SSM エージェントと、`AmazonSSMManagedInstanceCore` を含むロール、SSM のエンドポイント（インターネット経由か、VPC エンドポイントの `ssm`、`ssmmessages`、`ec2messages`）への到達性が必要です。

**EC2 Instance Connect**：IAM で認証して、一時的な SSH 公開鍵（60秒有効）をインスタンスに送り込んで SSH する方法です。**EC2 Instance Connect Endpoint** を使えば、パブリック IP のないプライベートなインスタンスにも、踏み台なしで SSH や RDP ができます。

### ゴールデン AMI と EC2 Image Builder

- **EC2 Image Builder**：OS のパッチの適用、セキュリティの設定（CIS の堅牢化）、テスト、**Inspector によるスキャン**、配布を自動化したパイプラインで、堅牢化された AMI（ゴールデン AMI）を作ります。
- 古い AMI を使えないようにする仕組み（AMI の非推奨化、**許可された AMI** の設定）と組み合わせます。

## コンテナのセキュリティ

| 観点 | 対策 |
|---|---|
| **イメージ** | ECR の**拡張スキャン**（Inspector）、イメージの**署名**（AWS Signer / Notation、cosign）と、デプロイ時の検証、最小限のベースイメージ（distroless）、**イメージタグの不変性**（ECR のタグのイミュータビリティ） |
| **実行時** | GuardDuty **Runtime Monitoring**、root で動かさない、読み取り専用のファイルシステム、特権コンテナの禁止 |
| **ID** | タスクロール（ECS）、**Pod Identity / IRSA**（EKS）。ノードのロールに権限を付けない |
| **秘密情報** | 環境変数に直接書かず、**Secrets Manager** や Parameter Store から注入する（ECS のタスク定義の `secrets`、EKS の Secrets Store CSI Driver） |
| **ネットワーク** | ECS の awsvpc モード（タスクごとの SG）、EKS の **Security Groups for Pods**、Kubernetes の**ネットワークポリシー**（VPC CNI がネイティブに対応） |
| **EKS のコントロールプレーン** | API サーバーのエンドポイントをプライベートにする（または、パブリックのアクセス元の CIDR を制限する）、**Kubernetes Secrets のエンベロープ暗号化（KMS）**、監査ログの有効化、**EKS アクセスエントリ**、Pod Security Standards（restricted） |

## Lambda とサーバーレスのセキュリティ

- **実行ロール**は関数ごとに、最小権限で。
- **リソースベースポリシー**で、誰が関数を呼び出せるかを制御する（`aws:SourceArn` で混乱した代理を防ぐ）。
- **関数 URL**を使う場合は、認証タイプを `AWS_IAM` にするか、公開する理由を明確にする。
- 環境変数の秘密情報は、Secrets Manager から取得する（**Parameters and Secrets Lambda Extension** でキャッシュできる）。
- VPC の中のリソースにアクセスする場合は、VPC に接続する。
- **コード署名**（AWS Signer）で、署名されたコードだけをデプロイできるようにする。

### API Gateway の認可

| 方式 | 用途 |
|---|---|
| **IAM 認可**（SigV4） | AWS の中のサービスや、IAM の認証情報を持つクライアント |
| **Cognito ユーザープールオーソライザー** | Cognito でログインした利用者 |
| **Lambda オーソライザー** | 独自のトークン（外部の IdP の JWT など）や、複雑なロジック |
| **JWT オーソライザー**（HTTP API） | OIDC / OAuth 2.0 の JWT |
| **リソースポリシー** | 送信元の IP、VPC、アカウントで制限する。**プライベート API**（VPC エンドポイント経由のみ）に必須 |
| **mTLS** | クライアント証明書で認証する |
| **使用量プランと API キー** | スロットリングとクォータ。**API キーは認証の手段ではない**（識別とレート制限のためのもの） |

## 理解度チェック

??? question "Q1. 攻撃元の IP アドレス（203.0.113.50）からの通信を、すぐに遮断したい。SG で拒否ルールを書こうとしたができない。どうする？"
    SG は許可ルールしか書けません。サブネットの**ネットワーク ACL** に、番号の小さい拒否ルールを追加します。Web アプリなら、**WAF の IP セット**で拒否するのも有効です（CloudFront や ALB の前で止められる）。組織全体に適用したいなら、Firewall Manager で管理します。

??? question "Q2. CloudFront 経由でだけ S3 のコンテンツを配信したい。オブジェクトは SSE-KMS で暗号化されている。どう設定する？"
    **OAC**（オリジンアクセスコントロール）を作ってディストリビューションに設定し、S3 のバケットポリシーで `cloudfront.amazonaws.com` のサービスプリンシパルに `s3:GetObject` を、`aws:SourceArn` がそのディストリビューションの ARN の場合だけ許可します。さらに、**KMS のキーポリシー**で、同じサービスプリンシパルと `aws:SourceArn` の条件で `kms:Decrypt` を許可します。ブロックパブリックアクセスは有効のままで構いません。

??? question "Q3. プライベートサブネットの EC2 から、インターネット上の特定のパッケージリポジトリ（repo.example.com）にだけアクセスを許可し、他のドメインへの通信はすべて拒否したい。"
    **AWS Network Firewall** のステートフルルールで、**ドメインリスト**（許可リスト）に `repo.example.com` と、必要な AWS のドメインを入れ、それ以外を拒否します。ルートテーブルで、NAT ゲートウェイへの通信が Network Firewall のエンドポイントを経由するように設定します。DNS の段階でも制限したいなら、Route 53 Resolver DNS Firewall を組み合わせます。

## 参考文献・リンク

- [Amazon VPC User Guide – Security](https://docs.aws.amazon.com/vpc/latest/userguide/security.html)
- [AWS Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) / [Deployment models for AWS Network Firewall（ブログ）](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall/)
- [AWS WAF, Firewall Manager, and Shield Advanced Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Best Practices for DDoS Resiliency（ホワイトペーパー）](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/welcome.html)：DDoS 対策のアーキテクチャの一次情報です。
- [Restricting access to an Amazon S3 origin（OAC）](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS PrivateLink Guide](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [AWS Verified Access](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html)
- [Use IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Amazon EKS Best Practices Guide – Security](https://docs.aws.amazon.com/eks/latest/best-practices/security.html)：EKS を使っているなら、必読です。
- [Amazon ECS Best Practices – Security](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security.html)
- [Security Overview of AWS Lambda（ホワイトペーパー）](https://docs.aws.amazon.com/whitepapers/latest/security-overview-aws-lambda/security-overview-aws-lambda.html)
- [Building a Scalable and Secure Multi-VPC AWS Network Infrastructure（ホワイトペーパー）](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html)
