# 2027 年までに学ぶ AI エンジニアリングの 20 概念（Avid のカードと Ryōsuke の日本語版）

> **TL;DR**: Avid（@Av1dlive）が「2027 年までに学んでほしい」として出した AI エンジニアリングの概念カード 20 枚を、Ryōsuke（@ryosukeuni）が日本語版の画像 20 枚で「2027年の教養」として紹介した投稿。20 枚はエージェントを長く・多数・安全に動かす仕組みと、その出力を検査する仕組みに集まっていて、各カードに基本概念・押さえるポイント 3 つ・無料資料 3 本・論文 1 本が付く。

投稿の本文は題の 1 行で、中身は画像にある。日本語カードは英語カードと同じ順番・同じ構成で、右下に @Av1dlive の表記が残っている。誰がどう訳したかは投稿に書かれていない。このページの表と箇条は日本語カードの文言の転記で、英語の題と資料名は英語カードから取った。英語カードは 1 枚目だけ全文を読み、残り 19 枚は題と資料名・論文の帯だけを読んだので、2 枚目以降の本文について訳と原文が合うかは確かめていない。資料 60 本と論文 20 本は題と著者名だけがカードにあり、リンクは無い。中身は 1 本も読んでいない。

Avid は自己紹介で AI 製品の共同創業者と名乗り、Ryōsuke は自己紹介で「売上10億規模の会社でAI基盤の構築や運用を担当」と書いている（どちらも本人の申告）。

## 20 枚の一覧

題と副題はカードの転記。

| 番号 | 題（日本語カード） | 英語の題 | 副題 |
|---|---|---|---|
| 01 | エージェント・スウォーム（群れ） | Agent Swarms | 分配と集約 |
| 02 | 継続稼働するエージェント | Persistent Agents | 状態の永続化 |
| 03 | 形式検証 Lean 4・TLA+・Z3 | Formal Verification: Lean 4, TLA+, Z3 | LEAN 4, TLA+, Z3 |
| 04 | 採点器とメタ検証 | Graders & Meta-Verification | 決定的な採点器 |
| 05 | コンピューター操作エージェント（CUA） | Computer Use Agents (CUA) | GUIの認識と操作 |
| 06 | セッション間の連携とA2A | Cross-Session & A2A Coordination | A2Aメッセージ |
| 07 | エージェント用サンドボックス | Agent Sandboxes | マイクロ仮想マシンによる隔離 |
| 08 | 推論時の計算量の拡大 | Test-Time Compute Scaling | 反復推論 |
| 09 | エージェントと実行過程の評価 | Agent Evals & Trajectory Grading | 実行過程の評価 |
| 10 | RLVR・GRPOと過程報酬モデル | RLVR, GRPO & Process Reward Models | 検証可能な報酬 |
| 11 | 継続学習 | Continual Learning | 導入後の学習 |
| 12 | ソフトウェア工場（無人工場） | Software Factories (Dark Factories) | 仕様からPRへ |
| 13 | ハーネスエンジニアリング | Harness Engineering | 周辺の仕組み |
| 14 | 仕様駆動開発と依頼内容の設計 | Spec-Driven / Brief Engineering | 受け入れ条件 |
| 15 | グラフとループの設計 | Graph & Loop Engineering | 制御グラフ |
| 16 | エージェントのスキル（SKILL.md） | Agent Skills (SKILL.md) | SKILL.MD |
| 17 | 自己改善するメモリと知識の蒸留 | Self-Improving Memory & Distillation | 実行履歴の分析 |
| 18 | 長時間稼働時の信頼性 | Long-Horizon Reliability | 目標からのずれ |
| 19 | コンテキストの設計と圧縮 | Context Engineering & Compaction | コンテキストをRAMと捉える |
| 20 | モデルとトークンの振り分け | Model & Token Routing | コストと品質 |

## 各カードの要点

