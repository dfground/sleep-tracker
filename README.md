# 睡眠記録(Androidアプリ)

毎日の就寝・起床時刻を記録し、時刻軸の帯グラフと直近7日間の平均で振り返るアプリです。
記録はスマホの中に保存され、ネット接続なしで動きます。

## ダウンロード

スマホのブラウザで次のリンクを開くと、最新版のAPKをダウンロードできます。

https://github.com/dfground/sleep-tracker/releases/latest/download/sleep-tracker.apk

## インストール

1. ダウンロードした `sleep-tracker.apk` を開く
2. 「この提供元のアプリを許可」を求められたら、ブラウザ(Chromeなど)に許可を出す
3. 「インストール」を押す

Google Play以外のアプリなので、Playプロテクトの確認画面が出ることがあります。その場合は「詳細」から「インストールする」を選んでください。

## 記録の引っ越し

Claudeの睡眠記録ページなど、別の場所の記録一覧をコピーして、アプリ下部の「記録の引っ越し・バックアップ」の欄に貼り付け、「貼り付けた記録を取り込む」を押すと取り込めます。
「全記録をコピー」でアプリ内の全記録を文字として書き出せます。アプリをアンインストールすると記録も消えるので、その前にコピーして保存してください。

## 仕組み

- 画面は `app/src/main/assets/index.html`(HTML/JavaScript)で、アプリはそれを表示するだけの薄い入れ物です
- `main` ブランチに変更を入れると、GitHub Actions(`.github/workflows/build-apk.yml`)が自動でAPKを作り、Releasesに置きます

## 署名鍵について

上書き更新(アンインストールせずに新しい版を入れる)には、毎回同じ鍵で署名する必要があります。
リポジトリの Settings > Secrets and variables > Actions に次の4つを登録すると、その鍵で署名されます。

- `SIGNING_KEYSTORE_BASE64`: keystoreファイルをbase64にした文字列
- `SIGNING_STORE_PASSWORD`
- `SIGNING_KEY_ALIAS`
- `SIGNING_KEY_PASSWORD`

未登録の場合は毎回使い捨ての鍵で署名されるため、更新のたびにアンインストールが必要です(記録も消えるので、先に「全記録をコピー」してください)。
