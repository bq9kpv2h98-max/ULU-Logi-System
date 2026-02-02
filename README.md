# ULU-Logi-System

物流管理システムのログイン機能実装プロジェクト

## プロジェクト構成

```
ULU-Logi-System/
├── frontend/          # Reactフロントエンドアプリケーション
│   ├── public/
│   ├── src/
│   └── package.json
├── backend/           # Node.js/Expressバックエンド（今後実装予定）
└── netlify.toml       # Netlifyデプロイ設定
```

## 技術スタック

- **フロントエンド**: React, Tailwind CSS
- **バックエンド**: Node.js, Express（今後実装予定）
- **デプロイ**: Netlify
- **バージョン管理**: GitHub

## 開発状況

- [x] プロジェクト初期設定
- [x] ログインフォームUI実装
- [ ] バックエンドAPI実装
- [ ] 認証機能実装
- [ ] データベース連携

## ローカル開発

```bash
cd frontend
npm install
npm start
```

## デプロイ

このプロジェクトはNetlifyで自動デプロイされます。
`feature/ULU-1-login`ブランチへのpushで自動的にビルド・デプロイが実行されます。
