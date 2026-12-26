# Claude Ship（PR のレビュー・修正・承認判定を担う3つのエージェント）

> **TL;DR**: GitHub のプルリクエストを、Code Review（問題を見つける）・PR Steward（修正を push する）・Claude Approvals（チームが書いたポリシーで承認の要否を判定する）の3エージェントでマージ可能な状態まで運ぶ Anthropic の機能群。Team・Enterprise プラン向けで、何がマージされるかは利用者の設定と GitHub のブランチルールが決める。

> 📌 X bookmark: 12,189（2026-12-06 時点）

```mermaid
flowchart LR
  PR["PR を開く"] --> CR["Code Review が指摘を投稿"]
  CR --> ST["PR Steward が修正を push"]
  ST -->|"修正が再レビューを起こす"| CR
  CI["失敗した CI・コンフリクト・人のコメント"] --> ST
  CR --> AP["Claude Approvals がポリシーを適用"]
  AP -->|"ポリシーが許す"| OK["Claude が承認レビュー"]
  AP -->|"人の承認が要る"| HU["人が承認"]
  OK --> BR["GitHub のブランチルール"]
  HU --> BR
  BR --> MG["マージ"]
```

コードをエージェントで書くチームでは、書く速さに対して PR を開いた後の工程が遅れる。Claude Code チームの Addy Osmani は X への投稿でこの流れを「PR を開いて次の作業に移り、レビューが来たら戻って直し、再レビューを待ち、承認者を探す」と描き、人が1行ずつ書くなら人の承認は成り立つが、多くの開発者はすでにエージェントで書いていると述べる。Osmani によると Claude Code チームはコードの大半を Claude で書いており、PR 後の工程を PR 前と同じ速さで進めるために Claude Ship を作った。

発表の起点は Anthropic の開発者向け公式アカウント @ClaudeDevs の 2026-11-23 の投稿で、「Claude がプルリクエストをレビューし、修正に取り組み、チームのポリシーが許すものを承認する」ベータ機能として紹介し、目標を「書くのと同じ速さで出荷できるようにすること」と書いている。

公式ドキュメントは「Claude Ship は AI を使っており、バグ・脆弱性・その他の問題を見逃すことがある」と注記している。

## 3つのエージェント

| エージェント | 提供状況 | 役割 | 承認・マージ |
|---|---|---|---|
| Code Review | 一般提供 | 変更を周辺コードとあわせて読み、指摘を該当行のインラインコメントとして重大度順に投稿する | レビュー単体では PR を承認もブロックもしない |
| PR Steward | 公開ベータ | 失敗したチェック・マージコンフリクト・レビューコメントに対応するコミットを push する | 承認もマージもしない設計 |
| Claude Approvals | 公開ベータ | リポジトリ内のポリシーファイルに従い、誰の承認がまだ要るかをチェックとして報告する。ポリシーが許す箇所では Claude が承認レビューを投稿できる | GitHub で必須チェックにした場合だけマージをブロックする |

提供状況と役割は公式ドキュメントの記載による。

### Code Review

公式ドキュメントによると、複数のエージェントが並列に変更を調べ、検証の工程が候補の指摘をコードと照らして誤検知を除き、残った指摘を重複排除して重大度順に並べる。Osmani はこの工程を「指摘を集め、敵対的に検証し、分類し、PR にコメントする」と説明している。

レビューの深さは3水準から選ぶ。公式ドキュメントは Quick を最も速く安い軽めのレビュー、Standard を深さ・速さ・費用の釣り合いを取った初期設定、Deep を最も時間と費用がかかる徹底したレビューと説明する。Owner が組織全体の水準を1つ選び、リポジトリごとに上書きできる。

### PR Steward

PR Steward は GitHub 上の問題を拾い、クラウドセッションで作業し、結果を PR に報告する。公式ドキュメントが挙げる対応範囲は次のとおり。

- **失敗したチェック**: 原因が PR の触れたコードにある場合に修正を試みる
- **マージコンフリクト**: ベースブランチを取り込んで解消を試みる
- **人のレビューコメント**: 小さく具体的な変更を試みて返信する。依頼が大きいか設計にかかわる場合は push せず返信だけすることがある
- **レビューボットの指摘**: Code Review が Important と印を付けた指摘に取り組む。他のボットについては lint の指摘とバグに取り組む
- **Claude Approvals のチェック**: 未解決の Code Review 指摘のようにコミットで直せるものを待っている場合は取り組み、人の承認を待っている場合は手を出さない

監視中の PR には `claude-pr-steward-watching` ラベルが付き、PR Steward は確認を求めずにコミットを push しコメントに返信する。止めるにはラベルを外すか `@claude stop` とコメントする。Osmani は、push のたびに何をしたかと元に戻す方法をコメントで残すと書いている。

