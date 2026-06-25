# GROWLINK — WEBマーケティング企業サイト（デモ）

中小企業・個人事業主さま向けのWEBマーケティング会社「GROWLINK（仮称）」のコーポレートサイトのデモです。
Claude Design で作成したデザインをもとに、ビルド不要の静的サイトとして実装しています。

## 構成

シングルページ構成（JavaScript によるページ切り替え）で、以下の5ページを含みます。

- **トップ** — ヒーロー / お悩み / サービス / 選ばれる理由 / ご利用の流れ / CTA
- **サービス紹介** — Web集客・SEO / SNS運用 / 広告運用
- **会社概要** — メッセージ / 会社情報
- **お問い合わせ** — 入力フォーム（送信完了表示までモックで動作）
- **プライバシーポリシー**

レスポンシブ対応（860px 未満でハンバーガーメニューに切り替え）。

## ファイル

```
index.html      … サイト本体（HTML / CSS / JS をすべて内包）
assets/         … 画像
  ├ hero.png        ヒーロー背景
  ├ web.png         Web集客・SEO
  ├ sns.png         SNS運用
  ├ smile.png       広告運用
  ├ handshake.png   会社概要メッセージ
  └ cta.png         CTAバンド背景
```

## ローカルでの確認

`index.html` をブラウザで直接開くか、簡易サーバーを起動します。

```bash
python -m http.server 8000
# → http://localhost:8000
```

## 公開（GitHub Pages）

リポジトリの Settings → Pages で、Branch を `main` / `/ (root)` に設定すると公開できます。

## 備考

- お問い合わせフォームはフロントエンドのみのデモ実装で、実際の送信処理は行いません。
- 会社名・所在地・代表者などは仮の内容です。

---

🤖 Claude Design からインポートし、[Claude Code](https://claude.com/claude-code) で実装しました。
