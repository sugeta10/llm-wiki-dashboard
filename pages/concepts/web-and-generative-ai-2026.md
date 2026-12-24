# 生成 AI 時代の Web の役割（@yoichiro の 2026 年の整理）

> **TL;DR**: Web GDE の @yoichiro が「ウェブは死んだ」「ウェブ技術はもう学ばなくていい」という言説を 6 つの問いに分けて検証したブログ記事。@yoichiro の結論は、終わりつつあるのは「無償クロールと広告クリックの交換」という取引の形だけで、Web は AI エージェントによる発見・権限の委任・確認用 UI・AI が生成したコードの安全な配信を担う基盤へ役割を移している、というものである。

```mermaid
flowchart LR
  B["企業のサイト"] -->|"WebMCP・NLWeb・llms.txt<br/>ツールと文脈を公開"| A["AI エージェント"]
  A -->|"MCP Apps・A2UI<br/>確認用の UI を表示"| C["消費者"]
  C -->|"AP2 の Mandate<br/>購入の意図を署名で証明"| A
  A -->|"探索・比較・予約・購買"| B
```

ブックマークされたのは adamrocker（プロフィールによれば株式会社 GENKEI を起業した Google Developer Experts）の投稿で、本文は「良記事すぎるので Web 開発界隈の方たちは読む価値あり」という趣旨の 1 文とリンクだけである。以下はリンク先の記事の内容で、JP_Google Developer Experts Advent Calendar 2026 の 23 日目として書かれている。著者の @yoichiro は記事の中で、Web GDE であること、過去に LINE Platform の技術リードを務めたこと、自作キーボードのカスタマイズツール Remap を運用していることを述べている。上の図は、4 つの取引形態のうち BtoAtoC の説明を wiki 側で描いたもので、記事の図ではない（記事の図 3 枚は画像で、キャッシュには説明文だけが残っている）。

@yoichiro は、極端な言説に感情で反発するのも煽りに乗るのも生産的でないと書き、何が終わりつつあり、何が新しく標準化され、何が変わらないかを一次情報と技術仕様から分けて見るという方針を取る。記事は 6 つの問いの順に進む。

## 1. 「ウェブは死んだ」は本当か

@yoichiro によれば、この議論の出どころは検索トラフィックを前提にした経済モデルの揺らぎである。The Verge 編集長の Nilay Patel は、AI Overviews や AI Mode の普及で検索エンジンが外部サイトへ訪問者を送らなくなる現象を「Google Zero」と呼んだ。これまでのオープンウェブには「検索エンジンにクロールを許す代わりに、人の訪問と広告収益を得る」という暗黙の約束があり、答えが AI の要約で完結するとこの約束が成り立たなくなる、と @yoichiro は説明する。

@yoichiro 自身の体験として、生成 AI だけで作った Chrome テーマを公開したところ、Chrome ウェブストアへの外部流入の 1 位が Google 検索でなく chatgpt.com（28%）だったことが挙がる。規模は小さいと @yoichiro は断っている。

インフラの面からの対抗策として @yoichiro が挙げるのは Cloudflare の 3 つである（[[companies/cloudflare]]）。

- **AI Labyrinth**: 悪質なクローラーを AI が生成した無限の迷路に閉じ込める
- **Pay Per Crawl**: 長く使われてこなかった HTTP 402（Payment Required）を使う従量課金
- **AI Crawl Control**: クローラーをきめ細かく制御する

2025 年 9 月には、米国司法省との広告技術をめぐる反トラスト法訴訟で、Google 自身の提出書面に「オープンウェブはすでに急速に衰退している」と書かれていたことが報じられた。@yoichiro によれば Google は後日、オープンウェブ上のディスプレイ広告市場を指した表現だと釈明している。

@yoichiro の見方では、いまは新しい取引のルールをプロトコルとして書き直している時期である。例として、HTTP の Content-Usage ヘッダなどで学習や検索利用への意思表示を標準化する IETF AI Preferences WG の草案と、商用ライセンスと対価のルールをプログラムが読める形で書く RSL（Really Simple Licensing）が挙がる。ルールが成り立たなくなったら新しい標準を作ることを、Web は 30 年間繰り返してきたと @yoichiro は書く。

## 2. 「もう人間は Web ページを見ない」は本当か

