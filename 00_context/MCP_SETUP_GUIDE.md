# MCP連携 セットアップガイド

各ツールの接続手順をまとめたガイドです。

---

## 1. GitHub（gh CLI）

### 手順
1. GitHub CLIのインストール（環境によって異なる）
   ```bash
   # Ubuntu/Debian
   sudo apt install gh
   # macOS
   brew install gh
   ```
2. 認証
   ```bash
   gh auth login
   ```
   - ブラウザ認証を選択し、GitHubアカウントでログイン
3. 接続テスト
   ```bash
   gh repo list
   ```

### 状態: 未セットアップ（gh CLIが未インストール）

---

## 2. Playwright（Web自動化）

### 手順
1. MCPサーバーとして利用可能
2. Claude Code設定ファイルに追記済み

### 状態: セットアップ対応中

---

## 3. Google Calendar

### 手順
1. [Google Cloud Console](https://console.cloud.google.com/) にアクセス
2. 新規プロジェクトを作成（または既存プロジェクトを使用）
3. 「APIとサービス」→「ライブラリ」→ Google Calendar API を有効化
4. 「APIとサービス」→「認証情報」→ OAuth 2.0クライアントIDを作成
   - アプリケーションの種類：「デスクトップアプリ」
5. クライアントID・シークレットをダウンロード
6. MCP設定に追記

### 状態: ユーザーのAPI準備待ち

---

## 4. Gmail

### 手順
1. Google Cloud Consoleで Gmail API を有効化（上記と同じプロジェクトでOK）
2. OAuth 2.0スコープに `gmail.readonly` および `gmail.send` を追加
3. MCP設定に追記

### 状態: ユーザーのAPI準備待ち

---

## 5. Google Drive

### 手順
1. Google Cloud Consoleで Google Drive API を有効化
2. OAuth 2.0スコープに `drive.readonly` を追加
3. MCP設定に追記

### 状態: ユーザーのAPI準備待ち

---

## 6. Notion

### 手順
1. [Notion Integrations](https://www.notion.so/my-integrations) にアクセス
2. 「新しいインテグレーション」を作成
3. インテグレーション名を入力（例: AI経営管理）
4. 必要な権限を選択:
   - コンテンツの読み取り
   - コンテンツの挿入
   - コンテンツの更新
5. Internal Integration Tokenをコピー
6. 接続したいNotionページ/DBで「コネクト」からこのインテグレーションを追加
7. MCP設定に追記

### 状態: ユーザーのAPI準備待ち

---

## 7. Circle Back

### 手順
- Circle BackのMCPサーバーの有無を確認中
- 公式MCPがない場合、APIを利用したカスタム連携を検討

### 状態: 調査中

---

## MCP設定ファイルの場所

Claude Codeの設定は以下に保存されます：
- グローバル: `~/.claude/settings.json`
- プロジェクト: `{プロジェクトルート}/.claude/settings.json`
