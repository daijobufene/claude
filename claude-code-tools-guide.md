# Claude Code ツール導入ガイド

あなたのユースケース（ソフトウェアテスト / 経営・ビジネス / デザイン業務）に最適なMCPサーバーを、[【2026年版】Claude Codeを最強にするプラグイン・MCP・ツール総まとめ](https://qiita.com/shatolin/items/ca1810e419fee5fd963b) からピックアップし、安全性を調査した上で導入設定を行いました。

---

## 選定ツール一覧と安全性評価

| ツール | 用途 | 提供元 | 安全性 | 備考 |
|--------|------|--------|--------|------|
| **Playwright MCP** | E2Eテスト・ブラウザ自動化 | Microsoft (公式) | SAFE | Apache-2.0, npm 148万DL超 |
| **Context7** | 最新ドキュメント自動注入 | Upstash | SAFE | MIT, GitHub ★45.2k |
| **Figma Context MCP** | デザインデータ読み込み | GLips (コミュニティ) | CAUTION | GitHub ★11.3k, Figma APIキー必要 |
| **Sentry MCP** | エラー監視・バグトリアージ | Sentry (公式) | SAFE | OAuth認証, getsentry org |
| **Google Analytics MCP** | アクセス解析・KPI | Google (公式) | SAFE | 読み取り専用, GCP必要 |

---

## 1. Playwright MCP（ソフトウェアテスト）

### 概要
Microsoft公式のブラウザ自動化MCPサーバー。Claude CodeからE2Eテストの作成・実行、UIのスクリーンショット取得、フォーム操作などをブラウザ上で自動実行できる。

### 安全性評価: SAFE
- **提供元**: Microsoft公式 ([github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp))
- **ライセンス**: Apache-2.0
- **npm DL数**: 148万超
- **セキュリティ**: DNS Rebinding脆弱性がv0.0.40で修正済み。`file://`アクセスはデフォルトでブロック。ファイルアクセスはワークスペースルートに制限。
- **注意点**: `--allow-unrestricted-file-access`フラグは使用しないこと

### セットアップ
```bash
# プロジェクトスコープで追加（推奨）
claude mcp add playwright -s project -- npx -y @playwright/mcp@latest
```

### 使い方の例
```
# Claude Codeで以下のように指示
「ログインページのE2Eテストを作成して」
「トップページのスクリーンショットを撮って」
「フォームに入力して送信ボタンを押す操作をテストして」
「チェックアウトフローを自動テストして」
```

---

## 2. Context7（全ユースケース共通）

### 概要
ライブラリやフレームワークの最新ドキュメントをプロンプトに自動注入。Claude Codeが古い情報でハルシネーションするのを防止する。

### 安全性評価: SAFE
- **提供元**: Upstash ([github.com/upstash/context7](https://github.com/upstash/context7))
- **ライセンス**: MIT
- **GitHub**: ★45.2k, MCP利用ランキング世界3位
- **セキュリティ**: クエリに機密情報（APIキー、パスワード等）を含めないこと。ドキュメントコンテンツはコミュニティ投稿のため、不審な内容があれば報告可能。
- **通信**: HTTPS経由でmcp.context7.comと通信

### セットアップ
```bash
# ユーザースコープで追加（全プロジェクトで利用可能）
claude mcp add context7 -s user -- npx -y @upstash/context7-mcp

# APIキー付き（レート制限緩和、推奨）
claude mcp add context7 -s user -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

APIキーは https://context7.com/dashboard から無料で取得可能。

### 使い方の例
```
# プロンプトに「use context7」を追加するだけ
「Playwrightの最新APIでE2Eテストを書いて use context7」
「Next.js 15のApp Routerの使い方を教えて use context7」
```

---

## 3. Figma Context MCP（デザイン業務）

### 概要
FigmaデザインデータをClaude Codeに直接読み込ませ、デザインからコードを生成。レイアウト・スタイル情報を最適化して提供。

### 安全性評価: CAUTION
- **提供元**: GLips (コミュニティ) ([github.com/GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP))
- **GitHub**: ★11.3k
- **注意点**: Figma Personal Access Tokenが必要。トークンには読み取り権限のみ付与すること。公式Figma MCPも存在するが、こちらの方がClaude Code向けに最適化されている。
- **代替案**: [Figma公式MCP](https://github.com/mcp/com.figma.mcp/mcp)も利用可能（リモートMCP対応）

### セットアップ
```bash
# Figma APIキーの取得: Figma → Settings → Personal Access Tokens

# プロジェクトスコープで追加
claude mcp add figma -s project -- npx -y figma-developer-mcp --figma-api-key=YOUR_FIGMA_API_KEY --stdio
```

### 使い方の例
```
# FigmaファイルのURLを貼って指示
「このFigmaデザインを元にReactコンポーネントを実装して: https://figma.com/file/xxx」
「このフレームのレイアウト情報を取得して」
「デザインと実装のスクリーンショットを比較して差異を教えて」
```

---

## 4. Sentry MCP（ソフトウェアテスト）

### 概要
Sentryのエラー監視データにClaude Codeから直接アクセス。本番環境のエラー調査・バグトリアージ・修正提案まで一貫して実行可能。

### 安全性評価: SAFE
- **提供元**: Sentry公式 ([github.com/getsentry/sentry-mcp](https://github.com/getsentry/sentry-mcp))
- **認証**: OAuth認証（リモートMCP）/ アクセストークン（ローカル）
- **npm**: @sentry/mcp-server, 週間16.7k DL
- **特徴**: Seer AI統合による自動根本原因分析

### セットアップ

**方法A: リモートMCP（推奨・インストール不要）**
```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
# /mcp でOAuth認証を実行
```

**方法B: ローカル（セルフホスト用）**
```bash
claude mcp add sentry -s project -- npx -y @sentry/mcp-server
# 環境変数 SENTRY_ACCESS_TOKEN を設定
```

### 使い方の例
```
「過去24時間で最も多いエラーを教えて」
「このIssueの根本原因を分析して修正案を出して」
「本番のパフォーマンス問題を調査して」
```

---

## 5. Google Analytics MCP（経営・ビジネス）

### 概要
Google Analytics 4のデータにClaude Codeから自然言語でアクセス。トラフィック分析、KPIトラッキング、レポート生成が可能。

### 安全性評価: SAFE
- **提供元**: Google公式 ([github.com/googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp))
- **アクセス**: 読み取り専用（設定変更不可）
- **認証**: Google Cloud Projectのサービスアカウント
- **前提条件**: GCPプロジェクト、Analytics Data API有効化

### セットアップ
```bash
# 前提: Python + pipx がインストール済み

# 1. GCPでサービスアカウントを作成し、JSONキーをダウンロード
# 2. Analytics Data APIを有効化
# 3. GA4プロパティにサービスアカウントを閲覧者として追加

# MCPサーバーを追加
claude mcp add google-analytics -s user -- pipx run analytics-mcp
```

詳細な手順: [Google公式ガイド](https://developers.google.com/analytics/devguides/MCP)

### 使い方の例
```
「今月のPV数と前月比を教えて」
「コンバージョン率の高いランディングページTOP10を出して」
「過去3ヶ月のユーザー行動レポートを作成して」
「直帰率が高いページを特定して改善案を提案して」
```

---

## ユースケース別おすすめ組み合わせ

### ソフトウェアテスト
| 優先度 | ツール | 主な用途 |
|--------|--------|----------|
| 1 | Playwright MCP | E2Eテスト自動化、UIテスト |
| 2 | Sentry MCP | エラー監視、バグトリアージ |
| 3 | Context7 | テストフレームワークの最新ドキュメント参照 |

### 経営・ビジネス
| 優先度 | ツール | 主な用途 |
|--------|--------|----------|
| 1 | Google Analytics MCP | アクセス解析、KPI確認 |
| 2 | Context7 | 技術調査の効率化 |

### デザイン業務
| 優先度 | ツール | 主な用途 |
|--------|--------|----------|
| 1 | Figma Context MCP | デザイン→コード変換 |
| 2 | Playwright MCP | デザイン実装のビジュアル検証 |
| 3 | Context7 | UIライブラリの最新ドキュメント参照 |

---

## セキュリティベストプラクティス

1. **APIキー・トークンの管理**: `.mcp.json`にハードコードせず、環境変数を使用する
2. **最小権限の原則**: Figma APIキーは読み取り専用、GA4は閲覧者権限のみ付与
3. **スコープの使い分け**: 全プロジェクト共通のもの（Context7）は`-s user`、プロジェクト固有のもの（Playwright, Figma）は`-s project`
4. **MCP Tool Search**: ツール数が増えたら`claude mcp tool-search enable`でコンテキスト消費を最大95%削減
5. **定期的なアップデート**: `npx -y @playwright/mcp@latest`のように`@latest`を指定して常に最新版を使用

---

## 参考リンク

- [元記事: 【2026年版】Claude Codeを最強にするプラグイン・MCP・ツール総まとめ](https://qiita.com/shatolin/items/ca1810e419fee5fd963b)
- [Claude Code MCP公式ドキュメント](https://code.claude.com/docs/en/mcp)
- [Playwright MCP (Microsoft)](https://github.com/microsoft/playwright-mcp)
- [Context7 (Upstash)](https://github.com/upstash/context7)
- [Figma Context MCP (GLips)](https://github.com/GLips/Figma-Context-MCP)
- [Sentry MCP (getsentry)](https://github.com/getsentry/sentry-mcp)
- [Google Analytics MCP (Google)](https://github.com/googleanalytics/google-analytics-mcp)
- [MCP セキュリティリスクまとめ (Red Hat)](https://www.redhat.com/en/blog/model-context-protocol-mcp-understanding-security-risks-and-controls)
