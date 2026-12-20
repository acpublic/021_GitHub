# GitHubとは
## SSH
```
$ssh-keygen -t ed25519 -C "メールアドレス"
id_ed25519
id_ed25519.pub
```
- GitHubにSSH公開鍵を登録
```
$cat ~/.ssh/id_ed25519.pub
```
- GitHubへの接続確認
```
$ssh -t git@github.com
Hi username! You've successfully authenticated,
but GitHub does not provide shell access.
```

## アプリ
- GitHub Desktop
- GitHub Mobile

## 公開範囲
- 個人
- オーガナイゼーション
- エンタープライズ
- 外部コラボレーター
- インターナル

## 入口
- README
- LICENSE
- CONTRIBUTING

## コピー
- fork
- clone
- template

## タスク管理
- Discussion
- Issue
- Pull Request

## 開発補助
- Actions = 自動化
- Codespaces = クラウド開発環境
- github.dev = 軽量な編集
- Copilot = AI ペアプログラマ

## Projects
- Board
- Table
- Roadmap
- custom fields
- automations
- Projects Insights
- repository Insights
