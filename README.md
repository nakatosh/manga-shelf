# Manga Shelf PWA

`manga-viewer-v15.html` をベースにした PWA（Progressive Web App）一式です。

## ファイル構成
- `index.html` - 本体（PWAメタタグ・Service Worker登録を追加済み）
- `manifest.json` - ホーム画面追加時のアプリ情報
- `sw.js` - Service Worker（アプリ本体のキャッシュ & CDNのオフラインフォールバック）
- `icons/icon.svg` - アプリアイコン

## 確認・公開方法
PWA（Service Worker）は `file://` 直開きではなく、**HTTPS** または **localhost** で配信すると有効になります。

### 1. ローカルで確認（PC）
```bash
python3 -m http.server 8000
```
ブラウザで `http://localhost:8000` を開きます。

### 2. スマホで「ホーム画面に追加」する
以下のいずれかの静的ホスティングにフォルダの中身をそのまま置くと、HTTPS URLが発行されます。
- GitHub Pages
- Cloudflare Pages
- Netlify

スマホの Chrome / Safari で発行された HTTPS URL を開き、メニューから **「ホーム画面に追加」** または **「アプリをインストール」** を選択してください。
