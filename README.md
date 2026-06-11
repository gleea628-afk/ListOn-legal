# liston-legal

ListOn アプリの **利用規約・プライバシーポリシー** を GitHub Pages で公開するための **Public 専用リポジトリ** です。

ListOn 本体（`/Users/public1/dev/liston`）は **Private のまま** にできます。

## 公開 URL（Pages 有効化後）

| URL | 内容 |
|-----|------|
| https://gleea628-afk.github.io/liston-legal/ | トップ |
| https://gleea628-afk.github.io/liston-legal/privacy-policy.html | プライバシーポリシー |
| https://gleea628-afk.github.io/liston-legal/terms-of-service.html | 利用規約 |

## GitHub Pages の有効化

1. https://github.com/new で **Public** リポジトリ `liston-legal` を作成（README 等は追加しない）
2. このフォルダから push:

```bash
cd /Users/public1/dev/liston-legal
git remote add origin https://github.com/gleea628-afk/liston-legal.git
git push -u origin main
```

3. **Settings → Pages** → Source: **Deploy from a branch** → **main** / **`/ (root)`** → **Save**

## 原稿の更新

1. ListOn 本体の `docs/legal/*.md` を編集（原稿の本体）
2. 同じ内容をこのリポジトリの `privacy-policy.md` / `terms-of-service.md` にコピー
3. ListOn の `assets/legal/*.md` も同期（アプリ内表示用）
4. このリポジトリに commit & push

## App Store Connect

- **プライバシーポリシー URL**: `https://gleea628-afk.github.io/liston-legal/privacy-policy.html`
