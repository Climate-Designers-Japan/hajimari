# AIとローカルで制作する参加ガイド

自分のPCでAIとページをつくり、変更をGitHubへ持ち寄る手順です。Mac・Windows共通の流れを使います。GitHubへの認証方法とローカル画面の開き方は、使用するAIツールに合わせて案内を受けてください。

## 制作から公開まで

ローカルで制作 → コミットで保存 → pushでGitHubへ送信 → Pull Requestで変更を提案 → Cloudflareのプレビューで確認 → レビュー → mainへmerge → 本番へ自動反映。

コミットしただけでは、GitHubにも本番にも反映されません。作業ブランチへpushすると確認用ページが作られ、mainへ取り込むと本番が更新されます。

## 最初に用意するもの

- 自分のGitHubアカウントと、hajimariリポジトリへのWrite権限。管理者からの招待を承認する。
- ローカルのファイルを編集でき、Gitコマンドを実行できるAIツール。ファイル編集のみのツールでは、保存・送信操作を別に行う必要がある。
- Git。未導入ならOSに合う公式の導入方法をAIに案内してもらう。
- 個人用のブラウザ。GitHubへのログインやAIツールの認証は自分で行う。

CloudflareのアカウントやAPIキーは参加者には不要。有料AI契約は参加条件にしない。AIツールごとの無料枠や実行機能には違いがある。

## 仕事と分けて準備する

仕事の認証情報がない個人PC、または共創用の別OSユーザーを使う。別OSユーザーには管理者権限を与えず、仕事のフォルダやクラウドドライブ、SSH鍵、認証エージェントを共有しない。フォルダやブラウザのプロフィールだけを分けてもファイルや認証の隔離にはならない。

会社から借りた端末での利用は勤務先の条件を確認する。AIには共創のフォルダを開かせ、仕事のプロジェクトやファイルを参照させない。各自のOS設定で分離状況を確認してから、共同制作のコードを実行する。

GitHub認証には自分のアカウントを使う。ツールが対応するブラウザ認証などでログインし、トークンやパスワードをチャットに貼らない。コミットの表示名とメールはリポジトリ単位で確認する。公開したくないメールアドレスにはGitHubのメール設定にあるnoreplyアドレスを使う。

## AIへの最初の依頼

次の文をAIツールへ渡す。まだプロジェクトがローカルにないときに使う。

> Climate Designers Japanの共創プロジェクトに参加します。https://github.com/Climate-Designers-Japan/hajimari を、仕事のファイルや認証情報から分けたローカルの場所へ取得してください。GitとGitHub認証の状態を確認し、不足があれば本人が行う操作を案内してください。会社の認証は使わず、秘密情報は表示しないでください。取得後にAGENTS.mdとCONTRIBUTING.mdを読み、まだファイルは編集せず、保存先と次にできることを教えてください。

保存先の候補はMacなら個人ホーム配下の `ClimateDesigners/hajimari`、Windowsなら個人ユーザーフォルダ配下の `ClimateDesigners/hajimari`。この場所の分離とは別に、上記の端末・OSユーザーの分離を行う。

## 初回の小さな制作

初回は他の人と同じファイルを編集せず、個別の試作ページを一つ追加する。例： `public/experiments/自分の識別名-テーマ/index.html`。フォルダ名は半角英数字とハイフンにする。識別名に個人の氏名を使う必要はない。

AIには次のように依頼する。角括弧の部分を自分の内容に変える。

> 最新のmainから作業ブランチを作り、public/experiments/[識別名-テーマ]/index.html に[つくりたい内容]の小さなページを作ってください。既存トップページや配信設定は変更しないでください。追加の有料サービスや秘密情報を必要としない静的ページにしてください。ローカルで確認できるようにし、何を確認したか教えてください。まだコミット・pushはしないでください。

現在の構成で使えるのはHTML・CSS・ブラウザで動くJavaScriptと画像などの静的ファイル。Reactなどでつくる場合は完成ファイルの生成手順が必要になるため、ビルド構成を相談してから進める。別のAIツールが作ったプロジェクト一式をコピーするだけで公開できるとは限らない。

