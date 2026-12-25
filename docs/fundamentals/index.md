# 基礎理論

ここは両方の試験に共通する「土台」です。支援士（SC）の出題範囲のほとんどをカバーし、AWS の各サービスが**なぜその設計なのか**を理解するための前提知識にもなります。

```mermaid
flowchart TB
    risk["リスクの考え方<br/>何を・何から・どこまで守るか"]
    crypto["暗号技術<br/>秘匿・完全性・真正性の数学的な裏付け"]
    pki["PKI / TLS<br/>公開鍵を誰が保証するか"]
    auth["認証・認可<br/>誰が・何をしてよいか"]
    nw["ネットワーク<br/>通信路の防御"]
    web["Web<br/>アプリケーション層の防御"]
    atk["攻撃手法<br/>敵はどう動くか"]
    dev["セキュア開発<br/>作り込まない"]
    ops["運用・IR<br/>見つけて、止めて、戻す"]
    gov["ガバナンス・法規<br/>組織として回す"]

    risk --> crypto --> pki --> auth
    pki --> nw
    auth --> web
    nw --> web
    web --> atk
    atk --> dev
    atk --> ops
    ops --> gov
    risk --> gov
```

| 章 | 主な内容 | 重要度 |
|---|---|---|
| [セキュリティとリスクの考え方](risk.md) | CIA、脅威と脆弱性、リスクアセスメント、リスク対応、ゼロトラスト | <span class="tag-both">両方</span> |
| [暗号技術](crypto.md) | 共通鍵、公開鍵、ハッシュ、MAC、署名、鍵交換、暗号利用モード、耐量子暗号 | <span class="tag-both">両方</span> |
| [PKI と TLS](pki-tls.md) | 証明書、失効確認、CT、TLS 1.3、mTLS | <span class="tag-both">両方</span> |
| [認証・認可・ID連携](auth.md) | パスワード保存、MFA、FIDO2、Kerberos、SAML、OAuth 2.0、OIDC | <span class="tag-both">両方</span> |
| [ネットワークセキュリティ](network.md) | FW、IDS/IPS、VPN、DNS、メール認証、無線LAN | <span class="tag-both">両方</span> |
| [Web アプリケーションセキュリティ](web.md) | XSS、SQLi、CSRF、SSRF、セッション管理、CORS、CSP | <span class="tag-sc">SC</span> |
| [攻撃手法と脅威インテリジェンス](attacks.md) | マルウェア、ランサムウェア、APT、ATT&CK、DoS | <span class="tag-both">両方</span> |
| [セキュア開発](secure-dev.md) | 脅威モデリング、SAST/DAST、SBOM、バッファオーバーフロー | <span class="tag-sc">SC</span> |
| [運用・インシデント対応・フォレンジック](operations.md) | NIST SP 800-61、CSIRT、ログ、フォレンジック、脆弱性管理 | <span class="tag-both">両方</span> |
| [ガバナンス・法規・フレームワーク](governance.md) | ISMS、NIST CSF 2.0、日本の法律、ガイドライン | <span class="tag-sc">SC</span> |