各項は、カードの「基本概念」の要旨と「押さえるポイント」3 つの見出しの転記。ポイントの説明文は書き起こしのキャッシュにある。

### 多数のエージェントを動かし、引き継ぐ（01・02・06）

- **01 エージェント・スウォーム**: 調整役のもとで多数の専門エージェントが並行して働き、共有ボードからタスクを引き受け、統合か裁定でひとつの回答にまとめる。ポイントは「独立した作業だけを並列化する」「共有ボードで分担のルールを明示する」「集団での作業に伴う失敗に備える」。失敗への備えとしてカードは、遅れにタイムアウト、重複作業に重複排除、回答の矛盾に裁定、費用の膨張に予算設定を対応させている。
- **02 継続稼働するエージェント**: 数時間から数日にわたって作業を続け、予定時刻・定例処理・イベントで起動し、異常終了しても直近のチェックポイントから再開する。ポイントは「状態はプロセスの外に保存する」「長時間のループを短い起動の繰り返しに変える」「どの手順も安全に再試行できるようにする」。再試行についてカードは、操作に冪等性を持たせて二重送信や二重払いを防ぐと書く。
- **06 セッション間の連携とA2A**: 共有タスクボードと引き継ぎメモで状態を渡し、エージェント間のメッセージで相手を遠隔起動する。ポイントは「再起動しても引き継ぎ情報が残るようにする」「ボードはエージェント間の共有メモリになる」「A2Aメッセージで離れた相手を起動する」。

### 実行する環境と操作（05・07）

- **05 コンピューター操作エージェント**: 画面を見て次の操作を決め、クリック・文字入力・スクロールを、完了か復旧が必要になるまで繰り返す。ポイントは「グラウンディングで意図を座標に対応付ける」「通常はヘッドレスブラウザで実行する」「個々のクリック以上に復旧の仕組みが重要」。
- **07 エージェント用サンドボックス**: 生成したコードやツール呼び出しを、使い捨ての隔離環境で実行し、ホストのファイル・ネットワーク・機密情報から切り離す。ポイントは「マイクロ仮想マシンはハードウェアの境界で隔離する」「ファイルと通信先を制限する」「スナップショットを取り、必要に応じて戻す」。カードは例として Firecracker、E2B、Modal を挙げる。

### 出力を検査する（03・04・09）

- **03 形式検証**: 機械で検査した証明で、コードや設計が明文化した仕様を満たすかを確かめる。カードは Lean 4 を対話的な証明の検査、TLA+ を設計やプロトコルの検証、Z3 などの SMT ソルバーを論理条件の自動判定と説明する。ポイントは「テストは一部の入力を調べ、証明は全体をカバーする」「難しいのは仕様を正しく書くこと」「仕様から証明、修正までを繰り返す」。
- **04 採点器とメタ検証**: 決定的な採点器はコンパイラ・テスト・証明検査を使い、LLM は自由記述の回答を採点する。メタ検証は採点器自体を評価する。ポイントは「機械的に判定できる検査を優先する」「判定には特有の誤りがある」「採点器自体を検査する」。採点器の検査としてカードは、正解と不正解が判明している事例を与え、決定的な検査の結果と比べる方法を書く。
- **09 エージェントと実行過程の評価**: 最終回答だけでなく、計画・ツール呼び出し・編集までの全過程を採点する。ポイントは「最終回答が正しくても、途中に問題が潜む」「pass@kだけでは信頼性は測れない」「基準データを固定し、繰り返しテストする」。カードは pass@k を「k回のうち一度でも成功したか」、pass^k を「k回すべて成功したか」と定義し、後者が利用者の実感に近いと書く。

### 仕様と処理の流れを決める（12・13・14・15）

