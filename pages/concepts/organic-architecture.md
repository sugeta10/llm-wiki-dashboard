# Organic Architecture とソフトウェアファクトリーの前提（Lauren Tan・AIE 講演「All Code Is Slop (Except Mine)」）

> **TL;DR**: Grok Bot チーム（SpaceXSI）の Lauren Tan（@poteto）は AI Engineer の講演で、チームが月 11,000 本の PR を revert 率約 0.5% で出せる理由を「ソフトウェアファクトリーの構築は信頼性の問題」として説明した。手段は、コードベース→静的解析→検証→散文→人間レビューの 5 層逆ピラミッドの上層に時間を割くこと、エージェントが自然に正しい方向へ導かれる制約と基盤を整える Organic Architecture、トークンの大半を検証に使うこと、リリースごとに Grok Bot が Cursor Projects を起こしてファジングし修正 PR を自動マージする外側ループ。kaito（@cu30rry_）の日本語まとめ経由で、講演本文の字幕は未収集。

講演が解く問題は、エージェントで誰もが生産性の高いコーディングマシンになれる時代に、品質を維持・向上しながら生産性を劇的に上げる方法をどう見つけるか、である。Lauren の答えは、エージェントを盲目的に信頼するのでなく、エージェントが正しく動くと確信できるよう環境に投資すること、と kaito はまとめる。X 投稿版の 4 層（[[concepts/agent-trust-inverse-pyramid]]）との差分は、静的解析と散文の間に **verification（formal, empirical）** が独立した層として入り 5 層になった点で、講演はこの検証層と、最上層のコードベースをどう整えるか（Organic Architecture）に時間を割いている。

Lauren Tan は X のプロフィールで SpaceXSI の Grok Bot 担当・React Compiler コアチーム・前職 Cursor／Meta／Netflix と名乗る。講演は YouTube の AI Engineer チャンネルに「All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI」として 2026 年 11 月に公開され、長さは 17 分 31 秒。チャンネルの説明文は「月 11,000 PR・revert 率約 0.5%。ソフトウェアアーキテクチャ・lint ルール・自動テスト・ランタイム検証・TLA+ と Lean による形式検証でコーディングエージェントをスケールさせ、Cursor エージェントと pstack がその基盤を信頼できるソフトウェアファクトリーに変える」と要約する。まとめを書いた kaito は日本のソフトウェアエンジニア兼テックリードで、このwikiでは [[tools/grok-bot-essential-bots]] の選者、[[tools/pstack]] の Claude Code 対応の告知者として登場している。kaito 自身の受け取りは「逆ピラミッドが全て」「pstack にはこうした考えが凝縮されているので、使わなくても学ぶ価値がかなり高い」「私の環境もトークンのほとんどが検証に費やされている実感しかない」の 3 点で、講演末尾のまとめを「強固な基盤と優れたオーガニックなアーキテクチャがあれば、不要なコードを価値あるものに変え、品質を犠牲にすることなく、高い品質と速度でリリースできる」と引いている。

## 5 層の逆ピラミッド（添付画像の転記）

| 層 | 画像の記載 | kaito のまとめでの位置づけ |
|---|---|---|
| 1. codebase | good api design, architecture, refactoring | 決定論的。最も時間を割く |
| 2. static analysis | lints, types, compilers, tests, ci | 決定論的 |
| 3. verification | formal, empirical | ランタイム検証と形式検証の 2 系統 |
| 4. prose | rules, skills, AGENTS.md | 自然言語による制約。「AGENTS.md に 1 行足す代わりに決定論的なチェックに置き換えられないか」を考える |
| 5. human review | — | 最も時間を割かない |

X 投稿版では検証（TLA+）は静的解析の例の一つで、スキルは散文の例に含まれていた。講演版は検証を独立させ、散文の例に skills を明示する。

## Organic Architecture（kaito のまとめを転記）

Lauren が Organic Architecture と呼ぶのは、エージェントがコードを生産するときに自然と正しい方向へ導かれるような制約や基盤を整えた設計である。根拠は「コードはエージェントにとって最大の入力」で、回避策・アンチパターン・技術的負債・非推奨コードはすべてエージェントにとって確立されたパターンと見なされ、静かにコピーが広がっていく。コードベースやエージェントに課す制約とガードレールは、エージェントが書く新しいコードが成長するための土台になる。