検索して 10 個のタブを開き、価格を比べてフォームに入力する作業が AI に置き換わることは @yoichiro も認める。そのうえで @yoichiro は、企業と人のあいだに AI エージェント（A）が入る 4 つの取引形態を前提に考える必要があると述べ、次の表を示す（表は記事からの転記）。

| パターン | A（AI エージェント）が担うこと | Web の主役になる役目 | 関連する主要 Web 技術・標準 |
| --- | --- | --- | --- |
| BtoAtoC | 消費者の代理で探索・比較・予約・購買 | AI が直接やり取りできる店頭 ＋ 最終確認の安全なオンデマンド UI | WebMCP, NLWeb, llms.txt, MCP Apps, A2UI, AP2 |
| BtoAtoB | 企業間の調達・連携・業務自動化 | 権限委任（認可）・権限境界の心臓部 ＋ 監査・承認の管理画面 | OAuth 2.1 (PKCE/OBO), OIDC, MCP, A2A, Web 管理コンソール |
| BtoAtoBtoC | B1→B2 間の仕入れ・編成・最適化 | C 向けブランド・リッチ UX の主戦場 ＋ B1 の権利・課金プロトコル | Generative UI, PWA, IETF aipref, RSL, HTTP 402 |
| BtoBtoAtoC | B2 のサービスを C へ届ける最終接点 | B1 による AI 対応の標準提供基盤 ＋ 4 者間の信頼チェーン | AP2 Mandate, OAuth/VC, WebMCP/MCP Apps 基盤, ブラウザサンドボックス |

各パターンについて @yoichiro が挙げる技術は次のとおりである。

- **BtoAtoC**: WebMCP（`navigator.modelContext`）は、サイトが関数と JSON スキーマを「ツール」としてブラウザ経由で AI エージェントに公開する仕組みで、スクリーンショットの解析や DOM のスクレイピングに頼らずに済む。W3C Web Machine Learning CG で策定が進み、Chrome 149 から Origin Trial が始まっていると @yoichiro は書く。ほかに R.V. Guha が Microsoft で提唱する NLWeb、Jeremy Howard が提唱する llms.txt、Google Cloud が発表した決済の AP2（暗号署名付きの Mandate で消費者の購入意図を証明する）が挙がる
- **BtoAtoB**: 静的な API キーを AI に渡す設計は、プロンプトインジェクション 1 回で破られる。そのため OAuth 2.1 と PKCE、Token Exchange、On-Behalf-Of、OIDC で「誰の権限で、どの AI が、どこまで操作できるか」を制御する。@yoichiro によれば、MCP の認可では 2026 年 7 月の仕様改訂で Dynamic Client Registration が非推奨になり、HTTPS の URL を `client_id` として扱う Client ID Metadata Documents へ移った。`/.well-known/` によるディスカバリと OAuth による認可という基礎は変わっていない。A2A でも `/.well-known/agent-card.json` と OAuth / OIDC が使われる。実行が自動化されるほど、監査ログ・上限ポリシー・高額発注の承認を担う Web の管理画面が重要になると @yoichiro は述べる
- **BtoAtoBtoC**: 仲介事業者と消費者の接点では、ブランド体験と Generative UI の表示先であり続ける。データ提供元の権利は IETF aipref や HTTP 402 で守る方向が探られている
- **BtoBtoAtoC**: 中小の事業者が AI 向けの標準すべてに個別対応するのは負担が大きい。決済・EC・CDN などの基盤企業が WebMCP・AP2・MCP Apps への対応をまとめて提供する形になるのではないか、と @yoichiro は予想する

## 3. LINE ミニアプリと MCP Apps に共通する構造

@yoichiro は、チャット越しに AI を使う時代の Web UI を考える例として、LINE ミニアプリと LIFF を挙げる。LINE や WeChat のようなスーパーアプリは、セキュリティとアプリストアの規約のため、他社のネイティブバイナリをアプリ内で直接動かせない。OS に依存せず、インストールが要らず、安全に隔離できる技術として Web（WebView と HTML/CSS/JS）が選ばれてきた、と @yoichiro は説明する。

この「サービスの中で他社の Web アプリを動かす」構造が、生成 AI によって 2 つの方向へ広がっていると @yoichiro は書く。