- **12 ソフトウェア工場（無人工場）**: エージェントが仕様に基づいて実装しプルリクエストを作る工程が週 7 日・24 時間動き、リリースの可否を自動検証で判定する。ポイントは「入力となるのは仕様」「検証がボトルネックになる」「人は一行ずつの確認よりも成果の評価に集中する」。人の役割としてカードは、仕様を定める・失敗の原因を調べる・マージを承認するの 3 つを挙げる。
- **13 ハーネスエンジニアリング**: 基盤モデルを変えずに周辺の仕組みを改善して信頼性を高める。ポイントは「正しく使いやすいツールを設計する」「再試行には必ず上限を設ける」「状態機械で処理の流れを管理する」。ツールについてカードは、分かりやすい名前・短い出力・型付きエラーの 3 つを挙げる。
- **14 仕様駆動開発と依頼内容の設計**: 一行のプロンプトを、目標・入力・制約・受け入れ条件を記した実行可能な仕様に置き換え、非公開の検査で判定する。ポイントは「何をもって完了とするかを書く」「禁止事項を明記する」「一部の検査は非公開にする」。非公開にする理由としてカードは、タスク自体を解けたのか、提示された例だけを解けたのかが分かると書く。
- **15 グラフとループの設計**: 確率的に動くモデルの呼び出しを決定的な制御フローに組み込み、検証の反復に上限を設ける。ポイントは「グラフの辺に決定的な処理を置く」「すべてのループに上限を設ける」「推測で進めず、上位に引き継ぐ」。引き継ぎ先としてカードは、より高性能なモデルか人を挙げる。

### 文脈・記憶・スキル（16・17・18・19）

- **16 エージェントのスキル**: 特定の仕事の進め方を教える持ち運び可能な手順書で、通常は SKILL.md を含むフォルダーにまとめ、名前だけを先に読み、必要になったときに全文を開く。ポイントは「スキルでコンテキストの肥大化を抑える」「スキルには具体的な手順を書く」「持ち運べるから再利用できる」。
- **17 自己改善するメモリと知識の蒸留**: エージェントが自分の実行履歴を分析し、教訓を記憶の方針やハーネスの規則に移す。ポイントは「実行履歴が学習の手がかりになる」「記録を丸ごと残さず、ルールを抽出する」「変更の効果を測る」。カードは、抽出したルールが改善と言えるのは固定した評価セットで成績が上がった場合だけだと書く。
- **18 長時間稼働時の信頼性**: 数時間の自律実行では小さな誤りが重なり、目標からずれ、最後まで失敗に気づけないことがある。ポイントは「誤りは積み重なる」「チェックポイントで目標を再確認する」「表面化しない失敗を探す」。カードは、エージェントの進捗報告をうのみにせず、ファイルやテスト結果などの実際の状態を確認すると書く。
- **19 コンテキストの設計と圧縮**: コンテキスト枠を RAM と同じく容量に限りのある高コストの資源と捉える。ポイントは「変わらない先頭部分をキャッシュする」「取り除く情報を選ぶ」「圧縮しても制約を失わない」。カードは、要約時も要件・決定事項・未完了のタスクのうち重要な箇所は一字一句そのまま残すと書く。

### モデルの訓練と推論の配分（08・10・11・20）

- **08 推論時の計算量の拡大**: 回答時により多くの計算を行う。カードが挙げる代表例は、多数の候補を並列に生成して検証器で順位を付け直す方法と、同じ重みで推論のステップを繰り返す方法。ポイントは「試行を増やす効果は選別の仕組みがあってこそ」「反復推論では同じモデルを再利用する」「計算量には予算がある」。
- **10 RLVR・GRPOと過程報酬モデル**: カードは RLVR を、正解やテスト合格など検査器が確認できる報酬での訓練、GRPO を、同じプロンプトへの複数の出力を比べて別の価値モデルなしに方策を更新する方法、過程報酬モデルを、推論の各ステップの採点と説明する。ポイントは「検証可能な報酬は抜け道を利用されにくい」「GRPOは独立した価値モデルを必要としない」「過程報酬モデルは各ステップを採点する」。最初のポイントにカードは「検査器が正しく機能する場合に限る」という条件を付けている。RLVR と PRM の正式名称はカードに無い。
- **11 継続学習**: 導入後も新しいデータやフィードバックで能力を更新する。難しいのは、使えていたスキルを知らぬ間に失わずに新しいスキルを加えること。ポイントは「新しい学習が既存のスキルを上書きすることがある」「更新のたびに既存のスキルを再テストする」「可能ならメモリとモデルの重みを分ける」。カードは、多くの場合モデルの重みを更新するよりメモリ・スキル・ハーネスを変えるほうが安全だと書く。
- **20 モデルとトークンの振り分け**: 大量の簡単な作業は高速で低コストのモデルに、難しい判断は最先端モデルに送る。ポイントは「難易度とリスクに応じて振り分ける」「成功したタスクあたりの費用を計算する」「代替手段を用意しておく」。カードは、安価なモデルでも何度も再試行すれば、一度で完了できる高性能なモデルより費用がかかる場合があると書く。

