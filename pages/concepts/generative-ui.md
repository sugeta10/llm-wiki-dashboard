# Generative UI

> **TL;DR**: エージェントがユーザーの要求からUIをリアルタイムに「描画」する新しいフロントエンド層。実装は Controlled / Declarative / Open-ended の3パターンに分かれ、制御 vs 柔軟性のトレードオフで選ぶ。

従来のフロントエンドは「デザイナーが描き、エンジニアが作り、ユーザーは出荷されたものを受け取る」固定物だった。Generative UI は、エージェントが「説明する（describe）」のをやめて「見せる（show）」ようにする層である。「テーブルが欲しい」と言えば、テーブルを説明する段落ではなく、実際のテーブルが返る。重要なのは「どう作るか」に唯一解がなく、3つのパターンが存在し、その差が**化粧的ではなくアーキテクチャ的**である点。多くのチームは自分がどれを選んだか自覚しないまま1つを選び、スケール時に各パターン固有の壁にぶつかる（この3パターンの枠組みと「決定でなくドリフトで選ばれる」という診断は @Saboo_Shubham_ の整理）。

## プロトコルスタック（3つの役割分担）

3つのプロトコルがそれぞれ1つの仕事をする：

- **MCP** — エージェントとツールをつなぐ（[[tools/claude-mcp]]）
- **A2A** — エージェント同士をつなぐ（agent-to-agent）
- **AG-UI** — エージェントとユーザーをつなぐ。ストリーミング層で、tool call / A2UIスキーマ / MCP Appイベント / state delta をすべて運ぶ。SSE上を双方向に状態が流れる（ユーザー編集→エージェントが見る、エージェント変更→ユーザーが見る）
- **A2UI** — Googleの仕様。エージェントがUIをスキーマとして発行する。AG-UIの上に乗る

CopilotKit は AG-UI クライアントとしてこのストリームをデコードし、3パターンすべてを同一ランタイムで扱える。

## 3つのパターン（制御⇔柔軟性のスペクトラム）

### Pattern 1: Controlled（フロントエンドがUIを所有）

コンポーネントを事前に作り、ツール名にバインドする。エージェントがそのツールを選ぶと、引数をpropsとしてコンポーネントがチャット内にインライン描画される。フロントエンドのフック1つ、エージェント側コードはゼロ。デザインシステムが主導権を保つ。

- **トークン税**: 登録した全コンポーネントがユーザー発話前からコンテキストに乗る。ツール記述＋JSONスキーマで約400トークン/個 → 25個で毎ターン10,000トークン。リクエストごとに課金される（トークン量は @Saboo_Shubham_ の見積もりで独立検証は未確認）
- **誤選択**: 似たコンポーネントが増えるとエージェントが間違える（円グラフとドーナツグラフはどちらも「割合を示す」）
- **適: 10個以下の高価値フロー・ピクセル精度が要る・必要なUIが確定している場合**。コンポーネント数がユースケースと線形に増えるのが弱点
- **壊れ方の対策**: ツール記述を「視覚（pie chart）」でなく「ユーザー意図（割合の比較を求めたとき）」で書く

### Pattern 2: Declarative / A2UI（エージェントがスキーマを発行）

エージェントがUIを記述するJSONスキーマを発行し、アプリ側のコンポーネントカタログがスキーマノードをReact等にマップする。ツール1つで多数のUI。これは[[concepts/intermediate-notation-pattern]]（中間記法パターン）の一種——エージェントにGUIでなくスキーマ（DSL）を操作させることで、コンポーネントライブラリが増えてもトークンは横ばい（50種でも500種でもエージェントが見る関数は1つ）。

- **カタログが契約**: 許可コンポーネントとprops（Zodスキーマ）を定義。typoがビルドエラーになり空白画面を防ぐ
- **fixed schema vs dynamic schema**: コンポーネントツリーを人間が書きエージェントはデータだけ埋める（fixed）か、二次LLMが会話文脈から毎ターンツリーを生成する（dynamic）
- **インタラクション**: ボタン等はスキーマにactionを持ち、クリックがAG-UI経由でイベントを返す。クリックハンドラ不要
- **トレードオフ**: レイアウトをLLMが所有し、実行ごとに出力がカタログ内で揺れる。法的開示・マーケ面などピクセル配置が厳密に要る場面には不向き
- **適: 作る時間より多くのユースケースがある・トークン経済を気にする段階**。ロングテール（ダッシュボード・結果・フォーム・カード）向け

### Pattern 3: Open-ended（カタログもスキーマもなし）

2つのサブパターン。**MCP Apps**: MCPサーバーがUIサーフェスを公開しエージェントが駆動（Excalidrawの例ではキャンバスの全ピクセルをエージェントが制御）。**Sandboxed HTML**: エージェントが生HTMLを書き、アプリがサンドボックス化iframe内で描画。