1. **AI チャットが新しいスーパーアプリになる**。OpenAI が 2025 年 10 月に発表した Apps in ChatGPT / Apps SDK と、Anthropic・OpenAI・コミュニティが策定し 2026 年 1 月に正式リリースされた MCP Apps（SEP-1865）により、ChatGPT・Claude・VS Code などの会話の中に他社サービスの UI が iframe sandbox として描画されるようになった。ホストごとの独自 SDK から、複数の AI ホストで動くオープンな標準へ移った点を @yoichiro は大きな転換と評価する（仕組みの詳細は [[concepts/generative-ui]] と [[tools/claude-mcp]]）
2. **既存のスーパーアプリの中に AI エージェントが入る**。LINE ヤフーは Agent i をトークルームやグループトークへ展開し、LINE Developers は 2025 年 12 月に Markdown / llms.txt の提供と LINE Bot MCP Server の公開を進めた。吹き出しで表しきれない操作は LIFF や LINE ミニアプリへつなぐ構成が主流だと @yoichiro は書く

@yoichiro は 2 つを次の表で並べる（表は記事からの転記）。

| 構成要素 | 従来のスーパーアプリ型 BtoBtoC（例：LINE Platform） | AI 時代のミニアプリ型（BtoAtoC / BtoBtoAtoC） |
| --- | --- | --- |
| ホスト（入口・ID・会話） | LINE アプリ（トーク画面・リッチメニュー） | ChatGPT / Claude / Gemini / エディタ |
| 稼働する他社サービス | LINE ミニアプリ / LIFF（HTML/CSS/JS） | MCP Apps（ui:// HTML/CSS/JS） |
| 安全な隔離境界 | アプリ内 WebView サンドボックス | 厳格な CSP ＋ iframe sandbox |
| ホストとの通信ブリッジ | LIFF SDK（ホスト独自仕様） | postMessage ＋ JSON-RPC 2.0（オープン標準） |

検索窓がチャットや AI エージェントに替わっても、人が最後に納得して操作するための UI はどちらの方向でも Web 技術に収束している、というのが @yoichiro の読みである。

## 4. 「AI は全部クラウドで動く」は本当か

@yoichiro は、ブラウザ自身が AI の実行基盤になる流れも進んでいると書く。代表は Gemini Nano などをブラウザに組み込む Chrome Built-in AI で、端末上で推論が完結するため、API 課金が無く、遅延が小さく、オフラインで動き、データが外へ出ない。@yoichiro によれば Summarizer・Translator・Language Detector の各 API がすでに安定版で、Prompt API、Writer / Rewriter / Proofreader、テキストをベクトル化する Semantic Embedder API へ広がっている。さらに低い層では、GPU を使う WebGPU（Transformers.js や WebLLM で独自モデルを動かす）と、NPU を使う WebNN API の整備が進む。

@yoichiro は 2026 年 9 月に Semantic Embedder API で付箋ボードのデモを作り、仕様へフィードバックを送った。ブレインストーミングや議事録のように外部のサーバーへ送りたくない情報をブラウザの中だけで分類できることが、オンデバイス AI の価値だと @yoichiro は述べる。

制約も @yoichiro は挙げている。一定のメモリや VRAM と数十 GB 規模の空きストレージが要ること、初回のモデルダウンロードに利用者の明示的な操作が要ること、サンドボックス付きのクロスオリジン iframe からは Permissions Policy の制約で呼べないこと、ブラウザエンジン間の相互運用に課題が残ることである。実務では、対応環境では Built-in AI で処理し、非対応の環境や高度な推論が要る場面ではクラウドの LLM に切り替える設計が現実的だと @yoichiro は考えている。

## 5. AI ブラウザは安全に使えるのか

Perplexity Comet や Chrome と Gemini の統合などにより、ブラウザはログイン済みのセッションを持ったまま複数のタブを横断して操作するエージェントになりつつある。@yoichiro がここで挙げる脅威が**間接プロンプトインジェクション**である。人の目に見えない白文字、HTML コメント、画像内の細かい文字として Web ページに命令を埋め込み、そのページを要約したり操作したりした AI エージェントを乗っ取る。

@yoichiro によれば、Brave のセキュリティ研究チームは 2025 年 8 月と 10 月に、Perplexity Comet に悪意あるページを要約させるだけで、別タブのメールの内容やワンタイムパスコードを抜き取れる脆弱性を実証して報告した。

