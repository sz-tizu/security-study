# PKI と TLS

<span class="tag-both">両方</span>

[暗号技術](crypto.md)の章で、デジタル署名は「その秘密鍵の持ち主が署名した」ことしか保証しない、と書きました。では「この公開鍵は本当に example.com のものか」は誰が保証するのでしょうか。その答えが **PKI（公開鍵基盤）** です。

## PKI の構成要素

| 要素 | 役割 |
|---|---|
| **CA**（認証局） | 公開鍵と主体（ドメイン名、組織、個人）の結びつきを、**自分の秘密鍵で署名して**保証する |
| **RA**（登録局） | 申請者の本人確認を行い、CA に発行を依頼する |
| **VA**（検証局） | 証明書の失効状態を答える（OCSP レスポンダなど） |
| **リポジトリ** | 証明書や CRL を公開する |
| **トラストアンカー** | 信頼の起点。OS やブラウザにあらかじめ入っているルート CA 証明書 |

### 証明書チェーン

```mermaid
flowchart TB
    ROOT["ルートCA証明書<br/>（自己署名）<br/>OS/ブラウザのトラストストアに格納"]
    INT["中間CA証明書<br/>ルートCAが署名"]
    EE["サーバー証明書（エンドエンティティ）<br/>CN/SAN: www.example.com<br/>中間CAが署名"]
    ROOT -->|署名| INT -->|署名| EE
    C([ブラウザ]) -.->|"1. サーバーから EE + 中間 を受け取る<br/>2. 署名を順にたどる<br/>3. 手元のルートに行き着けば信頼"| ROOT
```

ルート CA の秘密鍵は、オフラインの HSM に厳重に保管されます。日常の発行は中間 CA が行い、もし中間 CA が侵害されても、ルートは無事なので中間 CA だけを失効させれば済みます。

!!! warning "よくある設定ミス：中間証明書を送っていない"
    サーバーが中間 CA の証明書を一緒に送らないと、クライアントはチェーンをたどれずにエラーになります。ブラウザによってはキャッシュした中間証明書で検証に成功してしまうので、「自分のブラウザでは見えるのに、API クライアントからだと失敗する」というトラブルになりがちです。

### X.509 証明書の主な項目

- **Subject / SAN**（Subject Alternative Name）：対象のドメイン名など。現在のブラウザは **SAN だけ**を見ます（CN は見ません）。
- **Issuer**：発行した CA
- **Validity**：有効期間（Not Before / Not After）
- **Public Key**：主体の公開鍵
- **Key Usage / Extended Key Usage**：用途の制限（サーバー認証、クライアント認証、コード署名など）
- **Basic Constraints**：CA かどうか（`CA:TRUE` の証明書だけが、他の証明書を発行できます）
- **CRL Distribution Points / Authority Information Access**：失効情報や上位証明書の取得先
- **Signature**：Issuer の署名

### 証明書の種類（検証レベル）

| 種類 | 確認する内容 | 特徴 |
|---|---|---|
| **DV**（Domain Validation） | ドメインの管理権限だけ | 自動化しやすい（Let's Encrypt、ACM） |
| **OV**（Organization Validation） | ＋ 組織の実在性 | |
| **EV**（Extended Validation） | ＋ 厳格な組織確認 | かつてはアドレスバーが緑色だったが、今の主要ブラウザは特別な表示をしない |

ドメイン管理権限の確認方法には、DNS の TXT/CNAME レコードを使う方法（**ACM の DNS 検証**もこれです）、Web サーバーに特定のファイルを置く方法、メールで確認する方法があります。

### 有効期間の短縮

CA/Browser Forum は2025年に、TLS サーバー証明書の最大有効期間を段階的に短くすることを決めました。2026年3月以降は最大200日、2027年3月以降は100日、**2029年3月以降は47日**になります。人手での更新はもう現実的ではないので、**ACME（RFC 8555）による自動更新**や、ACM のようなマネージドな更新が前提になります。

## 失効確認

秘密鍵が漏えいした証明書は、有効期間内でも**失効**させる必要があります。

| 方式 | 仕組み | 長所 | 短所 |
|---|---|---|---|
| **CRL** | CA が失効した証明書の一覧を定期的に公開 | シンプル | 一覧が大きくなる。更新の間隔だけ反映が遅れる |
| **OCSP** | クライアントが VA に、その都度問い合わせる | リアルタイム | VA の負荷。**どのサイトを見ているか VA に知られる**（プライバシー） |
| **OCSP ステープリング** | サーバーが OCSP 応答を取得しておき、ハンドシェイクで一緒に渡す | プライバシーと性能の問題を解決 | サーバー側の対応が必要 |

!!! info "OCSP からの撤退"
    プライバシーと運用負荷の問題から、Let's Encrypt は2025年に OCSP の提供を終了し、CRL に一本化しました。ブラウザ側も CRLite（Firefox）や CRLSets（Chrome）のように、CRL をまとめて配布する方式に移っています。証明書の短命化（47日）は「失効の仕組みに頼らなくても、すぐに期限切れになる」という発想でもあります。

