# OpenClaw インストールガイド

## OpenClawとは

OpenClaw（旧称: MoltBot / ClawdBot）は、**セルフホスト型のパーソナルAIエージェント**です。GitHub上で68,000以上のスターを獲得し、2025年12月以降急速に普及している注目のオープンソースプロジェクトです。

従来のチャットボットとは異なり、OpenClawは**常時稼働するデーモン**として動作し、あなたのローカルシステムやメッセージングプラットフォームと連携して、自律的にタスクを実行します。

### 主な特徴

| 特徴 | 説明 |
|------|------|
| **マルチチャネル対応** | WhatsApp、Telegram、Discord、Slack、Signal、iMessage、Microsoft Teams、Google Chatなど、普段使っているメッセージングアプリからAIに指示を出せる |
| **システムアクセス** | シェルコマンドの実行、ファイルの読み書き、ブラウザ自動操作、cronジョブのスケジューリングが可能 |
| **永続メモリ** | 会話履歴や個人設定をローカルに保存し、長期的なコンテキストを維持。使い込むほど「あなた専用」のアシスタントに成長 |
| **自己拡張機能** | 必要に応じて新しいスキル（プラグイン）を自律的に作成・追加できる |
| **プライバシー重視** | すべてのデータはローカルに保存。クラウドモデル（Anthropic、OpenAI等）または完全ローカルモデル（Ollama）を選択可能 |
| **音声対応** | Voice Wake機能により、macOS/iOS/Androidで音声による常時会話が可能（ElevenLabs連携） |

### できること・活用例

#### 個人の生産性向上
- **メール管理**: 受信トレイの整理、返信の下書き作成、スレッドの要約、定型メールへの自動返信
- **スケジュール管理**: 会議の予約、空き時間の確認、リマインダー設定、チャットからのカレンダー操作
- **デイリーブリーフィング**: GmailとGoogleカレンダーを要約した朝のレポートを自動生成

#### 開発者・技術者向け
- **自動デバッグ**: ログ監視、エラー検出、よくあるバグの自動修正
- **DevOps自動化**: コードのデプロイ、サーバー管理、CI/CDパイプラインの実行
- **GitHub連携**: Issue管理、PR作成、コードレビューの補助

#### スマートホーム・IoT
- **Raspberry Piでの運用**: スマートホームのハブとして24時間稼働
- **デバイス自動検出**: ネットワーク上のHomePodなどを発見し、制御スキルを自律的に構築
- **ヘルスデータ連携**: WHOOP等のウェアラブルデバイスから日々のインサイトを取得

#### 旅行・予約
- **フライト管理**: 次のフライトを検索し、自動チェックイン、座席指定まで実行
- **レストラン予約**: OpenTable、Resy、または電話でのAI予約

#### コンテンツ制作
- **メディア制作**: TTS、文字起こし、ブラウザ操作、SNS投稿を組み合わせたワークフロー
- **動画生成**: Sora 2との連携によるUGCスタイルの動画自動生成

### 対象ユーザー

OpenClawは以下のようなユーザーに最適です：

- **開発者**: 24時間稼働するデジタルアシスタントが欲しい方
- **起業家・個人事業主**: メール仕分け、クライアント対応の自動化を求める方
- **コンテンツクリエイター**: SNS投稿のスケジューリングを効率化したい方
- **ホビイスト**: スマートホームツールを自作しながらデータをローカルに保持したい方

---

## 前提条件

### システム要件

| 項目 | 要件 |
|------|------|
| **Node.js** | バージョン 22 以上 |
| **メモリ** | 最小 1GB RAM（推奨 4GB） |
| **対応OS** | macOS, Linux, Windows (WSL2経由) |
| **ポート** | 18789（Control UI用） |
| **スワップ** | VPSで2GB RAM未満の場合は4GBスワップファイル推奨 |

### 事前確認

```bash
# Node.jsバージョン確認
node --version
# v22.x.x 以上であることを確認
```

Node.js 22未満の場合は、先にNode.jsをアップグレードしてください。

---

## 作業手順

### 方法1: スクリプトインストーラー（推奨・最速）

OSを自動検出し、Node.jsバージョンをチェックして、オンボーディングウィザードを起動します。

#### Step 1: インストールスクリプトの実行

**macOS / Linux:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

#### Step 2: オンボーディングウィザードの実行

```bash
openclaw onboard --install-daemon
```

`--install-daemon`フラグにより、バックグラウンドサービスとして登録されます（macOS: launchd、Linux: systemd）。

#### Step 3: ゲートウェイ状態の確認

```bash
openclaw gateway status
```

#### Step 4: コントロールUIの起動

```bash
openclaw dashboard
```

ブラウザで `http://127.0.0.1:18789/` にアクセスできます。

### 方法2: NPMグローバルインストール

複数のNodeアプリケーションを実行しているシステムに適しています。

```bash
# npmの場合
npm install -g openclaw@latest

# pnpmの場合
pnpm add -g openclaw@latest

# インストール後、オンボーディング実行
openclaw onboard --install-daemon
```

### 方法3: Dockerデプロイ

