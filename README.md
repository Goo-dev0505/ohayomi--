# おはヨミ

お気に入りのnoteクリエイターの朝活記事を、朝のうちにチェック＆コメントする習慣をつくるPWA

https://hasyamo.github.io/ohayomi/

## 機能

- **クリエイター登録** - noteのURLを貼り付けるだけで自動登録
- **チェックリスト** - 読んだ / コメントした をタップで記録
- **新着判定** - 記事数の変化で NEW バッジを表示
- **日次リセット** - 毎朝5時にステータスを自動リセット
- **並び替え** - 設定画面でクリエイターの表示順を変更
- **アーカイブ** - 一時的に非表示にして後から復帰可能
- **エクスポート / インポート** - JSONファイルでバックアップ・復元
- **PWA対応** - ホーム画面に追加してアプリとして利用

## 技術構成

- Vanilla JS + Vite
- localStorage
- Cloudflare Workers（APIプロキシ）
- GitHub Pages

## まず使ってみる

1. 一覧に追加したいクリエイターのnote URLを登録します。
2. クリエイター名を開いて記事を読み、戻ったら「読んだ」または「コメントした」を記録します。
3. 別の端末へ移すときは、設定からJSONを書き出し、移行先で読み込みます。記録はブラウザごとに保存されます。

## 開発

```bash
npm ci
npm run dev
npm run build
npm run preview
```

`npm run build` は `dist/` を生成します。本番ビルドのベースパスは [`vite.config.js`](vite.config.js) の `/ohayomi/` です。別のリポジトリ名でPagesに配信する場合は、配信先のパスと合わせます。

- [仕様](docs/ohayomi-spec-v03.md)
- [GitHub Pagesの配信設定](.github/workflows/deploy.yml)

## ライセンス

MIT
