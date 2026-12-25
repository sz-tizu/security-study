# 認証・認可・ID 連携

<span class="tag-both">両方</span>

## 識別・認証・認可・監査

| 段階 | 問い | 例 |
|---|---|---|
| **識別**（Identification） | あなたは誰だと主張しているか | ユーザー ID を入力 |
| **認証**（Authentication, AuthN） | その主張は本当か | パスワード、指紋、証明書 |
| **認可**（Authorization, AuthZ） | その人に何をさせてよいか | ロール、ポリシー、ACL |
| **監査**（Accounting / Audit） | 何をしたか | ログ |

この4つは混同されやすいので注意しましょう。**OAuth 2.0 は認可の仕組みで、認証の仕組みではありません**。これは後で詳しく説明します。

## 認証の3要素と MFA

| 要素 | 例 | 主な弱点 |
|---|---|---|
| **知識**（Something you know） | パスワード、PIN、秘密の質問 | 推測、漏えい、使い回し、フィッシング |
| **所持**（Something you have） | スマートフォン、ハードウェアキー、IC カード | 紛失、盗難、SIM スワップ |
| **生体**（Something you are） | 指紋、顔、静脈 | **変更できない**、偽造、誤認識 |

**多要素認証（MFA）** は、**異なる種類**の要素を組み合わせます。パスワードと秘密の質問の組み合わせは、どちらも知識要素なので「二段階」ではあっても「二要素」ではありません。

### 生体認証の精度

- **FAR**（False Acceptance Rate：他人受入率）：他人を本人として受け入れてしまう割合。**セキュリティ**に関わります。
- **FRR**（False Rejection Rate：本人拒否率）：本人を拒否してしまう割合。**利便性**に関わります。
- 2つはトレードオフで、しきい値を厳しくすると FAR は下がり、FRR は上がります。両者が等しくなる点を **EER**（等価エラー率）と呼びます。

### MFA の強さは方式によって全然違う

```mermaid
flowchart LR
    W["弱い"] --- SMS["SMS OTP<br/>SIMスワップ・<br/>フィッシングに弱い"]
    SMS --- TOTP["TOTPアプリ<br/>フィッシングで<br/>リアルタイム中継される"]
    TOTP --- PUSH["プッシュ通知<br/>MFA疲労攻撃<br/>（番号照合で緩和）"]
    PUSH --- FIDO["FIDO2 / パスキー<br/>オリジンに紐づく<br/>フィッシング耐性あり"]
    FIDO --- S["強い"]
```

!!! danger "リアルタイムフィッシング（AitM）"
    攻撃者が本物のサイトとの間に**プロキシ**を立てます（Evilginx などのツールが有名です）。利用者が偽サイトに入力したパスワードと OTP を、攻撃者はそのまま本物のサイトに中継し、**ログイン後のセッション Cookie を盗みます**。OTP は「本物のサイトで入力されているか」を確認しないので、この攻撃を防げません。FIDO2 は、ブラウザが**オリジン（ドメイン）を署名対象に含める**ので、偽ドメインでは認証自体が成立しません。

!!! warning "MFA 疲労攻撃（MFA Fatigue / Push Bombing）"
    パスワードを入手した攻撃者が、プッシュ通知を何十回も送り付け、根負けした利用者が「承認」を押すのを待つ攻撃です。2022年の Uber 社の侵害で使われました。**番号照合**（ログイン画面に出た数字をアプリに入力させる）や、試行回数の制限で緩和します。

## パスワードの安全な保存

```mermaid
flowchart LR
    PW[パスワード] --> KDF
    SALT["ソルト<br/>（ユーザーごとにランダム）"] --> KDF
    KDF["鍵導出関数（遅い）<br/>Argon2id / scrypt /<br/>bcrypt / PBKDF2"] --> H[ハッシュ値]
    H --> DB[(DB: ソルト + ハッシュ値<br/>+ パラメータ)]
    PEPPER["ペッパー（任意）<br/>DBとは別の場所に保管"] -.-> KDF
```