分離と再現性を重視する場合に最適です。

```bash
git clone https://github.com/openclaw/openclaw
cd openclaw
./docker-setup.sh
```

Dockerは2つのボリュームをマウントします:
- `~/.openclaw`: 設定と認証情報
- `~/openclaw/workspace`: エージェントのサンドボックス

### 方法4: ソースからのビルド（開発者向け）

最新機能を試したい開発者向けです。

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw

pnpm install
pnpm ui:build
pnpm build

pnpm openclaw onboard --install-daemon
pnpm gateway:watch  # TypeScript変更時に自動リロード
```

---

## 初期設定

### モデルプロバイダーの選択

オンボーディングウィザードで以下から選択できます:

| プロバイダー | 特徴 |
|-------------|------|
| **Anthropic Claude** | 複雑なエージェントタスクに推奨 |
| **OpenRouter** | プロバイダー切り替えが容易 |
| **Google Gemini** | 大規模コンテキストウィンドウ |
| **Ollama（ローカル）** | プライバシー重視（48GB+ VRAM必要） |

### メッセージングプラットフォームの接続

#### Telegram
1. @BotFatherでボットを作成
2. トークンを貼り付け
3. ペアリングコードを承認

#### Discord
1. Developer PortalでMessage Content intentを有効化
2. ユーザーIDを許可リストに追加

---

## 環境変数（オプション）

カスタムインストール場所を指定する場合:

```bash
export OPENCLAW_HOME=/path/to/home           # ホームディレクトリ
export OPENCLAW_STATE_DIR=/path/to/state     # 状態ディレクトリ
export OPENCLAW_CONFIG_PATH=/path/to/config  # 設定ファイル
```

---

## 基本コマンド

```bash
# ゲートウェイ起動（詳細ログ付き）
openclaw gateway --port 18789 --verbose

# メッセージ送信
openclaw message send --to +1234567890 --message "Hello from OpenClaw"

# エージェントとチャット（拡張推論モード）
openclaw agent --message "Ship checklist" --thinking high

# ヘルスチェック
openclaw doctor

# リアルタイムログ確認
openclaw logs --follow
```

---

## トラブルシューティング

| 問題 | 解決策 |
|------|--------|
| ゲートウェイが応答しない/"0 tokens used" | `openclaw gateway restart`を実行し、APIキーを確認 |
| "RPC probe: failed" | ポート18789がブロックされている。`sudo lsof -i :18789`で競合を確認 |
| "Access not configured" | ユーザーIDが許可リストにない。ペアリング承認コマンドを実行 |
| Docker EACCES エラー | `sudo chown -R 1000:1000 ~/.openclaw`でパーミッション修正 |

---

## 利用上の注意点

OpenClawはGitHub上で68,000以上のスターを獲得し、活発にメンテナンスされているオープンソースプロジェクトです。多くのユーザーが日常的に利用しており、一般利用可能なツールとして確立されています。

ただし、**強力なシステムアクセス権限を持つAIエージェント**であるため、以下の点に注意して利用することを推奨します：

### セキュリティのベストプラクティス

| 推奨事項 | 理由 |
|----------|------|
| **分離環境での運用を検討** | VPS、VM、専用マシンでの運用により、万が一の際の影響範囲を限定できる |
| **rootユーザーでの実行を避ける** | 権限昇格のリスクを軽減 |
| **同意モードの活用** | `exec.ask: "on"` を設定し、ファイル書き込みやコマンド実行前に確認を要求 |
| **コミュニティプラグインの検証** | サードパーティ製スキルは信頼性を確認してから導入（Cisco Skill Scanner等を活用） |
| **Control UIの公開制限** | 認証なしでインターネットに公開しない。Tailscale等のVPNを活用 |
| **機密データへのアクセス制御** | 初期設定では機密ディレクトリへの読み取り専用アクセスに制限 |

### なぜこれらの注意が必要か

OpenClawは以下の強力な機能を持つため、適切な設定が重要です：

1. **シェルコマンドの実行**: システム上で任意のコマンドを実行可能
2. **ファイルシステムへのアクセス**: ファイルの読み書き、削除が可能
3. **ブラウザ自動操作**: Webサイトへのログインや操作を自動化可能
4. **自己拡張**: 新しいスキルを自律的に作成可能

これらは正しく使えば非常に強力な生産性向上ツールですが、設定ミスや悪意あるプラグインにより意図しない動作をする可能性もあります。上記のベストプラクティスに従うことで、安全に利用できます。

### Dockerサンドボックス

グループチャットやチャンネルからのメッセージなど、信頼性の低い入力に対しては、Dockerサンドボックス機能を有効にすることで、メインセッションから分離した環境で実行できます。

---

## 参考リンク

- [公式サイト](https://openclaw.ai/)
- [公式ドキュメント](https://docs.openclaw.ai/start/getting-started)
- [GitHub リポジトリ](https://github.com/openclaw/openclaw)
- [リリースノート](https://github.com/openclaw/openclaw/releases)

---

*このガイドは2025年2月時点の情報に基づいています。最新情報は公式ドキュメントを参照してください。*