Owner が On にしたリポジトリでは PR を開いた時・再オープン時・ドラフトをレビュー可能にした時に始まる。ドラフト、フォークからの PR、ボットや書き込み権限の無い人が開いた PR は対象外になる。

### Claude Approvals

ポリシーは `.claude/approvals.yml` にルールの一覧として書く。公式ドキュメントの例は「全ファイルの変更に2人の承認を求め、Claude は承認しない」というルール1本である。

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people, and Claude doesn't approve."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
```

`seats` は必要な人数、`claude: comments` は Claude が承認しないこと、`mode: observe` はポリシーを強制せず「強制したらどう判定するか」だけを表示する観察モードを指す。ルールには条件を付けられ、条件は PR についての事実（変更行数・作成者・対象ブランチなど）と、分類器の答え（変更のリスクのような問いへのモデルの判断）を読める。条件は CI の結果を読めないため、CI は GitHub の必須チェックとして別に残すよう公式ドキュメントは書いている。

Osmani は Claude Approvals を「賢い CODEOWNERS」にたとえ、ポリシーが許せば定型的な変更を自律的に承認し、特定の状況では人の承認を求めるものだと説明する。使い分けの例として公式ドキュメントは、課金のコードには2人、テストフィクスチャには Code Review 通過後に1人、という設定を挙げている。

## 人のレビュー無しでマージされる条件

公式ドキュメントは、ポリシーか GitHub のルールが許す場合に人のレビュー無しでマージされうると明記し、次の場合を挙げている。

- **チェックを任意のままにする**: Claude Approvals のチェックがマージを止めるのは、GitHub で必須チェックにし、かつポリシーを強制した場合だけ
- **`seats` を 1 か 0 にする**: 1 なら作成者1人で満たせる。0 なら人が書いた PR でもボットが書いた PR でも人のレビュー無しでマージできる
- **GitHub が Claude の承認を数に入れる**: ブランチルールで承認1件を必須にしていると、Claude の承認レビューがその1件になりうる
- **ルールに `claude: approves` を置く**: Claude がレビューされていない変更を承認できる。先にレビューさせるには Code Review 通過時だけ承認する設定にする
- **auto-merge かマージキューを使う**: 人の承認を求めないポリシーと組み合わせると、誰も操作しないまま変更がマージされうる

## 導入の順序と止める順序

設定は claude.ai の Organization settings > Claude Ship にあり、Owner ロールが要る。公式ドキュメントは、1つのリポジトリで1エージェントずつ、次の順に有効にするよう勧めている。

1. Code Review を設定する
2. PR Steward を設定する。最初は「Manual (@claude steward)」にする。PR Steward は上限を設定するまで独自の支出上限を持たない
3. Claude Approvals を設定する。観察モードから始める。観察モードも課金される

Osmani も、ほとんどのチームには観察モードで確信を得てから、ブランチ保護の必須チェックにすることを勧めると書いている。

止めるときは逆に Approvals → PR Steward → Code Review の順にする。公式ドキュメントの理由は、Code Review がオフの場所でもポリシーが課金されるレビューを起動しうるためである。

既に Code Review を使っている組織への注意も書かれている。`.claude/approvals.yml` がデフォルトブランチに置かれると、対象ルールが `claude/code_review` 分類器を名指ししない限り、その PR の自動レビューは通常止まる。これは強制時にも観察モードにも当てはまる。自動レビューを残すには、上の例のように `advisory` に分類器を書く。

## 提供条件と課金（公式ドキュメント）

| 項目 | 内容 |
|---|---|
| プラン | Team・Enterprise |
| 対応ホスト | PR Steward は github.com と、接続済みの GitHub Enterprise Server（ポート 443）。Claude Approvals は github.com（GitHub Enterprise Cloud を含む） |
| 使えない組織 | Zero Data Retention を有効にした組織、HIPAA 構成を適用した組織、顧客管理の暗号鍵を使う組織 |
| 課金 | 各エージェントがトークン使用量に応じて組織の usage credits に課金される。プランに含まれる利用枠とは別 |
| Approvals の課金対象 | ポリシーが起動した分類器の実行と Code Review |
| 支出上限 | Code Review と PR Steward は管理者が設定できる（Osmani の投稿）。PR Steward は設定するまで上限なし |

公式ドキュメントによると、Organization settings > Usage で usage credits をオフにしても、オンになっているエージェントは動き続け課金され続ける。課金を止めるには各エージェントをオフにする必要がある。

## 開発者が手元で使う `/ship` と `/steward`

Osmani は使い方を2通りに分けている。管理者やエンジニアリングリードがリポジトリ単位で有効にしてチームの PR に自動で走らせる方法と、開発者が Claude Code の CLI で `/ship` と打つ方法である。

公式ドキュメントによると `/ship` は Claude Code v2.1.330 以降のコマンドで、次の順に進む。

1. **PR**: 作業をコミットし、ブランチを push し、利用者として PR を開く
2. **レビュー**: `/code-review` で変更をレビューする
3. **watch**: セッションから PR を確認し続け、失敗したチェック・コンフリクト・レビューコメント・自分のレビューの指摘に取り組んで修正を push する
4. **マージ**: 準備ができたら利用者が自分でマージする

`/steward` は 1 と 2 を飛ばして watch だけを始める。どちらも利用者自身のセッションで動き、利用者の `gh` と `git` の認証で操作するので、GitHub 上の作業は利用者の名前で現れ、利用量も利用者自身の枠として消費される。組織に課金され Claude GitHub App として動く PR Steward とはここが違う。

watch 中、Claude が利用者のメッセージ無しに動くとき、Claude Code は PR のマージ・承認・auto-merge の有効化・force-push にあたる `gh` と `git` のコマンドをブロックする。一方で公式ドキュメントは次の点を警告している。

- watch は利用者の認証を使うため、ブランチルールが他人の承認無しのマージを許すリポジトリでは、マージに至りうる
- ベースブランチや他人の push、ブランチ上のテストなどのコードが、利用者の認証情報つきで利用者の計算機で実行される。ベースブランチへマージできる全員と、自分のブランチへ push できる全員を信頼できる場所でだけ watch を走らせること
- `/ship` は未コミットの変更を新規ファイルも含めてすべてコミットしうる。秘密情報はファイル名（`.env` など）でしか探さないので、中身は利用者が確かめること

watch は PR がマージまたはクローズされた時、PR Steward がラベルを付けた時、7日経過した時などに終わる。

## 位置づけ（wiki 側の読み）

Anthropic は 2026-10 の記事で、Claude Code チーム自身のレビュー工程を「AI レビュー→リスク別の人間承認（0・1・2人）→マージキュー」として公開していた（[[concepts/agent-era-code-review]]）。Claude Ship はその社内工程を、外部のチームが設定できる製品にしたものと考えられる。リスク別の承認人数は `seats` に、Low リスクの無人承認は `claude: approves` に対応すると読める。ただし Osmani の投稿も公式ドキュメントも、社内工程と Claude Ship の関係を明示してはいない。

承認の要否を「人が書き換えにくい場所に置いたルール」で機械に判定させる点は、Imprint の small-change と同じ発想である（[[concepts/small-change-auto-approval]]）。small-change が行数やマージ実績などの固定条件を CI check で判定するのに対し、Claude Approvals は事実の条件に加えて自然言語の分類器の判断を条件に使える点が異なる。

Osmani が [[concepts/agent-era-verification]] で書いた「レビューの設定ファイル `REVIEW.md` は base ブランチから読む」と同じく、Approvals のポリシーもデフォルトブランチのものが読まれる。PR 自身が自分の審査基準を書き換えられないようにする設計と考えられる。

投稿と公式ドキュメントは、マージまでの時間や見逃し率がどれだけ変わるかの数値を示していない。

## 問い

- この wiki のリポジトリは個人運用で Team・Enterprise プランの対象外になる。手元の `/ship` と `/steward` だけを使う場合、Codex に PR をクロスレビューさせている現在の手順のどこを置き換えられるか
- `seats: 1` は作成者1人で満たせる。エージェントが書いた PR を作成者が流し読みで承認する「追認」（[[concepts/coding-agents-as-management]]）を、ポリシーの書き方でどこまで防げるか
- 分類器が「定型的な変更」と誤って判定した事例は、観察モードの期間にどう集めて、ポリシーの修正にどう戻すか

## 関連

- [[tools/claude-code]] — `/ship`・`/steward`・`/code-review` を持つ本体のハブページ
- [[concepts/agent-era-code-review]] — Claude Code チーム自身の多層レビューとリスク別人間承認。本機能の元になった社内工程と考えられる
- [[concepts/small-change-auto-approval]] — 条件を満たす小さな PR を機械が承認する Imprint の仕組み。Claude Approvals と同じ問題への別の実装
- [[concepts/agent-era-verification]] — 同じ Addy Osmani による検証工程の記事。レビュアーの巡回上限や `REVIEW.md` の扱いなど Code Review の運用の背景
- [[concepts/coding-agents-as-management]] — 仕事は委任し判断は委任しないという Osmani の管理論。承認をポリシーへ移すときに人に残る判断の整理
- [[tools/claude-code-eval-builder]] — `/eval-builder`。過去にバグを入れた PR で `/code-review` を採点し、`REVIEW.md` の規則と Claude Approvals の自作の分類器をマージ前に試すコマンド
- [[concepts/claude-code-bigger-work-twelve-tips]] — Addy Osmani の 12 項目。`/ship` の前に `git status` を見ること、クラウドでは Auto-fix を使うことを書く