間違いを決定論的なコードや lint ルールにすれば問題は完全に排除され、レビューで指摘することもなくなる。これを繰り返せばコードレビューで指摘することが 1 つずつ減り、ある時点で何もレビューする必要がなくなり、結果としてほとんどの PR をエージェント自身でマージさせられる、と Lauren は述べる。チームの原則は「エージェントを修正する旅を決定論的なチェックに変える。もしくは、より優れた API 設計・アーキテクチャでコード内の問題を根本から排除する」の 2 択である。

## Markdown の悪用（kaito のまとめを転記）

Lauren は、ドキュメント・コードコメント・ルール・スキルが「正しくないことを正当化するため」に使われるケースがあると述べる。小さい修正に過剰反応して絶対的な制約を作ることもある。チームはコメントの 99% を禁止した。エージェントに「難しい」という理由で正しいことをしないための逃げ道を与えないこと、として、Dune や Grok Bot では根本原因を修正するよう指示するエラーメッセージを表示する lint ルールを実装している。Dune は講演の章題「Dune and enforceable architecture」にも出る名前で、Grok Bot と並べて挙げられていることから同チームの別のコードベースか製品と読めるが、まとめからは確認できない。

## 検証とトークンの投資先（kaito のまとめを転記）

- 検証はエージェントを自立させ、成果物への信頼性を高めるための要素で、Lauren の開発ではコードレビューの工程が「検証用のアーティファクトを確認するもの」になっている
- 最も基本的なのはランタイム検証で、pstack の `/create-verification-skill` がその手段。Feature Map があると「サイドバーのあの機能」という曖昧な言葉でも共通の語彙になる
- トークン使用量のほとんどは検証に費やされる。形式検証は、エージェントがどう動作すべきか・人間の意図や目標を本当に理解しているかを推論する助けになる
- `/statechart` でユーザーの視点から状態マシンを可視化し、動画やスクリーンショットと一緒に確認することでレビューがかなり楽になった

`/create-verification-skill` は [[tools/pstack]] の README に「機能マップつきのプロジェクト固有の verify スキルを生成する」と記載がある。Feature Map と `/statechart` が pstack のスキルかどうかは、まとめからは判別できない。

## 数値と外側ループ（kaito のまとめを転記）

Grok Bot チームは先月 11,000 の PR をリリースし、開発速度が上がっているにもかかわらず PR の revert 率は下がっている。Lauren は、Grok Bot の性能が安定しているだけでなく、ローンチ当初と比べて起動・タイピング・チャット開始などあらゆる指標で高速になっている点を挙げる。

ソフトウェアファクトリーを作る前提は、自動化の前にコードベースを改善することである。lint ルールでアンチパターンを防ぎ、既存パターンを整理し（推奨される書き方を 1 つに絞る）、検証プロセスを強固にする。内側のコーディングループで質の低いコードが生成されるなら、自動化しても質の低いコードが増えるだけで、問題解決により多くのトークンを費やすことになる、と Lauren は述べる。

外側ループとして、チームではリリースのたびに Grok Bot が自動的に新しい Cursor Projects を起動し、アプリとビルド全体にファジングを行い、実際のユーザーのように操作してバグを見つける工程を自動化している。見つかったバグのそれぞれに修正 PR を作り、自動でマージまでする。コードベースが既に洗練されているため PR は既定の状態でも質が高く、追加するプロダクトコードのほとんどは人間の詳細なレビューを必要としなくなってきている、という。

## 他ページとのつながり（wiki 側の推論）

- [[concepts/agent-trust-inverse-pyramid]] の 4 層は「どの層で直すか」を選ぶ道具だった。講演版で検証が独立したことで、散文からの移設先に「静的解析（lint・型）」に加えて「検証（スクリプト化された verify・状態機械）」が明示されたと読める
- [[concepts/agent-era-code-review]]（Anthropic）は「同じ指摘が続いたらスキル・lint・CLAUDE.md という発生源で直す」とし人間承認をリスク別に絞る。Lauren は同じ方向を「指摘がゼロになり自動マージになる」まで押し切る
- [[tools/stripe-minions]] は大量の機械生成 PR を決定論ゲートと人間レビューで止める設計で、Grok Bot の自動マージまで進める外側ループとは人間レビューの置き方が逆になる。Lauren の主張では、違いはコードベースと検証層への投資量で説明される
- [[concepts/ai-coding-loop-formal]]（mizchi）の「仕様の正しさは TLA+ や Z3 で検査」は講演の形式検証（TLA+ と Lean）と同じ層にあり、mizchi が個人の棚卸しで到達した配分を、Lauren はチーム規模の数値で示したと考えられる
- [[concepts/cognitive-debt]] の「説明できないものは出さない」は人間の理解を基準にする。Lauren の「コメントの 99% を禁止」は説明を散文でなく lint・型・検証へ移す主張で、理解の置き場をコードの構造側に寄せている