| 手法 | 防げる攻撃 |
|---|---|
| **ソルト**（ユーザーごとのランダム値） | **レインボーテーブル**（事前計算した表）。同じパスワードの利用者が同じハッシュ値になるのも防ぐ |
| **ストレッチング**（わざと遅くする） | **総当たり・辞書攻撃**の速度を落とす |
| **メモリハード関数**（Argon2id、scrypt） | GPU や ASIC による並列化での高速化 |
| **ペッパー**（全体共通の秘密、DB とは別に保管） | DB だけが漏えいした場合の解析 |

OWASP は **Argon2id** を第一候補として推奨しています。

### パスワードへの攻撃

| 攻撃 | 内容 | 対策 |
|---|---|---|
| 総当たり攻撃 | すべての組み合わせを試す | アカウントロック、レート制限 |
| 辞書攻撃 | よく使われる単語を試す | 漏えいパスワードリストとの照合 |
| **リバースブルートフォース** | パスワードを固定して、ID を変えながら試す | **アカウントロックでは防げない**。IP単位のレート制限、異常検知 |
| **パスワードスプレー** | よく使われるパスワードを、多数のアカウントに少しずつ試す | ロックのしきい値を下回るように行われる。MFA、異常検知 |
| **パスワードリスト攻撃**（クレデンシャルスタッフィング） | 他のサイトから漏れた ID とパスワードの組を試す | MFA、漏えい済みパスワードの拒否、使い回しの禁止 |

### NIST SP 800-63B のパスワードポリシー

NIST SP 800-63B（2024年の Rev.4 ドラフトを経て2025年に最終版）では、従来の常識とは違う推奨がされています。

- **定期的な変更を強制しない**（漏えいの兆候があれば変更させる）
- 「大文字・数字・記号を必ず含める」といった**複雑さのルールを課さない**
- 最低の長さは 8 文字（MFA なしの単一要素なら 15 文字）、最大は少なくとも 64 文字まで許容する
- **漏えい済みのパスワードや、辞書の単語を拒否する**
- 秘密の質問を使わない
- ペーストを許可する（パスワードマネージャーを使えるように）

!!! tip "なぜ定期変更が良くないのか"
    変更を強制されると、利用者は `Password1!` → `Password2!` のように**予測可能な変え方**をします。セキュリティは上がらず、利用者の負担だけが増えます。日本でも総務省が2018年に、定期変更は不要という見解を示しています。

## FIDO2 / WebAuthn / パスキー

**FIDO2** は、公開鍵暗号を使ったパスワードレス認証の標準です。W3C の **WebAuthn**（ブラウザの API）と、FIDO Alliance の **CTAP**（認証器との通信プロトコル）からなります。

```mermaid
sequenceDiagram
    participant U as 利用者
    participant A as 認証器<br/>（スマホ・セキュリティキー）
    participant B as ブラウザ
    participant RP as Webサイト（RP）
    Note over A,RP: 登録時: 認証器がサイト専用の鍵ペアを生成し、公開鍵だけをRPに登録
    B->>RP: ログイン開始
    RP->>B: チャレンジ（ランダム値）
    B->>A: チャレンジ + オリジン（rpId）
    A->>U: 本人確認（指紋・顔・PIN）
    U->>A: OK
    A->>A: そのサイト用の秘密鍵で<br/>チャレンジ + オリジン に署名
    A->>B: 署名
    B->>RP: 署名
    RP->>RP: 登録済みの公開鍵で検証
    RP->>B: ログイン成功
```

なぜ安全なのか：

1. **サーバーに秘密が保存されない**：サーバーにあるのは公開鍵だけなので、漏えいしても悪用できません。
2. **フィッシング耐性**：署名の対象に**オリジン**が入るので、偽ドメインでは使えません。
3. **リプレイ耐性**：毎回違うチャレンジに署名します。
4. **生体情報はデバイスの外に出ない**：指紋は認証器のロックを解除するためだけに使われ、サーバーには送られません。

**パスキー**（Passkeys）は、FIDO の認証情報を、クラウド（iCloud キーチェーン、Google パスワードマネージャーなど）経由で複数のデバイスに**同期できるようにしたもの**です。端末を失くしても使い続けられます。一方で、同期しないハードウェアキー（YubiKey など）は「デバイスに縛られる」ので、より高い保証レベルが必要な場面で使われます。

