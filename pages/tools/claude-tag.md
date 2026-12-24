# Claude Tag（Slackでチームメイトとして働くClaude）

**Claude Tag** は [[companies/anthropic]] が発表した、チームがSlack上でClaudeをメンバーとして扱える機能（公式アカウント @claudeai が2026-06-23に発表）。Slackのワークスペースに人間のメンバーと同じようにClaudeを加え、選んだチャンネルとツールにだけアクセスを与えたうえで、メンションでタグ付けしてタスクを委任する。委任した側は別の作業に集中でき、Claudeはバックグラウンドで非同期に処理を進める。

> 📌 X bookmark: 10,104（2026-06-24 時点）

従来のClaudeは「人間が開いた画面で対話する相手」だったのに対し、Claude Tag は**Claudeを常駐するチームメンバーとして配置する**点が新しい。チャットボットを呼び出すのではなく、ワークフローが流れているチャンネルにClaudeが最初からいて、必要なときにタグ付けで仕事を渡す形になる。

## 仕組み

- **チャンネル単位のアクセス制御**: 管理者・利用者が「どのチャンネルに参加させるか」「どのツールを使わせるか」を選んで付与する。全社一律ではなく、見せたい範囲だけにClaudeを置ける。
- **タグ付けによる委任**: Slackのメンションと同じ操作でClaudeを呼び出し、その場の文脈（スレッドの会話・共有ファイル）を踏まえてタスクを任せる。
- **非同期の作業移譲**: 依頼者は応答を待ち続けず、Claudeが処理する間に別の仕事へ移れる。人に仕事を振るのと同じ感覚でAIに振る、という委任モデル。

Claudeが使う「ツール」へのアクセスは、外部サービスとの接続を担う [[tools/claude-mcp]]（Model Context Protocol）と同じ系譜にある。Claude Tag はその接続レイヤーを、Slackという既存のチームの場に持ち込んだ製品にあたる。

## 含意

- **AIを「相談先」から「同僚」へ**: タスクをチャットで毎回説明し直すのではなく、チャンネルの常駐メンバーに振るUXは、[[concepts/claude-code-task-delegation]] が扱う「人に仕事を委任するようにAIに委任する」という発想をチームコミュニケーションの場に適用したもの。
- **権限のスコープ設計が前提**: チャンネル・ツール単位でアクセスを絞れる設計は、組織でAIエージェントを運用するときの認可・ガバナンス（誰に何を見せるか）が製品レベルで織り込まれていることを示す。

## 問い

- Slack常駐のClaudeに振った非同期タスクの進捗・完了をどう追跡・レビューするか（人間が見落とさない仕組みがあるか）
- チャンネル/ツール単位のアクセス制御は、[[tools/claude-mcp]] の Enterprise-Managed Auth（組織中央での認可）とどう連動するのか
- 自分のwikiワークフロー（ブックマーク→ingest）をSlack常駐Claudeに委任できるか

## 関連

- [[companies/anthropic]]
- [[tools/claude-mcp]] — Claudeが外部ツール・データに接続するためのプロトコル層
- [[concepts/claude-code-task-delegation]] — 人に振るようにAIにタスクを委任する実践
- [[tools/claude-academy]] — Anthropic公式の無料学習サイト。Claude Tag の使い方も製品別トラックの1つとして扱われている
- [[tools/slack-html]] — Slackに1枚のHTMLを添付してアプリ内で展開する使い方。Slack常駐のボットにレポートをHTMLで作らせる発想はClaude Tagにも当てはまると考えられる（未確認）
- [[tools/claude-google-workspace]] — Google Docs・Sheets・Slides に Claude を入れる連携。業務ツールの中に Claude を常駐させる同じ方向の製品
- [[concepts/agent-scale-source-control]] — Anthropic のソース管理チームが Claude Tag で、1コンポーネントの健全性だけを監視する Claude（「superfan」）を Slack チャンネルごとに置いた運用例
- [[tools/openai-codex]] — OpenAI 側の対応物。Slack で @Codex をメンションするとリポジトリに紐づくクラウドタスクが起動する（2026-10 の本人試行は失敗で終了）
- [[concepts/ai-native-engineering-org]] — FurtherAI が ClaudeTag をバグ受付に使う運用例。Slack で誰でも報告でき、重複判定・起票・担当割当まで行い、バグチケットの 60% を起票する（Sashank Gondala・2026-10）
- [[concepts/organizational-ai-gap]] — Ethan Mollick が自分のチームで Tag を使った所感。Claude のチーム内の役割が決まらず混乱したと書き、チームに属し合意した役割を持つ AI を提案する
- [[concepts/boris-cherny-claude-code-workflow-2026]] — Boris Cherny の使い方。プロジェクトを使わない 5% の仕事とルーティンの依頼に Tag を使う