上の 5 つの見出しによる分け方は wiki 側の整理で、カードには区分が無い。

## カードが挙げる資料と論文

資料名は英語カードの転記、括弧は発行元か著者。リンクはカードに無く、中身は読んでいない。

| 番号 | 無料資料 3 本 | 論文 |
|---|---|---|
| 01 | How we built our multi-agent research system（Anthropic Engineering）／AutoGen: multi-agent conversation framework（Microsoft Research）／Building effective agents（Anthropic Engineering） | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation, Wu et al. (2023) |
| 02 | Durable execution concepts（Temporal Docs）／Persistence and checkpointing（LangGraph Docs）／Effective harnesses for long-running agents（Anthropic Engineering） | Generative Agents: Interactive Simulacra of Human Behavior, Park et al. (2023) |
| 03 | Theorem Proving in Lean 4（Avigad, de Moura et al.）／Learn TLA+（Leslie Lamport）／Z3 guide（Microsoft Research） | Lean 4: A Theorem Prover and Programming Language, de Moura and Ullrich (2021) |
| 04 | Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena（Zheng et al.）／Who Validates the Validators?（Shankar et al.）／Your AI Product Needs Evals（Hamel Husain） | Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, Zheng et al. (2023) |
| 05 | Computer use documentation（Anthropic Docs）／OSWorld: benchmarking multimodal agents（Xie et al.）／WebArena: realistic web environment（Zhou et al.） | OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments, Xie et al. (2024) |
| 06 | Agent2Agent (A2A) protocol specification（A2A Project）／Multi-agent orchestration patterns（Microsoft AutoGen Docs）／How we built our multi-agent research system（Anthropic Engineering） | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation, Wu et al. (2023) |
| 07 | Firecracker microVM design（Firecracker Docs）／Secure sandboxing for AI agents（E2B Docs）／gVisor: application kernel isolation（gVisor Docs） | Firecracker: Lightweight Virtualization for Serverless Applications, Agache et al. (2020) |
| 08 | Scaling LLM Test-Time Compute Optimally（Snell et al.）／Let's Verify Step by Step（Lightman et al.）／Chain-of-Thought Prompting（Wei et al.） | Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters, Snell et al. (2024) |
| 09 | tau-bench: tool-agent-user interaction（Yao et al.）／SWE-bench（Jimenez et al.）／Demystifying evals for AI agents（Anthropic Engineering） | tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains, Yao et al. (2024) |
| 10 | DeepSeekMath and GRPO（Shao et al.）／DeepSeek-R1（DeepSeek-AI）／Let's Verify Step by Step（Lightman et al.） | DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models, Shao et al. (2024) |
| 11 | Continual Learning of Large Language Models: A Comprehensive Survey（Wu et al.）／Overcoming catastrophic forgetting（Kirkpatrick et al.）／Voyager: open-ended skill library（Wang et al.） | Overcoming Catastrophic Forgetting in Neural Networks, Kirkpatrick et al. (2017) |
| 12 | SWE-agent: Agent-Computer Interfaces（Yang et al.）／SWE-bench（Jimenez et al.）／Building effective agents（Anthropic Engineering） | SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering, Yang et al. (2024) |
| 13 | SWE-agent: Agent-Computer Interfaces（Yang et al.）／Effective harnesses for long-running agents（Anthropic Engineering）／Building effective agents（Anthropic Engineering） | SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering, Yang et al. (2024) |
| 14 | Spec-driven development guides（GitHub Spec Kit）／Property-based testing（Hypothesis Docs）／SWE-bench（Jimenez et al.） | SWE-bench: Can Language Models Resolve Real-World GitHub Issues?, Jimenez et al. (2024) |
| 15 | LangGraph concepts: graphs and cycles（LangChain Docs）／Building effective agents（Anthropic Engineering）／Reflexion: language agents with verbal reinforcement（Shinn et al.） | Reflexion: Language Agents with Verbal Reinforcement Learning, Shinn et al. (2023) |
| 16 | Agent Skills specification（Agent Skills Docs）／Equipping agents for the real world with Agent Skills（Anthropic Engineering）／Skill authoring best practices（Anthropic Docs） | Voyager: An Open-Ended Embodied Agent with Large Language Models, Wang et al. (2023) |
| 17 | Reflexion: language agents with verbal reinforcement（Shinn et al.）／Voyager skill library（Wang et al.）／Effective context engineering for AI agents（Anthropic Engineering） | Reflexion: Language Agents with Verbal Reinforcement Learning, Shinn et al. (2023) |
| 18 | Measuring AI Ability to Complete Long Tasks（METR）／Effective harnesses for long-running agents（Anthropic Engineering）／Lost in the Middle（Liu et al.） | Measuring AI Ability to Complete Long Tasks, Kwa et al., METR (2025) |
| 19 | Effective context engineering for AI agents（Anthropic Engineering）／Prompt caching（Anthropic Docs）／MemGPT: Towards LLMs as Operating Systems（Packer et al.） | MemGPT: Towards LLMs as Operating Systems, Packer et al. (2023) |
| 20 | RouteLLM: learning to route（Ong et al., LMSYS）／FrugalGPT（Chen et al.）／OpenTelemetry semantic conventions for generative AI（OpenTelemetry） | RouteLLM: Learning to Route LLMs with Preference Data, Ong et al. (2024) |

