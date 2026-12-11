# かたおか由衣 ポートフォリオ

公開URL： https://portfolio.yuikataoka.workers.dev

フリーランスライター・編集者 かたおか由衣のポートフォリオサイトです。
このリポジトリ（GitHub）の `main` ブランチに変更を入れると、Cloudflare Workers 経由で数分後にサイトへ反映されます。

## ファイルの役割

- `index.html` … サイト本体。文章も画像もこの1ファイルに入っています
- `worker.js` … 共有用の画像（`/ogp.jpg`）、ファビコン（`/favicon.png`）、note新着の取得（`/api/note`）を担当
- `wrangler.jsonc` … Cloudflare Workers の設定
- `ogp.jpg` / `favicon.png` … 画像の原本（実際に配信しているのは worker.js 内のデータ）

## 文章だけ直したいとき

1. GitHubで `index.html` を開き、右上の鉛筆マークから編集
2. そのまま「Commit changes」で保存
3. 数分待つとサイトに反映されます

ファイルが大きいので、ブラウザの検索（Ctrl+F / Cmd+F）で直したい言葉を探すのがおすすめです。

## 大きく直したいとき（AIに頼む場合）

ChatGPT・Claudeなど、どのAIでも大丈夫です。このリポジトリのURLと、直したい内容を伝えてください。引き継ぎ用に大事な点を挙げておきます。

- デザインの基調は白×ピンク（差し色に黄緑）。雑誌っぽい雰囲気を維持すること
- 「最新のお仕事」はクライアントワークのみ。「お知らせ」に note・ポッドキャストなどを混ぜる構成です
- noteの新着は `/api/note` 経由で自動表示されます（note ID: yuuuuui_ka）
- `index.html` 内の `og:image` と ファビコンのリンクは、相対パスやデータ形式ではなく `https://portfolio.yuikataoka.workers.dev/ogp.jpg` / `/favicon.png` の絶対URLのままにすること（SNSでシェアしたときの画像表示に必要です）
- `index.html` の `<head>` には canonical（`https://portfolio.yuikataoka.workers.dev/`）を入れること。foriioへのリンクは `https://www.foriio.com/yui-kataoka`、Threadsは `https://www.threads.com/@yuikataoka_works` を使うこと（旧URLは転送されるため）。サイトを作り直して書き出し直した場合は、この3点を再適用すること（2026-12-11に修正）
- `/api/note` は2025年以降の記事だけを新しい順に6件返す（2020年初回公開の自己紹介が混ざらないように）。`/sitemap.xml` と `/robots.txt` は worker.js が返す
- 公開しない仕事（テレ東と、スタディプラス、東京ソーシャルファーム、富士ソフト）は載せないこと。オイシックス（ORDeep）は社名と担当内容のみ可、記事リンクは不可

## 公開の仕組み

- ホスティング： Cloudflare Workers（アカウントは Google ログイン）
- 独自ドメインは未使用。workers.dev のサブドメインを `yuikataoka` に変更して使っています

## バックアップ

GitHubの「Code」ボタンから ZIP でダウンロードできます。ときどき手元に保存しておくと安心です。
