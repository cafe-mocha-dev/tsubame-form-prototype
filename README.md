# バス・ハイヤー予約フォーム プロトタイプ

つばめ交通 DX改善プロジェクトのUIプロトタイプです。

## デプロイ方法

### 1. GitHubリポジトリを作成
```bash
# 新しいリポジトリを作成（GitHub上で）
# 例: tsubame-form-prototype
```

### 2. ファイルをプッシュ
```bash
git init
git add .
git commit -m "Initial prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tsubame-form-prototype.git
git push -u origin main
```

### 3. GitHub Pagesを有効化
1. リポジトリの Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `/ (root)`
4. Save

### 4. 完了！
数分後に以下のURLでアクセス可能：
```
https://YOUR_USERNAME.github.io/tsubame-form-prototype/
```

## 含まれるプロトタイプ

1. **ユーザー向け初回申込フォーム** - 4ステップの分岐フォーム
2. **追加ヒアリングフォーム** - 詳細情報入力（ハイヤー/バス）
3. **オペレーター用送信画面** - テンプレート選択＆送信

## 技術スタック

- React 18 (CDN)
- Tailwind CSS (CDN)
- Lucide Icons
- Babel (ブラウザ内トランスパイル)

※ ビルド不要の単一HTMLファイル構成