同じ資料が複数のカードに出る。wiki 側で表を集計すると、最多は「Building effective agents」の 4 枚（01・12・13・15）で、「Effective harnesses for long-running agents」（02・13・18）と「SWE-bench」（09・12・14）が 3 枚ずつで続く。論文の欄では AutoGen（01・06）、SWE-agent（12・13）、Reflexion（15・17）が 2 枚ずつに出る。

## 位置づけ（wiki 側の読み）

以下は wiki 側の読みで、Avid と Ryōsuke の主張ではない。

20 枚の題を見ると、RAG や埋め込みを題にしたカードは無く、モデルの訓練にあたるのは 10 番と 11 番だけで、残りはエージェントの運用と検査の話になっている。同じ「学ぶべき項目の一覧」でも、Suraj Sharma の面接項目をまとめた [[concepts/ai-engineer-interview-30-concepts]] はモデルの基礎・RAG・微調整・推論基盤にも区分を割いていて、範囲の取り方が違うと考えられる。「ハーネスこそが仕事の本体」とする [[concepts/ai-engineer-roadmap]] のほうが今回の一覧に近いと考えられる。

複数のカードに同じ規則が繰り返し出る。ループや再試行に上限を置く規則は 13 番・15 番、エージェントの申告でなく決定的な検査で判定する規則は 04 番・12 番・14 番・18 番、状態をプロセスの外に書き出す規則は 02 番・06 番・19 番に出る。20 個を別々に覚えるより、この 3 つの規則が場面ごとに形を変えて出ていると読むほうが使いやすいと考えられる。

