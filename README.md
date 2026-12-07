# hajimari

Climate Designers Japanの共創ウェブプロジェクト。デザイナーに役立つ気候の知識・スキル・哲学・カルチャーを楽しみながら学べるサイトを、参加者自らの手でつくります。制作過程も学びと体験の機会にします。

## AIとローカルで制作する

[参加ガイド](CONTRIBUTING.md)に、取得・制作・保存・変更提案・公開までの手順と、そのままAIに渡せる依頼文があります。[AI向け作業ルール](AGENTS.md)も最初に読ませてください。

作業ブランチで制作し、コミット・pushしてPull Requestを開きます。Cloudflareの確認用ページでレビューし、mainへの取り込み後に本番へ自動配信されます。

## 現在の構成

- `public/`：配信するHTML・CSS・JavaScript・画像
- `wrangler.jsonc`：Cloudflare Workersの静的配信・プレビュー設定
- [本番ページ](https://hajimari.climate-designers-jp.workers.dev/)

初回の個別試作は `public/experiments/<識別名とテーマ>/index.html` などに置きます。サイト全体のテーマや構成は参加者で決めます。

参加者のCloudflareログインや本番のAPIキーは不要です。GitHubは各自の個人アカウントを使い、参加するリポジトリだけへのWrite権限を管理者へ依頼してください。

コードと素材のライセンスはまだ未選定です。採用する文章・画像・コードの利用条件をその都度確認します。
