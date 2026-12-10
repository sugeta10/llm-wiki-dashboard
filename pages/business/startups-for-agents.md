# エージェント向けスタートアップ（Build startups for agents）

@gregisenberg は、**「エージェント向けにスタートアップを作ることが今後10年で最大の機会だ」** と主張する。

核心は捕捉できた第1論点にある。エージェントは [[tools/hermes-agent|Hermes]] のような**ハーネスの中で動く**。そのハーネスが**デフォルトで読み込む／最初に手を伸ばすツール**になれれば「golden」だ、と @gregisenberg は言う。これはデスクトップ時代・モバイル時代に起きたことと同じで、巨大企業を生んだ——というのが論拠。

> 注: このスレッドはブックマーク時点で第2論点以降が途切れており、捕捉できたのは全体テーゼと第1論点のみ。残りは元ポスト（`x.com/gregisenberg/status/2074127490109350221`）を追う必要がある。

プラットフォームの普及期に「標準／デフォルトの座」を取ったツールが不釣り合いに大きな価値を得るのは、OS・ブラウザ・モバイルで繰り返された定石である。@gregisenberg の主張は、AIエージェントとハーネスの時代に同じ窓が開いているという投資テーゼだと考えられる（wiki側の解釈）。ユーザー（人間）に売るのでなく、**エージェントが選ぶ／組み込む対象**としてプロダクトを設計する、という発想の転換がポイントになる。

## 問い

- 「エージェントがデフォルトで手を伸ばすツール」の座は、具体的にどう取るのか（配布・標準化・ハーネスへの組み込み・MCP等のプロトコル準拠）
- 元スレッドの第2論点以降で何が語られたか（機会の類型・具体例）
- [[business/saas-inside-ai-agents]] の「SaaSがエージェント内で使われる」観点と、この「エージェントに使われるために作る」観点はどう噛み合うか

## 関連

- [[business/saas-inside-ai-agents]] — AIエージェントが主作業環境になりSaaSをその中で使う時代へ（Dan Shipper）。需要側と供給側の表裏
- [[concepts/harness-engineering]] — エージェント＝モデル＋ハーネスの全体論。本ポストが名指しする「ハーネス」の設計論
- [[tools/hermes-agent]] — ポスト本文で例に挙がったハーネス（Nous Research製OSSエージェント基盤）
- [[business/ai-agent-era-strategy]] — AIエージェント時代の企業戦略（ToA・Authorize権限設計・器を大きくする思考・梶谷健人）
- [[business/yc-request-for-startups-fall-2026]] — YC公式RFSのMultiplayer AI/A Cloud for Small Softwareが本テーゼの具体形
- [[business/marketing-engineer]] — 同じ Greg Isenberg が「新しいタイプの FDE」と呼んだとされる職種の解説（Kosuke・原典は未確認）
- [[business/software-starving-to-death]] — Andrew Wilkinson の SaaS 終焉論。「エージェントに選ばれるツールを作れ」という助言を気休めと呼び、エージェントは最安の提供者を選ぶか自分でコードを書くと反論する