## シングルサインオン（SSO）と ID 連携

### 方式の比較

| 方式 | 仕組み | 主な用途 |
|---|---|---|
| Cookie 共有型 | 同じドメイン配下で認証の Cookie を共有 | 古い社内システム |
| リバースプロキシ型 | プロキシで認証してから中継 | 古い社内システム |
| エージェント型 | 各サーバーのエージェントが認証サーバーと連携 | |
| **Kerberos** | チケットを使う | Windows ドメイン（Active Directory） |
| **SAML 2.0** | 署名付き XML のアサーション | 企業向け SaaS、AWS へのフェデレーション |
| **OpenID Connect** | OAuth 2.0 + ID トークン（JWT） | モダンな Web・モバイル |

### Kerberos

```mermaid
sequenceDiagram
    participant C as クライアント
    participant AS as 認証サーバー（AS）
    participant TGS as チケット発行サーバー（TGS）
    participant S as サービス
    Note over AS,TGS: AS と TGS を合わせて KDC（AD ではドメインコントローラー）
    C->>AS: 1. 認証要求（AS-REQ）
    AS->>C: 2. TGT（krbtgt の鍵で暗号化）+ セッション鍵
    C->>TGS: 3. TGT + 利用したいサービス名（TGS-REQ）
    TGS->>C: 4. サービスチケット（サービスの鍵で暗号化）
    C->>S: 5. サービスチケット（AP-REQ）
    S->>C: 6. アクセス許可
```

- パスワード自体はネットワークに流れません。
- タイムスタンプを使ってリプレイ攻撃を防ぐので、**時刻の同期が必須**です（デフォルトの許容誤差は5分）。

Active Directory への攻撃は、標的型攻撃で必ずと言っていいほど出てきます。

| 攻撃 | 内容 |
|---|---|
| **Pass-the-Hash** | NTLM 認証で、パスワードの代わりにハッシュ値そのものを使って認証する |
| **Pass-the-Ticket** | 盗んだ Kerberos チケットを使い回す |
| **Kerberoasting** | サービスアカウントのチケットを要求し、オフラインでパスワードを解析する |
| **Golden Ticket** | **krbtgt アカウントのハッシュ**を盗み、任意の TGT を偽造する。ドメイン全体を掌握される |
| **Silver Ticket** | サービスアカウントのハッシュで、特定サービスのチケットを偽造する |
| **DCSync** | ドメインコントローラーになりすまして、パスワードハッシュを複製させる |

!!! tip "Golden Ticket からの復旧"
    krbtgt のパスワードを**2回リセット**する必要があります。krbtgt は直前のパスワードも保持しているので、1回だけでは古い鍵で偽造したチケットがまだ使えてしまうからです。SC の記述問題で問われうる、実務的な知識です。

### SAML 2.0

```mermaid
sequenceDiagram
    participant U as ブラウザ
    participant SP as SP（サービス提供者）<br/>例: AWS, Salesforce
    participant IdP as IdP（ID提供者）<br/>例: Entra ID, Okta
    U->>SP: 1. アクセス
    SP->>U: 2. IdPへリダイレクト（AuthnRequest）
    U->>IdP: 3. AuthnRequest
    IdP->>U: 4. ログイン画面 → 認証
    IdP->>U: 5. 署名付きSAMLアサーション（自動POSTのフォーム）
    U->>SP: 6. アサーションをPOST
    SP->>SP: 7. IdPの公開鍵で署名検証<br/>Audience・有効期限・宛先を確認
    SP->>U: 8. ログイン完了
```

