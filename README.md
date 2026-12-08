# 八大明王護摩供代理奉納

> [!WARNING]
> **このリポジトリは運用終了 (2026-12-08)。** Cloudflare Workers 版 [dedications-worker](https://github.com/kusanaginoturugi/dedications-worker) に移行した。
>
> - 公開 URL: https://dedications.kusanaginoturugi.workers.dev (旧 `dedications.showway.biz` は Cloudflare の Redirect Rule でここへ 302)
> - 本番データは 2026-12-08 時点の SQLite を D1 に移した。以後の入力は Worker 版だけ
> - showway-t4g の `dedications.service` は停止・無効化済み
> - GitHub Actions の CI (deploy ジョブを含む) は無効化、Dependabot の設定は削除済み
>
> 以下は Rails 版を使っていたころの記録として残している。

FAXで届く護摩供申込書を、サインイン済みユーザーが画面入力するRailsアプリです。

## セットアップ

```bash
bundle install
bin/rails db:create db:migrate db:seed
bin/rails server
```

`mise` を使う場合:

```bash
mise install
mise run setup
mise run server
```

## 初期ログイン

- Email: `admin@example.com`
- Password: `password123`

必要なら `DEFAULT_PASSWORD` 環境変数で seed 時の初期パスワードを変更できます。

## Authentik サインイン

`AUTHENTIK_CLIENT_ID` と `AUTHENTIK_CLIENT_SECRET` が両方あると Authentik (OIDC) サインインだけになり、パスワードサインインは止まる。どちらか欠けていると従来のパスワードサインインのまま。

- Authentik 側: OAuth2/OpenID Provider (Confidential)、Redirect URI は `https://dedications.showway.biz/auth/callback`。使わせたい人だけをアプリケーションにバインドする。
- 既存ユーザーとは `sub` → メールアドレスの順で紐付く。該当がなければ新規作成する。
- `dedications-admin` か `myouou-admins` グループに入っていれば管理者。サインインのたびに `is_admin` を Authentik のグループで上書きする。
- 本番はサーバの `/etc/dedications/authentik.env` に 2 つの値を書き、`dedications.service` の drop-in (`/etc/systemd/system/dedications.service.d/authentik.conf`) に `EnvironmentFile=/etc/dedications/authentik.env` を書いて `daemon-reload` → restart。

## 主な仕様

- 申込入力はサインイン済みユーザーのみ
- FAX 1枚ごとに `ページ番号` を付けて登録
- 伝道会は `資料/伝道会番号.csv` の新コードで選択
- 新コードは2桁以上の入力で候補を絞り込み表示
- 申込書の種類は3種類
  - 八大明王如意棒代理奉納
  - 三會龍華之御柱代理奉納
  - 三期滅劫之霊木代理奉納
- 本数と金額はページ単位で自動合計表示
- 入金済チェックあり

## テスト

```bash
bin/rails test
```

`mise` 経由なら `mise run test` でも実行できます。

## 自動デプロイ

**運用終了につき CI ワークフローは無効化済み。push してもデプロイされない。** 以下は当時の手順。

`main` への push で GitHub Actions から本番デプロイできます。

前提:

- サーバ配置先: `/home/admin/dedications` (nspawn コンテナ)
- systemd サービス: `dedications.service`
- サーバ上で `sudo systemctl restart dedications.service` が通ること

SSH ポートは公開していない。runner は `tailscale/github-action` で tailnet に一時参加 (`tag:ci`) し、`admin@showway-t4g.tailb46b1.ts.net` の `65522` 番へ SSH する。構成は liberation と同じ。

必要な GitHub Secrets:

- `TS_OAUTH_CLIENT_ID` / `TS_OAUTH_SECRET`: Tailscale OAuth client (Auth Keys の Write、タグ `tag:ci`)
- `EC2_SSH_KEY`: CI 専用 SSH 秘密鍵 (ed25519、コメント `dedications-ci`)。公開鍵はコンテナの `admin` の `~/.ssh/authorized_keys` に登録してある

デプロイ処理本体は `scripts/deploy.sh` です。

### 伝道会CSVの本番反映

`main` への deploy 時に `bin/rails congregations:import` が自動実行されるので、
`資料/伝道会番号.csv` の更新は通常のデプロイで本番DBの `congregations` に反映されます。

手動で再実行したいときは本番サーバで次を実行します。

```bash
cd /home/ubuntu/dedications
RAILS_ENV=production bin/rails congregations:import
```