MCP Appsの具体的な仕組み（[[tools/claude-mcp]] 公式拡張、Anthropic・OpenAIらが協力して標準化）：MCPツールがUIのURI（`ui://...`）を返す → エージェントがアクセスし、ツールがフルHTML文字列を返却 → エージェントがそのHTMLをチャット内に **iframe** で読み込み描画。チャットとUI間は **`postMessage`** で双方向通信し、UIは **CSPで指定したリソースのみ**にアクセス可能。これは「Sandboxed HTML」をプロトコル化したものに等しく、Open-endedパターンの標準実装と言える。ユーザー向けにも ChatGPT/Claude の地図・写真表示、Apps in ChatGPT（ZOZO/Canva/Spotify等を会話画面から呼び出し）として展開が始まっている。

- **ブランド不整合問題**: スタイル指示はエージェントを自社ブランドに寄せるが保証しない。「火曜はネオブルータリズム、水曜はiOS 4クローン」のように毎回変わり、プロダクトが「真剣に見えない」。著者は主UIとして投入したが1週間で撤退
- **適: 一発限り・使い捨ての可視化（ユーザーが二度と見ない）**。「電子の動きを見せて」等。主サーフェスには絶対に使わない
- **対策**: iframe sandboxは `allow-scripts` と `allow-forms` のみ。`allow-same-origin` は絶対付けない

## 選び方（決定木）

- デザイナーがピクセル精度のモックを持つフロー → **Controlled**
- 多数のカード型・ウィジェットを出荷 → **Declarative**
- 一発・使い捨ての可視化 → **Open-ended**
- 決められない → **Declarative をデフォルト**にし、上位3フローだけ Controlled に格上げ。Open-ended をデフォルトにはしない

> 既に出荷中で迷子なら render tool の数を数える。15を超えていれば Controlled の壁が近い → A2UI 配線を今週始める

## 独立検証と第4パターン（Yusuke Wada）

Hono 作者で Cloudflare DevAdvocate の Yusuke Wada（@yusukebe）は、同一題材（旅行プランナーAIエージェント）で Static / Declarative / Open-ended の3パターンを実装比較して登壇し、@Saboo_Shubham_ とは独立に同じ3パターン分類（コントロール⇔オープンのスペクトラム）へ到達した——枠組みの収斂を示す。Wada の「並べて初めてわかった」所感は3点: ①ストリーミング体験の差は想像以上に大きく、Static のスケルトンローダーは「あると便利」でなく「ないと不安」レベル（Declarative/Open-ended はデータ収集中に待ち時間が生まれる）。②Declarative の「制約された自由」は見た目以上に表現力があり、コンポーネントの並べ方だけで LLM は多様なUIを生成する。③Zod スキーマは制約でなく「契約」として機能する。

Wada はさらに、3パターンに加え「**Dynamic**」を4番目のアプローチとして提案する。AIが React JSX を書き、[[companies/cloudflare]] の Dynamic Workers 上で SSR し、結果を iframe で表示する方式で、Open-ended の Sandboxed HTML と違い React のフル機能（Suspense / Server Components 等）が使える点が差別化になる。Cloudflare の実行環境があって初めて成立する。

## 観察ログ（未検証）

- 2026-06-03 @Saboo_Shubham_: 「2026年に出荷されるインターフェースの一部はエージェント自身がリアルタイムに描く」という予測（大胆に外れうる予測として追跡）

## 問い

- 自分のwikiシステムの HTML出力（UC-2）は事実上 Open-ended パターン。使い捨て可視化に限定すべきという指針と整合しているか
- Declarative/A2UI の「スキーマが契約」という発想は [[concepts/intermediate-notation-pattern]] と同型。wiki の構造化出力にカタログ＝契約の考え方を持ち込めるか
- AG-UI / A2UI / MCP / A2A の4プロトコル分担は本当に普及するか、それともベンダー固有仕様に留まるか

## 関連

- [[tools/claude-mcp]] — Generative UIスタックの「エージェント⇔ツール」層
- [[concepts/multi-agent-patterns]] — A2A（エージェント間連携）の設計パターン
- [[concepts/intermediate-notation-pattern]] — Declarative/A2UIが体現する「GUIでなくスキーマを操作させる」設計思想
- [[design/fastview-design]] — エージェント生成UIにも適用できるUI設計原則
- [[companies/cloudflare]] — Dynamic Workers上でReact SSRするGenerativeUI第4アプローチ「Dynamic」の実行環境
- [[concepts/agentic-data-analytics]] — デジタル庁が行政データのMCP分析でMCP AppsによるチャットUI表示を試作した事例。Open-endedパターンを公共データの分析インターフェースに適用した実装
- [[tools/openai-mcp-extensions]] — MCP Apps の上にチャット欄外の入口を足す ChatGPT 専用拡張
- [[business/software-starving-to-death]] — Andrew Wilkinson の SaaS 終焉論。チャットの中で画面を組み立てる機能を、ソフトウェアがその場で生成される将来の前触れとして挙げる
- [[concepts/web-and-generative-ai-2026]] — Web GDE の @yoichiro による整理。MCP Apps を LINE ミニアプリと同じ「ホストの中で他社の Web アプリを動かす」構造として位置づける