## 観察ログ（未検証）

- 2026-11-16（kaito まとめ／AI Engineer チャンネルの説明文）: 先月 11,000 PR・revert 率約 0.5%。kaito のまとめには別の見出しに「先月 3,000 件の PR をデプロイ」もあり、何の数か（個人か・別の期間か）は未確認。講演の字幕取得は失敗し本文は未収録

## 問い

- この vault では CLAUDE.md・LESSONS.md が散文層、validate_wiki.py が静的解析層にあたる。検証層（ページの主張をソースと突き合わせる実行可能な検査）に相当するものは何か
- 「コメントの 99% を禁止」は、lint に置き換えられない知識（意図・経緯・却下した代替案）の置き場をどこにするか。コミットメッセージや PR 説明も散文層ではないか
- 外側ループ（リリースごとのファジング→修正 PR 自動マージ）を、コードベースが整う前の組織に先に入れると低品質の増幅になるという主張を受け入れるとして、「整った」と判定する基準は何か。revert 率か、レビュー指摘の件数か

## 関連

- [[concepts/agent-trust-inverse-pyramid]] — 同著者の X 投稿版（4 層）。本ページは verification 層を加えた講演版
- [[tools/pstack]] — 講演で検証層の道具として挙がる `/create-verification-skill` を含む同著者のスキル群
- [[tools/grok-bot]] — 月 11,000 PR を出すチームの製品。@lingxi の運用記は自動マージまで進める運用側の記録
- [[concepts/grok-bot-team-guide]] — 同著者が利用者向けに書いた Bot 設計の 7 項目
- [[concepts/agent-era-code-review]] — Anthropic の「同じ指摘が続いたら発生源で直す」多層レビュー
- [[tools/stripe-minions]] — 決定論ゲートと人間レビューで止める Stripe の大量 PR パイプライン。自動マージまで進める Grok Bot との対照
- [[concepts/ai-coding-loop-formal]] — mizchi の TLA+／Z3 による仕様検査。講演は TLA+ と Lean
- [[tools/grok-bot-essential-bots]] — まとめを書いた kaito の Grok Bot 10 選
- [[concepts/cognitive-debt]] — 「説明できないものは出さない」という人間側の理解基準
- [[concepts/agent-era-verification]] — Anthropic の Claude Code チーム（Addy Osmani）の検証工程。本ページの検証層と同じく「検証とは変更を動かすこと」とし、機能マップを検証の案内と採点基準に使う点、見逃しをルールに変える点で講演と重なる
- [[concepts/automate-me-mode-skill]] — 同じ Lauren の pstack `/automate-me`。利用者の流儀を散文層の `-mode` スキルにするが、「動作を変えない行は削る」で散文層を薄く保つ
- [[concepts/hundred-prs-per-week]] — 同じ kaito が要約した Will Larson の記事。pstack の考え方と同じ 4 点に集約できるという kaito の読みを収録
- [[concepts/agent-text-ablation-audit]] — 同じ著者のプロンプト。エージェント向けの文章を棚卸しして 3 分類し、残す分を ablation eval で決める
- [[concepts/agent-determinism-techniques]] — 同じ著者が本講演から抜き出した技法の 7 分類の一覧。「software factory」という語の代わりに技法の名前で語るよう求める投稿
- [[concepts/dark-factory-mental-model]] — Zenn の ito の記事。仕事の違いを 4 つの設定項目に書き出し、ハートビートと収集・整理・遂行のエンジンで自走させる構想と自作アプリの実装例
- [[concepts/overnight-software-factory-seven-repos]] — 小码哥（@objboya）による「夜通しのソフトウェア工場」の紹介。月 10,926 PR・ロールバック率 200 分の 1 は本ページの数字と合い、一式としての発表は本人の投稿に見つからない
- [[concepts/agent-verification-loop-lean-fast-robust]] — Warp の Ben Holmes の記事。不要なテストを広がる前に除くことを Lauren Tan が「gardening」と呼ぶと紹介する
