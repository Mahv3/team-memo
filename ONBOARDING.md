# オンボーディング手順

team-memo の開発に参加する新メンバー向けのセットアップ手順です。困ったら気軽に Slack の `#team-memo` で質問してください。

## 1. 前提ツール

以下をインストールしておいてください。

- Node.js (v20 以上)
- pnpm (`npm install -g pnpm`)
- Git
- GitHub CLI (`gh`)
- Supabase CLI (`brew install supabase/tap/supabase`)

## 2. リポジトリの取得

```bash
gh repo clone Mahv3/team-memo
cd team-memo
pnpm install
```

## 3. 環境変数の設定

`.env.example` をコピーして `.env.local` を作成し、値を埋めてください。

```bash
cp .env.example .env.local
```

| 変数名 | 説明 | 取得先 |
| --- | --- | --- |
| `SUPABASE_URL` | Supabase プロジェクト URL | Supabase ダッシュボード |
| `SUPABASE_ANON_KEY` | 公開用 anon key | Supabase ダッシュボード |
| `SUPABASE_ACCESS_TOKEN` | CI 用アクセストークン | 管理者に依頼 |

> Supabase の招待が必要な場合は、メンテナにあなたの GitHub アカウントを伝えてください。

## 4. ローカル起動

```bash
pnpm dev
```

ブラウザで `http://localhost:3000` を開いて、メモ一覧が表示されれば成功です。

## 5. 開発の流れ

1. `main` から作業ブランチを切る（例: `add/tag-filter`）
2. 変更をコミットする（コミットメッセージは Conventional Commits 推奨）
3. `gh pr create` で PR を作成し、レビューを依頼する
4. レビュー承認後に `main` へマージ
5. `main` への push で本番デプロイワークフローが起動します（`production` 環境は承認ゲートあり）

## 6. よくあるトラブル

- **`pnpm dev` が起動しない**: Node のバージョンを確認（`node -v`）。v20 未満なら更新してください。
- **Supabase に接続できない**: `.env.local` の値と、自分が Supabase プロジェクトに招待済みかを確認してください。

何か詰まったら遠慮なく聞いてください。ようこそ team-memo へ！