個々のカードは、既存ページの 1 枚ぶんの要約にあたる。

- 12 番の「ソフトウェア工場」は [[concepts/dark-factory-mental-model]] と [[concepts/agent-determinism-techniques]] が扱う。後者で Lauren（@poteto）は「software factory」を意味が拡散した語だとしていて、カードの定義（仕様から PR までが常時動き、自動検証でリリースを判定する）はその語の使い方の 1 つと考えられる。
- 03 番の「難しいのは仕様を正しく書くこと」は、[[concepts/vibe-formal-methods]] の保証範囲のずれと、[[concepts/formal-verification-against-slop]] の業界整理と同じ論点を指すと考えられる。
- 09 番は、[[concepts/agent-eval-techniques-fifteen]] の図に定義なしで出ていた pass@k と pass^k に定義を与えている。04 番と 17 番の「固定した評価セットで比べる」は [[concepts/eval-harness]] の装置にあたる。
- 13 番は [[concepts/harness-engineering]]、14 番は [[concepts/spec-driven-development]]、16 番は [[concepts/claude-skills]]、19 番は [[concepts/context-engineering]] と [[concepts/prompt-caching]]、05 番は [[tools/claude-computer-use]]、20 番の費用の見方は [[concepts/token-management]] が詳しい。

## 問い

- 20 枚のうち、このリポジトリの取り込み処理（launchd で定時起動し状態をファイルに残す作り）に当てはめて点検できるのはどれか？02 番の冪等性と 18 番の「報告でなく実際の状態を確認する」は、すぐ照合できると考えられる。
- wiki にページが無いのは 06 番の A2A、07 番のサンドボックス、08 番の推論時の計算量、10 番の RLVR・GRPO、11 番の継続学習と考えられる。どれから資料を読むか？
- 資料 60 本のうち重複して挙がる 3 本（Building effective agents・Effective harnesses for long-running agents・SWE-bench）は取り込み済みか？未取り込みなら先に読む候補になる。
- 日本語カードの訳語（採点器・過程報酬モデル・依頼内容の設計）は定着した訳か、このカードだけの訳か？

## 関連

- [[concepts/ai-engineer-interview-30-concepts]] — Suraj Sharma の面接 30 項目。モデルの基礎・RAG・微調整まで含む別の一覧
- [[concepts/ai-engineer-roadmap]] — 「ハーネスこそが仕事の本体」とする学習ロードマップ。6 フェーズ 17 週
- [[concepts/harness-engineering]] — 13 番のカードの中身。エージェント = モデル + ハーネスの全体論
- [[concepts/agent-eval-techniques-fifteen]] — Akshay Pachaar の eval 技法 15 個。09 番のカードと pass@k・pass^k が重なる
- [[concepts/eval-harness]] — 固定のテスト質問で変更の前後を比べる装置
- [[concepts/dark-factory-mental-model]] — 12 番のカードが呼ぶ「無人工場」を、仕事の拾い方と人への回し方から扱う記事
- [[concepts/agent-determinism-techniques]] — 「software factory」の語を避け、決定的な仕組みに置き換える Lauren の投稿
- [[concepts/formal-verification-against-slop]] — 03 番のカードの背景にあたる形式検証の業界整理
- [[concepts/vibe-formal-methods]] — 形式手法で利用者が思う保証範囲と実際の保証範囲がずれる問題
- [[concepts/spec-driven-development]] — 14 番のカードの中身
- [[concepts/context-engineering]] — 19 番のカードの中身
- [[concepts/prompt-caching]] — 19 番のカードが挙げるプロンプトキャッシュの仕組み
- [[concepts/claude-skills]] — 16 番のカードが扱うスキルの仕組み
- [[tools/claude-computer-use]] — 05 番のカードが扱う画面操作のエージェント機能
- [[concepts/token-management]] — 20 番のカードの費用の見方に近い、トークン消費の管理