従来の Web との違いを @yoichiro は次のように説明する。Web は同一生成元ポリシー（SOP）により、あるタブの悪意あるスクリプトがログイン済みの別タブのデータを読めないよう隔離してきた。AI ブラウザでは、エージェント自身が利用者と同等の権限でタブをまたぐため、SOP による隔離の外でデータが運ばれうる。

@yoichiro は、Simon Willison が「致命的な三拍子（lethal trifecta）」と呼ぶ 3 条件を引用する。

- プライベートなデータへのアクセス権がある
- 信頼できない外部コンテンツ（Web ページやメールなど）に触れる
- 外部へデータを送る手段（URL へのアクセスやメール送信など）がある

3 つがそろうと、プロンプトの工夫だけで完全に防ぐことはきわめて難しいと @yoichiro は書く。対策として挙がるのは、Google が Chrome のエージェント機能向けに示した 3 層の防御である。

- **Agent Origin Sets**: エージェントが触れるオリジンをタスクに関係するものに限る
- **User Alignment Critic**: Web ページの中身を見せない別のモデルに、実行しようとしている操作が利用者の元の依頼からずれていないかを確認させる
- **User Confirmations**: 決済や認証情報の扱いのような高リスクの操作では、必ず人が確認する

## 6. 「AI 時代のアプリ配信は変わる」のか

@yoichiro が「この記事で最も伝えたい」と書く節である。@yoichiro の主張は、ハードウェアにも OS にも依存せず、もっとも安全にアプリケーションを届けられる基盤は Web だけだ、というものである。AI が生成するコードは本質的に信頼できないコードであり、それが急増する時代には、30 年かけて作られたブラウザのサンドボックスが代わりのない基盤として評価し直されている、と @yoichiro は書く。

根拠として @yoichiro が挙げる人と事例は次のとおりである。

- **Paul Kinlan（Google Chrome の DevRel リーダー）**: 2026 年 1 月の記事「The browser is the sandbox」で、この 30 年間、利用者が URL をタップした時点で出どころの分からない敵対的なコードを安全に実行するためのサンドボックスを作ってきたと述べた。Kinlan は Docker や VM を起動する代わりにブラウザの中で AI エージェントを動かすプロトタイプ Co-do を公開した。許可したフォルダだけに限る File System Access API、コードを実行する WebAssembly と Web Workers、通信を制御する CSP とサンドボックス化 iframe の 3 層でできている
- **Simon Willison**: Kinlan の記事を自分のブログで取り上げた。2025 年 12 月には、LLM を使って 150 個以上の単一ファイルの HTML/CSS/JS ツールを作った知見を公開している
- **Alex Russell（PWA の提唱者）**: インストール時に広い OS 権限を得るネイティブバイナリと違い、Web は完全に隔離された状態から始まり、必要な機能だけを実行時の明示的な許可で解放する
- **AI 企業自身の選択**: Anthropic の Claude Artifacts、OpenAI の ChatGPT Canvas、MCP Apps は、AI が生成するアプリを全 OS・全デバイスへ届ける手段として、独自のネイティブ実行形式でなく HTML/CSS/JS とブラウザの iframe sandbox・CSP・Site Isolation・postMessage を選んだ。@yoichiro はこれを最大の裏づけと呼ぶ

@yoichiro は境界も明記している。クライアントで UI やアプリを配信して実行する場面ではブラウザのサンドボックスが最適だが、サーバーや OS のレベルでエージェントがシェルコマンドの実行・パッケージ管理・ビルドを行う場面では、Firecracker などの microVM（E2B や Cloud Run Sandboxes など）が主流である。また、コード実行のサンドボックスが強くても、ログイン済みセッションをまたぐエージェント層の間接プロンプトインジェクションには別の防御設計が要る。

## 7. 「ウェブ技術はもう学ぶ必要がない」は本当か

@yoichiro は、この議論を広めた発言として 3 つを挙げる。NVIDIA の CEO Jensen Huang が 2024 年 2 月に「プログラミングを学ぶ必要はない」と述べたこと、Anthropic の CEO Dario Amodei が 2025 年 3 月に「3〜6 か月以内に AI がコードの 90% を書く」と予測したこと、Andrej Karpathy が 2025 年 2 月に Vibe Coding を提唱したことである（[[concepts/vibe-coding]]）。

