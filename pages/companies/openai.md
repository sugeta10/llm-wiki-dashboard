# OpenAI

GPT シリーズ・ChatGPT・Codex を開発する AI 企業。AGI の安全な実現を掲げる。

## 主要製品

- **GPT シリーズ** — LLM フラグシップモデル（[[models/gpt-5-6]]・[[models/gpt-5-5]] 等）。GPT-5.6からは数字が世代・Sol/Terra/Lunaが永続能力ティアという命名体系に移行
- **ChatGPT** — 一般向け AI チャットサービス
- **[[tools/openai-codex]]** — コード生成・エージェント実行プラットフォーム
- **[[tools/openai-mcp-tunnel]]** — Secure MCP Tunnel: プライベートMCPサーバーをファイアウォール開放なしでOpenAI製品に接続

## OpenAI Deployment Company（DeployCo）

2026年5月、企業向け AI 導入を専門とする **OpenAI Deployment Company**（通称 DeployCo）を設立。

### 概要

- **目的**: 企業が日常業務の最重要ワークフローに AI を組み込むのを支援
- **主力**: **[[concepts/forward-deployed-engineer|FDE（Forward Deployed Engineers）]]** — 先端 AI 導入専門エンジニアを企業内に常駐派遣
- **資本規模**: 初期投資 **$40 億超**
- **株式**: OpenAI が過半数出資・支配（顧客は OpenAI と DeployCo をシームレスに利用可能）

### Tomoro 買収

設立と同時に **Tomoro**（エンタープライズ AI コンサル・エンジニアリングファーム）の買収に合意。

- Tesco・Virgin Atlantic・Supercell 等でリアルタイム AI システムを構築した実績
- 約 **150 名**の FDE・デプロイメントスペシャリストを即日獲得

### パートナーシップ（19社）

**リード**: TPG  
**共同リード**: Advent / Bain Capital / Brookfield  
**創設パートナー**: Goldman Sachs / SoftBank Corp. / Warburg Pincus / WCAS / BBVA 等  
**コンサル・SI**: Bain & Company / Capgemini / McKinsey & Company

### 典型的なエンゲージメント

1. AI が最大価値を生む領域の診断
2. 顧客リーダーシップと優先ワークフローを選定
3. FDE が組織内部で設計・構築・テスト・デプロイ
4. OpenAI モデルを顧客データ・ツール・業務プロセスに接続

### 戦略的意図

「API を売るだけ」から「AI 導入を直接実行」へのシフト。フロンティアモデルの開発元として次世代モデル・デプロイパターンを先行把握し、それに合わせてシステムを設計できる優位性を持つ。

→ [[business/ai-vertical-integration]] に AI 企業の垂直統合戦略の分析あり

## Anthropic との並走

[[companies/anthropic]] も同時期に Blackstone・Hellman & Friedman・Goldman Sachs と組んで企業向け AI サービス会社を設立。両社ともモデル開発から導入支援への垂直統合を進めている。

## 関連

- [[models/gpt-5-5]]
- [[models/gpt-6-astra]]（新世代モデル。Codex チームがスキル・AGENTS.md 指針の前提に置く。発表本体・価格・ベンチマークは未収集）
- [[models/gpt-6-1-sol]]（DevDay 発表の新モデル。@umiyuki_ai の紹介では Astra 並みの性能を 1/5 の価格。実数は未収集）
- [[tools/openai-dots]]（DevDay 発表のクラウド常駐バックグラウンドボット。Pro で利用可・@umiyuki_ai の要約で「OpenAI 版の GrokBot」）
- [[tools/openai-codex]]
- [[business/ai-vertical-integration]]
- [[companies/anthropic]]
- [[concepts/forward-deployed-engineer]]
- [[companies/apple]]（WWDC26: XcodeのコードAI生成でChatGPTが選択可能）
- [[models/jev]]（ChatGPTの共同発明者を名乗る@CompleteSkepticが、チャットモデルの延長とは別系統として発表した新型フロンティアモデル。OpenAIとの現在の関係は未確認）
- [[tools/openai-mcp-extensions]]（ChatGPT の自社機能と同じプラットフォームを外部プラグインに開放する MCP 拡張）
- [[business/chatgpt-plan-api-credits]]（ChatGPT Pro/Business 契約者に OpenAI API の月次クレジットを付ける施策。Anthropic の Max/Team 向け施策の3週間後に同額・同条件で開始）
- [[tools/chatgpt-sites]]（ChatGPT／Codex に説明するだけでサイト・アプリを作って公開するホスティング機能。Plus・Pro・Business・Enterprise で利用可、2026 年末までホスティング無料、2027-01-01 から計測課金）
- [[models/gpt-live-1-1]]（フルデュプレックス音声モデル GPT-Live の改訂版。言語をまたぐ訛りと声の一貫性・文字起こし精度を改め、WebRTC セッションの待機を $0.02/分 で課金する standby を追加。2026-11-19 API 提供開始）
- [[business/openai-openworks]]（地域の AI 専門家に資金を出し、小規模事業者を無償で手伝わせるプログラム。2026-11-23 発表、最初の Partner を募集中）