現状のHTMLはファイルをブラウザで開いて確認できる。AIがローカルサーバーを起動したら、表示された127.0.0.1またはlocalhostのURLで見る。ページの表示・スマートフォン幅・リンク・キーボード操作、文章の出典と素材の権利を確認する。

## GitHubへ持ち寄る

自分で画面を確認した後、AIへ次を依頼する。

> 今回の変更だけを差分で確認し、秘密情報や無関係なファイルが含まれないことを確認してコミットしてください。作業ブランチをClimate-Designers-Japan/hajimariへpushし、main宛てのPull Requestを作成してください。目的と確認結果を書き、Cloudflareのプレビューを確認してください。mainへのmergeはせず、PRと確認用ページのURLを教えてください。

権限が足りないと言われたら管理者へ相談する。初回は同じリポジトリの作業ブランチを使う。forkの作成を求められた場合は進めず、招待の承認、認証アカウント、Write権限を確認する。外部forkのプレビュー動作はこのプロジェクトでは未検証。

プレビューURLはPRのCloudflare botコメントから開く。生成直後にビルド中なら完了を待つ。失敗時はエラーをAIと管理者に共有する。秘密情報を含むログは公開しない。

## レビューと本番反映

DiscordでPRとプレビューのURLを共有する。別の参加者が内容と画面を確認し、問題があれば修正する。追加の修正は同じブランチへコミット・pushすると、同じPRに反映される。

本番への取り込みは、当面は大塚さんが担当する運用案。Write権限には、ルールを満たしたPRを取り込む権限も含まれるため、この役割分担は権限による限定とは別の運用ルールである。

準備期間の必須承認数は0。参加者がレビューできる状態になったら管理者が1へ変更する。自分のPRは自分で承認できないため、他の人にレビューを依頼する。Cloudflareビルドの成功とプレビューの確認も、取り込み前に確認する。現時点ではビルド成功をGitHubの必須条件としては設定していない。

mainへの取り込み後は本番URLを確認する。静的ファイルの配置例 `public/experiments/name-topic/index.html` は、本番では `/experiments/name-topic/` から見られる。トップページからのリンク追加は別の変更として相談する。

次の作業を始めるときはローカルの変更を整理し、mainを最新にして、新しい作業ブランチを作る。取り込み済みのブランチで次の制作を始めない。

## コマンドを使うAI向けの基本操作

新規取得の例。GitHub認証は事前に本人が設定する。

```sh
git clone https://github.com/Climate-Designers-Japan/hajimari.git
cd hajimari
git status
git remote -v
```

変更のない作業場所でmainを更新し、新しいブランチを作る例。

```sh
git switch main
git pull --ff-only origin main
git switch -c feature/example-page
```

対象がそのフォルダだけであることを確認した後の保存・送信例。パスとブランチ名は実際のものに置き換える。

```sh
git diff
git status --short
git add public/experiments/example-page/
git diff --cached
git commit -m "試作ページを追加"
git push -u origin feature/example-page
```

push後はGitHubのCompare & pull requestからPRを作成できる。GitHub CLIの利用が可能なら `gh pr create --base main --head feature/example-page` も使える。Gitの取得・編集機能とPR作成機能はAIツールによって異なるため、対応しない操作だけブラウザで行う。

## 文章やレビューから参加する

ローカルでコードを編集しない参加者は、DiscordやGitHubのIssueで原稿・参考資料・改善案を共有できる。PRのプレビューを読者として試す参加も歓迎する。コードを編集する人が、了承された内容を変更提案にまとめる。

## 参照

- [GitHubのリポジトリ権限](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
- [外部共同制作者の追加](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-outside-collaborators/adding-outside-collaborators-to-repositories-in-your-organization)
- [CloudflareのGit連携](https://developers.cloudflare.com/workers/ci-cd/builds/)

2026年12月7日作成。ブラウザからの変更提案・プレビュー・本番更新は検証済み。参加メンバーのローカル環境からの一巡は、最初の参加者と実機確認する。