## Certificate Transparency（CT）

CA が誤って、あるいは攻撃されて不正な証明書を発行した事件が過去に何度もありました（2011年の DigiNotar 事件など）。**CT** は、発行されたすべての証明書を、**改ざんできない公開ログ**（Merkle tree を使った追記専用のログ）に記録させる仕組みです。

- ブラウザは、CT ログに登録された証拠（**SCT**）がない証明書を拒否します。
- ドメインの所有者は、[crt.sh](https://crt.sh/) のようなサービスで、自分のドメインに対して**身に覚えのない証明書が発行されていないか**を監視できます。
- 攻撃者側から見ると、CT ログは**サブドメインの偵察**に使えます。社内向けのホスト名が証明書に書かれていると、外部から丸見えになります。

## CAA レコード

DNS の **CAA レコード**で、そのドメインの証明書を発行してよい CA を指定できます。CA は発行前に CAA を確認することが義務付けられています。

```
example.com.  IN  CAA  0 issue "amazon.com"
example.com.  IN  CAA  0 issue "letsencrypt.org"
example.com.  IN  CAA  0 iodef "mailto:security@example.com"
```

## TLS 1.3

TLS は、通信路の**機密性・完全性・サーバー（とオプションでクライアント）の認証**を提供します。

### TLS 1.2 から何が変わったか

| 項目 | TLS 1.2 | TLS 1.3 |
|---|---|---|
| ハンドシェイク | 2-RTT | **1-RTT**（再接続時は 0-RTT も可能） |
| 鍵交換 | RSA、DHE、ECDHE | **(EC)DHE のみ**（PFS が必須） |
| 暗号 | CBC、RC4、AEAD など | **AEAD のみ**（AES-GCM、ChaCha20-Poly1305、AES-CCM） |
| 証明書 | 平文で送られる | **暗号化されて送られる** |
| 圧縮・再ネゴシエーション | あり | **廃止**（CRIME 攻撃などの原因だった） |
| 暗号スイートの表記 | `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` | `TLS_AES_128_GCM_SHA256`（鍵交換と署名は別に交渉） |

### TLS 1.3 のフルハンドシェイク

```mermaid
sequenceDiagram
    participant C as クライアント
    participant S as サーバー
    C->>S: ClientHello<br/>対応する暗号スイート / key_share（ECDHE の公開値）/ SNI
    Note over S: 鍵交換の共有秘密を計算 → ハンドシェイク鍵を導出
    S->>C: ServerHello（key_share）
    rect rgba(100,150,255,0.15)
    Note over C,S: ここから先は暗号化
    S->>C: EncryptedExtensions
    S->>C: Certificate（サーバー証明書チェーン）
    S->>C: CertificateVerify（ここまでのハンドシェイク全体への署名）
    S->>C: Finished（MAC）
    C->>C: 証明書チェーンを検証、署名を検証
    C->>S: Finished
    end
    C->>S: アプリケーションデータ（HTTP など）
```

ポイント：

1. クライアントは、**サーバーがどの鍵交換方式を選ぶか予想して**、最初の ClientHello に key_share を入れてしまいます。これで1往復減ります。
2. **CertificateVerify** で、サーバーはハンドシェイクの内容全体に署名します。これで「この鍵交換の相手は、証明書の秘密鍵を持っているサーバーだ」と確認できます。中間者が key_share を差し替えても、署名が合わなくなります。
3. **Finished** は、ハンドシェイク全体の MAC です。途中で内容が改ざんされていないことを確認します（ダウングレード攻撃の防止）。

!!! warning "0-RTT のリスク：リプレイ攻撃"
    TLS 1.3 の 0-RTT（Early Data）は、再接続時に最初のメッセージからデータを送れる機能です。ただし、このデータには**リプレイ保護がありません**。攻撃者が記録して再送すると、サーバーは同じリクエストを2回処理するかもしれません。そのため、0-RTT は GET のような**冪等なリクエストに限る**べきです。

### SNI と ECH

- **SNI**（Server Name Indication）：ClientHello で、接続先のホスト名を伝えます。1つの IP アドレスで複数のサイトを運用するために必要ですが、**平文**なので、ネットワークの観察者にはアクセス先がわかります。
- **ECH**（Encrypted Client Hello）：ClientHello の中身を暗号化して、SNI を隠します。公開鍵は DNS の HTTPS レコードで配布します。

### mTLS（相互 TLS 認証）

通常の TLS では、サーバーだけが証明書で認証されます。**mTLS** ではクライアントも証明書を提示します。

- 用途：サービス間通信（サービスメッシュ）、IoT デバイス、API の強い認証、ゼロトラスト
- AWS では、**API Gateway の mTLS**、**ALB の mTLS**（トラストストアを使った検証モード）、**IAM Roles Anywhere**（オンプレミスのサーバーが X.509 証明書で一時的な AWS 認証情報を得る）、**AWS IoT Core** などで使われます。

## TLS への代表的な攻撃（歴史）

古い攻撃は「なぜ TLS 1.3 がこの設計になったか」の理由そのものです。

| 攻撃 | 年 | 原因 | 教訓 |
|---|---|---|---|
| BEAST | 2011 | TLS 1.0 の CBC で予測可能な IV | 予測可能な IV は危険 |
| CRIME / BREACH | 2012/13 | 圧縮後の長さから秘密を推測 | 秘密と攻撃者入力を一緒に圧縮しない |
| Lucky Thirteen | 2013 | CBC の MAC 検証の時間差 | MAC-then-Encrypt は危険。AEAD へ |
| Heartbleed | 2014 | OpenSSL の Heartbeat 実装の境界チェック漏れ（プロトコルではなく**実装**のバグ） | メモリ安全性、秘密鍵の漏えいを想定した証明書の再発行 |
| POODLE | 2014 | SSL 3.0 の CBC パディング | SSL 3.0 の廃止、ダウングレード防止 |
| FREAK / Logjam | 2015 | 輸出グレードの弱い暗号へのダウングレード | 弱い暗号スイートを残さない |
| ROBOT | 2017 | RSA 鍵交換のパディングオラクル（Bleichenbacher 攻撃の再来） | RSA 鍵交換の廃止 |

## HSTS

最初のアクセスが `http://` だと、攻撃者は HTTPS へのリダイレクトを妨害して、平文の通信のまま中継できます（SSL ストリッピング）。

**HSTS**（HTTP Strict Transport Security）は、「このドメインには今後 HTTPS でしか接続しないこと」をブラウザに覚えさせるレスポンスヘッダーです。

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

最初の1回目のアクセスは守れないので、ブラウザに組み込まれた **HSTS プリロードリスト**に登録する方法もあります。

## 理解度チェック

??? question "Q1. 社内の Web サーバーに自己署名証明書を使い、利用者には「警告が出たら無視して進んでください」と案内している。何が問題？"
    利用者が証明書の警告を無視する習慣がつくと、本物の中間者攻撃で出る警告も無視してしまいます。正しくは、社内 CA（AWS なら AWS Private CA）を立てて、そのルート証明書を端末のトラストストアに配布するか、公的な CA の証明書を使います。

??? question "Q2. サーバーの秘密鍵が漏えいした。証明書を失効させる以外にすべきことは？"
    (1) **新しい鍵ペアを生成**して証明書を再発行する（同じ鍵で再発行しても意味がない）。(2) 漏えいの原因を調査し、塞ぐ。(3) 前方秘匿性がない設定（TLS 1.2 の RSA 鍵交換）を使っていた場合は、過去の通信が復号されたおそれを評価する。(4) その秘密鍵が他のサーバーでも使い回されていないか確認する。

??? question "Q3. CT ログを監視して、自社ドメインに対する不審な証明書を見つけた。この証明書が悪用されると何が起こりうる？"
    攻撃者が DNS の改ざんや同じネットワーク上での中間者攻撃と組み合わせると、ブラウザに警告を出さずに、自社サイトになりすました通信の傍受や改ざんができてしまいます。発行した CA に失効を依頼し、CAA レコードで発行可能な CA を制限し、発行の経緯（DNS 管理権限の乗っ取りなど）を調べる必要があります。

## 参考文献・リンク

- [RFC 8446 TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446)：本文は長いですが、Section 1〜2 の概要と Section 4 のハンドシェイクだけでも読む価値があります。
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/)：TLS 1.3 のハンドシェイクを、**1バイトずつ図解**したサイトです。圧倒的にわかりやすいです。TLS 1.2 版（[tls12.xargs.org](https://tls12.xargs.org/)）もあります。
- 書籍：『プロフェッショナル SSL/TLS』（Ivan Ristić、ラムダノート）：TLS の設計・攻撃・運用の決定版です。
- 書籍：『[徹底解剖] TLS 1.3』（古城隆ほか、翔泳社）：TLS 1.3 を日本語で詳しく解説した本です。
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)：Nginx や Apache などの、推奨される TLS 設定を生成してくれます。
- [SSL Labs Server Test](https://www.ssllabs.com/ssltest/)：公開サーバーの TLS 設定を診断します。
- [crt.sh](https://crt.sh/)：CT ログの検索。自分のドメインで試してみてください。
- [CA/Browser Forum Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/)：証明書発行のルールです。
- [IPA TLS 暗号設定ガイドライン](https://www.ipa.go.jp/security/crypto/guideline/ssl_crypt_config.html)：日本の推奨設定です。SC で参照されることがあります。
- [RFC 8555 ACME](https://datatracker.ietf.org/doc/html/rfc8555)