- SP と IdP は**直接通信しません**。ブラウザを経由します（フロントチャネル）。事前に**メタデータ**（証明書、エンドポイント）を交換して、信頼関係を作っておきます。
- **SP-initiated**（SP から始まる、上の図）と **IdP-initiated**（IdP のポータルから始まる）があります。
- AWS では、IAM の SAML ID プロバイダーや IAM Identity Center が SP になり、`AssumeRoleWithSAML` で一時的な認証情報を得ます（[IAM](../aws/iam.md#フェデレーション)）。

!!! warning "SAML の実装の落とし穴"
    **XML 署名ラッピング攻撃**（XSW）：署名された部分と、アプリが実際に読む部分がずれるように XML を細工する攻撃です。署名検証ライブラリと XML パーサの解釈の違いを突きます。自前で実装せず、実績のあるライブラリを使い、**署名された要素だけ**を使うようにします。

### OAuth 2.0

OAuth 2.0 は、**リソースの所有者（利用者）が、パスワードを渡さずに、第三者のアプリ（クライアント）にリソースへの限定的なアクセスを認可する**仕組みです（RFC 6749）。

| ロール | 例 |
|---|---|
| リソースオーナー | 利用者 |
| クライアント | 写真印刷アプリ |
| 認可サーバー | Google のアカウントサーバー |
| リソースサーバー | Google フォトの API |

#### 認可コードフロー + PKCE

```mermaid
sequenceDiagram
    participant U as 利用者（ブラウザ）
    participant C as クライアント
    participant AS as 認可サーバー
    participant RS as リソースサーバー
    C->>C: code_verifier（ランダム）を生成<br/>code_challenge = SHA256(code_verifier)
    C->>U: 認可サーバーへリダイレクト<br/>client_id, redirect_uri, scope, state, code_challenge
    U->>AS: 認可リクエスト
    AS->>U: ログイン + 同意画面
    U->>AS: 同意
    AS->>U: redirect_uri へリダイレクト（認可コード + state）
    U->>C: 認可コード + state
    C->>C: state が送ったものと一致するか確認（CSRF対策）
    C->>AS: トークンリクエスト（バックチャネル）<br/>認可コード + code_verifier（+ クライアント認証）
    AS->>AS: SHA256(code_verifier) == code_challenge を確認
    AS->>C: アクセストークン（+ リフレッシュトークン）
    C->>RS: API呼び出し（Authorization: Bearer トークン）
```

| パラメータ | 防ぐ攻撃 |
|---|---|
| **state** | **CSRF**（攻撃者の認可コードを被害者のセッションに注入する攻撃） |
| **PKCE**（code_verifier / code_challenge） | **認可コードの横取り**（悪意あるアプリがカスタム URL スキームで認可コードを受け取るなど） |
| **redirect_uri の完全一致** | 認可コードやトークンを攻撃者のサイトに送らせる攻撃（オープンリダイレクタの悪用） |

!!! warning "インプリシットフローは非推奨"
    インプリシットフローは、アクセストークンを URL のフラグメントで直接返します。ブラウザの履歴やリファラから漏れやすいので、OAuth 2.0 Security Best Current Practice（RFC 9700）で**非推奨**になりました。SPA でも、**認可コードフロー + PKCE** を使います。同様に、リソースオーナーパスワードクレデンシャルフロー（クライアントがパスワードを直接受け取る）も非推奨です。

### OpenID Connect（OIDC）

**なぜ OAuth 2.0 だけでは認証に使えないのか**：アクセストークンは「API を呼ぶ権限」を表すもので、「**誰が、いつ、どのクライアントのためにログインしたか**」を表すものではありません。別のアプリ向けに発行されたアクセストークンを持ち込まれると、それを「本人がログインした」と誤認してしまう問題が起きます（トークン置換攻撃）。

**OIDC** は OAuth 2.0 の上に、認証の結果を表す **ID トークン**（署名付きの JWT）を追加します。

```json
{
  "iss": "https://accounts.example.com",   // 発行者
  "sub": "248289761001",                   // 利用者の一意な識別子
  "aud": "my-client-id",                   // このトークンの宛先（クライアント）
  "exp": 1767225600,                       // 有効期限
  "iat": 1767222000,                       // 発行時刻
  "nonce": "n-0S6_WzA2Mj",                 // リプレイ対策
  "auth_time": 1767221990,
  "amr": ["pwd", "otp"]                    // 認証方式
}
```

クライアントは、**署名・iss・aud・exp・nonce**を必ず検証します。

### JWT の落とし穴

| 脆弱性 | 内容 | 対策 |
|---|---|---|
| `alg: none` | 署名なしのトークンを受け入れてしまう | 許可するアルゴリズムをサーバー側で固定する |
| アルゴリズム混同 | RS256 の公開鍵を HS256 の共通鍵として使わせ、攻撃者が署名を作る | アルゴリズムを固定する |
| 失効できない | JWT は自己完結しているので、発行後に無効化しにくい | 有効期限を短くする。リフレッシュトークンとの組み合わせ |
| 中身が見える | JWT（JWS）は Base64URL エンコードなだけで**暗号化されていない** | 秘密情報を入れない。必要なら JWE |

## アクセス制御モデル

| モデル | 誰が権限を決めるか | 特徴 | 例 |
|---|---|---|---|
| **DAC**（任意アクセス制御） | **リソースの所有者** | 柔軟だが、統制しにくい | UNIX のファイルパーミッション |
| **MAC**（強制アクセス制御） | **システム（管理者のポリシー）** | セキュリティラベルで強制。所有者でも変えられない | SELinux、軍事システム |
| **RBAC**（ロールベース） | ロールに権限を割り当て、人をロールに割り当てる | 人事異動に強い | 一般的な業務システム |
| **ABAC**（属性ベース） | 主体・リソース・環境の**属性**の組み合わせ | 細かく、動的に制御できる | AWS IAM のタグ条件、Amazon Verified Permissions |

AWS の IAM は、ポリシーの `Condition` で `aws:PrincipalTag` と `aws:ResourceTag` を比較することで、ABAC を実現できます（[IAM の ABAC](../aws/iam.md#abac属性ベースアクセス制御)）。

## 理解度チェック

??? question "Q1. 「当社のアプリは Google の OAuth でログインしているので安全」。この説明のどこが曖昧？"
    OAuth 2.0 は認可の仕組みなので、本来、認証には使えません。**OpenID Connect の ID トークンを正しく検証している**（署名、iss、aud、exp、nonce）なら問題ありませんが、アクセストークンを受け取っただけで「ログインした」と扱っているなら、トークン置換攻撃に弱くなります。

??? question "Q2. 認可コードフローで state パラメータを省略すると、どんな攻撃が成立する？"
    **CSRF（ログイン CSRF）**です。攻撃者は自分のアカウントで取得した認可コード付きのコールバック URL を、被害者に踏ませます。すると被害者は**攻撃者のアカウント**でクライアントにログインした状態になり、そこに入力したクレジットカード情報などを攻撃者に見られてしまいます。

??? question "Q3. FIDO2 の認証器がフィッシングサイト（examp1e.com）に誘導された。なぜ認証は成立しない？"
    認証器はサイトごとに別の鍵ペアを持っていて、**rpId（ドメイン）で鍵を選び**ます。examp1e.com には example.com 用の鍵が存在しません。また、署名の対象にはブラウザが確認したオリジンが含まれるので、仮に中継しても、本物のサイトでの検証に失敗します。

## 参考文献・リンク

- 書籍：『[Auth屋](https://authya.booth.pm/) の OAuth・OIDC 本シリーズ』（『雰囲気で使わずきちんと理解する！整理してOAuth2.0を使うためのチュートリアルガイド』『OAuth、OAuth認証、OpenID Connectの違いを整理して理解できる本』など）：日本語で OAuth/OIDC を学ぶなら定番です。
- 書籍：『OAuth徹底入門 セキュアな認可システムを適用するための原則と実践』（Justin Richer, Antonio Sanso 著、翔泳社）
- 書籍：『認証と認可 Keycloak入門』（和田広之ほか、リックテレコム）
- [RFC 6749 OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749) / [RFC 7636 PKCE](https://datatracker.ietf.org/doc/html/rfc7636) / [RFC 9700 OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [NIST SP 800-63B Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)：パスワードポリシーと認証器の保証レベル（AAL）の一次情報です。
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) / [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [FIDO Alliance](https://fidoalliance.org/) / [passkeys.dev](https://passkeys.dev/)：パスキーの開発者向け情報です。
- [webauthn.io](https://webauthn.io/)：WebAuthn の登録と認証を、実際にブラウザで試せます。
- [jwt.io](https://jwt.io/)：JWT のデコードと検証を試せます。
- [OAuth 2.0 Playground（Google）](https://developers.google.com/oauthplayground/)：OAuth のフローを1ステップずつ体験できます。
- [Microsoft Learn: Kerberos authentication overview](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview)