@yoichiro 自身もほとんどコードを手書きしなくなったと書き、構文を暗記して手で打つスキルの価値が下がったことは認める。そのうえで @yoichiro は、実務者の反論を 3 つ引用する。

- **Addy Osmani**: AI は 70% までの試作を速く作れるが、残りの 30%（エッジケース・本番品質・保守性）で行き詰まる。生成されたコードの中身を人が把握できなくなる「理解の負債」も生じる。手書きの量が減るほど、設計・検証・判断力・エージェントを束ねる能力が重要になる（理解の負債については [[concepts/critical-thinking-with-agents]] も参照）
- **Yangshun Tay と Den Odell**: 動く試作は数分で作れても、実機での性能・アクセシビリティ・セキュリティ・スケーラビリティに最終責任を持てるのは、Web の基礎を理解しているエンジニアだけである
- **Chrome DevTools MCP**: コーディングエージェントにブラウザの DOM・Console・Network・Lighthouse を直接つなぎ、自分で検証を繰り返させる開発が現実になった。ただしエージェントが集めたネットワークエラー・レイアウトシフト・CSP 違反の原因を解釈して方針を決めるには、人が Web プラットフォームを理解している必要がある

@yoichiro の結論は、HTML/CSS/JS の文法の暗記と手打ちの優先度は下がったが、HTTP・DOM・セキュリティ・アクセシビリティ・性能・標準仕様という Web プラットフォームの仕組みを学ぶ価値はこれまで以上に高い、というものである。

## 位置づけ（wiki 側の読み）

この記事は著者が Web GDE として書いたもので、Web の価値を擁護する立場にある。引用される事例は Web に有利なものが中心なので、ネイティブアプリや独自プロトコルが優位な領域の議論は記事からは読み取れない。著者自身が「サーバー側の実行は microVM が主流」と境界を書いている点は、この偏りを自分で補っていると考えられる。

エージェントの実行環境については、Anthropic が Managed Agents の記事で示した「ハーネスとサンドボックスを分ける」という原則と、@yoichiro が書く microVM の節が同じ領域を扱っている（[[concepts/managed-agents-security-principles]]）。@yoichiro の記事はクライアントのブラウザを扱い、Anthropic の記事はサーバーを扱うので、2 つを合わせると信頼できないコードの実行場所の全体が見えると考えられる。

## 観察ログ（未検証）

- 2026-12-23: @yoichiro が公開した Chrome テーマでは、Chrome ウェブストアへの外部流入の 1 位が chatgpt.com で 28% だった。@yoichiro 自身の 1 件の計測で、規模は小さいと本人が断っている
- 2026-12-23: @yoichiro の記述では、WebMCP は Chrome 149 から Origin Trial、MCP の Dynamic Client Registration は 2026 年 7 月の仕様改訂で非推奨。どちらも公式の仕様や告知では確かめていない

## 問い

- この wiki の公開サイトは、AI エージェントに読まれることを前提にしているか。llms.txt の設置や Content-Usage ヘッダでの意思表示は、手間に見合うか
- 公開サイトへの流入元に chatgpt.com などの AI チャットがどのくらい含まれるかを、いまのアクセス解析で確かめられるか
- Claude の Chrome 拡張やブラウザ操作のエージェントを自分の環境で使うとき、致命的な三拍子の 3 条件のうちどれを外しているか
- AI が生成した HTML を wiki の出力として保存して開く運用は、ブラウザのサンドボックスにどこまで守られているか

## 関連

- [[concepts/generative-ui]] — MCP Apps と A2UI を含む、エージェントが UI を生成する方式の整理
- [[tools/claude-mcp]] — MCP の仕様と認可。MCP Apps が正式な拡張になった経緯を扱う
- [[companies/cloudflare]] — AI Labyrinth・Pay Per Crawl を出した企業。エージェント向けの実行基盤も提供する
- [[concepts/vibe-coding]] — Karpathy が提唱した開発スタイル。本ページの 7 番目の問いの出発点
- [[concepts/critical-thinking-with-agents]] — Addy Osmani の理解の負債と検証の議論
- [[concepts/managed-agents-security-principles]] — サーバーでのエージェント実行のセキュリティ原則。本ページのブラウザの議論と対になる
