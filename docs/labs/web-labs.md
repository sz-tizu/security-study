# Web・CTF ラボ

支援士の科目B で最も出題されやすい Web のセキュリティと、暗号、ネットワーク、フォレンジックを、手を動かして学ぶための環境です。

## PortSwigger Web Security Academy

**[portswigger.net/web-security](https://portswigger.net/web-security)**

**無料で、最高品質**の Web セキュリティの教材です。Burp Suite を作っている PortSwigger 社が提供しています。

- 脆弱性ごとに、**解説 → 演習（ラボ）**の構成になっています。
- ラボは PortSwigger のサーバー上に用意され、ブラウザ（と Burp Suite）だけで攻撃できます。合法的に攻撃を試せる環境です。
- レベルは Apprentice（入門）→ Practitioner（実務）→ Expert（専門家）。

**支援士の対策として、まずやるべきラボ**：

| トピック | 対応する章 |
|---|---|
| SQL injection | [Web: SQL インジェクション](../fundamentals/web.md#sql-インジェクション) |
| Cross-site scripting（Reflected / Stored / DOM-based） | [Web: XSS](../fundamentals/web.md#クロスサイトスクリプティングxss) |
| CSRF | [Web: CSRF](../fundamentals/web.md#クロスサイトリクエストフォージェリcsrf) |
| Clickjacking | |
| CORS | [Web: CORS](../fundamentals/web.md#corsオリジン間リソース共有) |
| SSRF | [Web: SSRF](../fundamentals/web.md#ssrfサーバーサイドリクエストフォージェリ) |
| Access control vulnerabilities（IDOR） | [Web: アクセス制御の不備](../fundamentals/web.md#アクセス制御の不備認可の欠陥) |
| Authentication | [認証](../fundamentals/auth.md) |
| OAuth authentication | [認証: OAuth](../fundamentals/auth.md#oauth-20) |
| JWT attacks | [認証: JWT](../fundamentals/auth.md#jwt-の落とし穴) |
| Path traversal / OS command injection / XXE | [Web: その他のインジェクション](../fundamentals/web.md#その他のインジェクション) |
| Web LLM attacks | [生成 AI](../aws/genai.md) |

!!! tip "OAuth のラボは特におすすめ"
    OAuth の脆弱性（state の欠如、redirect_uri の検証の不備、インプリシットフローの悪用）のラボは、支援士の科目B の ID 連携の問題で問われる内容そのものです。シーケンス図を見ながら、どのパラメータを操作すれば攻撃が成立するかを体験すると、記述問題で迷わなくなります。

## OWASP Juice Shop

**[owasp.org/www-project-juice-shop](https://owasp.org/www-project-juice-shop/)**

**わざと脆弱に作られた、モダンな EC サイト**（Node.js + Angular）です。100を超えるチャレンジ（XSS、SQLi、認可の不備、JWT、XXE、SSRF など）があり、スコアボードで進捗がわかります。

```bash
# ローカルで起動（localhost:3000）。インターネットに公開しないこと
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

- 公式の解説書『[Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop/)』が無料で公開されています。
- **Burp Suite** や **OWASP ZAP** を間に挟んで、リクエストを観察・改ざんしながら進めるのがおすすめです。

## その他の脆弱な Web アプリ

| アプリ | 特徴 |
|---|---|
| [DVWA](https://github.com/digininja/DVWA) | PHP の古典的な脆弱アプリ。セキュリティレベル（low / medium / high / impossible）を切り替えて、**対策のコードを比較**できる。「impossible」のソースコードが、正しい対策の例になる |
| [OWASP WebGoat](https://owasp.org/www-project-webgoat/) | **Java（Spring）**で作られた教材。Java の開発者には、脆弱なコードと修正版のコードが読みやすい |
| [bWAPP](http://www.itsecgames.com/) | 100以上の脆弱性を含む PHP のアプリ |
| [crAPI](https://github.com/OWASP/crAPI) | OWASP の API セキュリティ（BOLA、BFLA など）の演習用 |

## CTF（Capture The Flag）

CTF は、セキュリティの課題を解いて「フラグ」（答えの文字列）を見つける競技です。Web、暗号、リバースエンジニアリング、pwn（バイナリの攻撃）、フォレンジック、OSINT などのジャンルがあります。

| プラットフォーム | 特徴 |
|---|---|
| **[picoCTF](https://picoctf.org/)** | カーネギーメロン大学の、初心者向けの CTF。過去の問題（picoGym）でいつでも練習できる。**最初の CTF に最適** |
| **[TryHackMe](https://tryhackme.com/)** | ブラウザで使える攻撃用のマシン付きで、ガイド付きの学習パスがある。SOC のアナリストの学習パス（防御側）もある |
| **[Hack The Box](https://www.hackthebox.com/)** | 実践的なペネトレーションテストの演習。中級者以上向け。Academy（学習コース）もある |
| **[CpawCTF](https://ctf.cpaw.site/)** | 日本語の初心者向けの常設 CTF |
| **[ksnctf](https://ksnctf.sweetduet.info/)** | 日本語の常設 CTF |
| **[CTFtime](https://ctftime.org/)** | 世界中の CTF の開催予定とチームのランキング |
| **[SECCON](https://www.seccon.jp/)** | 日本最大のセキュリティのコンテスト・カンファレンス |

!!! info "セキュリティ・キャンプ"
    IPA などが主催する、22歳以下（一部のコースは年齢制限なし）の若手向けの合宿形式の講習「**[セキュリティ・キャンプ](https://www.security-camp.or.jp/)**」の講義資料や応募課題は、学習の目標としても参考になります。

## 暗号の演習

| 演習 | 内容 |
|---|---|
| **[Cryptopals](https://cryptopals.com/)** | 暗号への攻撃を**自分でコードを書いて**実装する演習。ECB の検出、CBC のビットフリッピング、パディングオラクル、CTR のノンスの再利用、MT19937 の予測、RSA への攻撃など。暗号の章の内容を、骨の髄まで理解できる |
| **[CryptoHack](https://cryptohack.org/)** | ブラウザで解く、ゲーム形式の暗号の演習。数学の基礎から楕円曲線、格子まで |

## ネットワーク・フォレンジックの演習

| 演習 | 内容 |
|---|---|
| **[Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/)** | 実際のマルウェアの通信の pcap と、分析の演習問題。Wireshark で、C2 通信や感染の流れを読み解く。**支援士のインシデント対応の問題の、リアルな版** ⚠ 実際のマルウェアを含む場合があるので、扱いに注意 |
| **[Blue Team Labs Online](https://blueteamlabs.online/)** | 防御側（ログ分析、フォレンジック、脅威ハンティング）の演習 |
| **[CyberDefenders](https://cyberdefenders.org/)** | ブルーチームの CTF。ログ、メモリ、ディスクのフォレンジック |
| **[TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1)** | SOC のアナリストの学習パス |
| **[Splunk Boss of the SOC（BOTS）](https://github.com/splunk/botsv3)** | Splunk のデータセットを使った、SIEM での調査の演習 |

## 脅威モデリング・セキュア設計の演習

- **[OWASP Cornucopia](https://owasp.org/www-project-cornucopia/)**：カードゲームで脅威を洗い出す。チームでの勉強会に向いています。
- **[Elevation of Privilege（Microsoft）](https://github.com/adamshostack/eop)**：STRIDE に基づいたカードゲーム。
- **[OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)** で、自分が開発しているシステムの DFD を描いて STRIDE を当てはめてみるのも良い練習です。

## 進め方の例（8週間）

| 週 | Web | その他 |
|---|---|---|
| 1 | PortSwigger：SQLi（Apprentice） | picoCTF：General Skills |
| 2 | PortSwigger：XSS（Apprentice） | webauthn.io、jwt.io で認証を体験 |
| 3 | PortSwigger：CSRF、Clickjacking | Cryptopals：Set 1 |
| 4 | PortSwigger：Access control、Authentication | Wireshark で自分の通信を観察 |
| 5 | PortSwigger：SSRF、Path traversal | Malware-Traffic-Analysis：1問 |
| 6 | PortSwigger：OAuth、JWT | Cryptopals：Set 2 |
| 7 | Juice Shop：★1〜★3 | flAWS（[AWS ラボ](aws-labs.md)） |
| 8 | Juice Shop：★4〜 | CTF に参加してみる |

## 参考

- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
- [OWASP ZAP](https://www.zaproxy.org/)
- [HackTricks](https://book.hacktricks.wiki/)：攻撃のテクニックの百科事典（攻撃者の視点）。
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)：脆弱性ごとのペイロード集。**演習環境でのみ使うこと**。
- 書籍：『ハッキング・ラボのつくりかた 完全版』（IPUSIRON、翔泳社）：自宅に安全な演習環境を作る方法。
- 書籍：『Webセキュリティ担当者のための脆弱性診断スタートガイド 第2版』（上野宣、翔泳社）：通称「上野本」。Burp Suite を使った診断の手順が学べます。
- 書籍：『詳解セキュリティコンテスト CTFで学ぶ脆弱性攻略の技術』（梅内翼ほか、マイナビ出版）：CTF の各ジャンルの解き方を、日本語で体系的に学べます。
