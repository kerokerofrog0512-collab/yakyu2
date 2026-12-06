# 野球人生スロット｜同い年の高校球児4万1千人の1人になる

確率は現実どおり。小1から高3まで12回スロットを回して、あなたの野球人生を1分で体験できるWebアプリです。プロになれるのは330人に1人——あなたは同い年の高校球児4万1千人の中で何位まで行けるか。

👉 **公開版**: https://yakyu-slot.pages.dev/

## 概要

- 小学1年生から高校3年生まで、12回のスロット抽選で野球人生をシミュレート
- 確率は実際の統計データ（NPB競技会議所の中学生・高校生野球人調査など）に基づいて設計
- 完全にスタンドアローンな**単一HTMLファイル**（CSS / JavaScriptすべて内蔵）

## セットアップ

ビルド作業は不要です。リポジータをクローンして `index.html` をブラウザで開くだけです。

```bash
git clone https://github.com/<あなたのユーザー名>/yakyu-slot.git
cd yakyu-slot
# そのまま index.html をブラウザで開く、またはローカルサーバーを起動:
python3 -m http.server 8080
# → http://localhost:8080 にアクセス
```

## ファイル構成

```
.
├── index.html   # アプリ本体（HTML + CSS + JS すべて内蔵）
├── README.md    # このファイル
├── LICENSE      # MITライセンス
└── .gitignore
```

## GitHub Pages で公開する場合

1. リポジータの **Settings → Pages**
2. **Source: Deploy from a branch** → Branch: `main` / フォルダ: `/ (root)` → Save
3. 数分後 `https://<ユーザー名>.github.io/yakyu-slot/` で公開されます

※ `index.html` 内のOGP画像等は `https://yakyu-slot.pages.dev/assets/` の絶対URLを参照しています。独自ドメインや別ホスティングで運用する場合は、必要に応じて相対パスに書き換えてください。

## 参考データ

- NPB競技会議所「中学生・高校生野球人調査」: https://npb.jp/kyogikai/jhs_survey_2025.pdf
- NPB キャリア支援: https://npb.jp/npb/careersupport2026_1.html

## ライセンス

[MIT License](LICENSE)
