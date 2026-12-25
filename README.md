# セキュリティ深掘りノート

AWS Certified Security – Specialty（SCS-C03）と情報処理安全確保支援士（SC）に合格できる水準まで、セキュリティを仕組みから理解するための学習サイトです。

**公開ページ**: https://sz-tizu.github.io/security-study/

## ローカルで見る

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

## 構成

- `docs/` — Markdown のコンテンツ（MkDocs Material）
- `mkdocs.yml` — サイトの設定とナビゲーション
- `.github/workflows/deploy.yml` — `main` への push で GitHub Pages にデプロイ

内容は学習用のノートです。試験制度やサービスの仕様は変わるため、必ず一次情報（AWS ドキュメント、IPA、NIST など）で確認してください。
