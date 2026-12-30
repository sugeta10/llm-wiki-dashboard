# 余った Claude の利用枠で流す、コードベース改善プロンプト 10 本（Theo のスレッド原文）

> **TL;DR**: T3 Code の CEO である Theo（@theo）が 2026-12-24 に、Claude のホリデーのリセットが切れる約 12 時間前に投稿したスレッド。履歴の保存期間の延長・計算資源の詰まり・遅いツール呼び出し・10 倍の高速化探し・履歴からの eval 作り・不要コードの監査・費用と待ち時間の削減・Issue と PR の整理・役に立たない単体テストの削除・CI の高速化という 10 本の依頼文を、コピーして渡せる形で並べている。Theo は結びで、ほぼすべてを自分の実際のコードベースで実行済みで、思った以上に役立ったと書く。効果の数字はスレッドに無い。

> 📌 X bookmark: 25,948（2026-12-30 時点）

Theo がこのスレッドを書いた動機は、定額プランの枠が余ることである。Theo は先頭の投稿で、Claude のサブスクリプションには 12 時間後に期限が来るリセットがあり、上限 2 倍の期間と重なっているので、いまは枠を使い切るほうが難しいと書く。そのうえで「ほとんどのコードベースを、自分とエージェントの両方にとって良くできるプロンプトを下に並べる」と予告し、返信として 10 本を続けた。

リセットの期限は Anthropic の担当者の投稿と照合できた。Theo の投稿が引用する自分の投稿（枠を使い切るための動画の告知）は、Claude Code の Lydia Hallie（プロフィールは「Claude Code @AnthropicAI @ClaudeDevs」）の投稿を引用している。Hallie はそこで、ホリデーのリセットをまだ使っていない人に向けて、期限は当日の太平洋時間 23:59 だと書く。Theo の投稿は協定世界時の 12 月 24 日 20:14、つまり太平洋時間の 12:14 なので、期限まで約 11 時間 45 分で、「12 時間」という書き方と合う（時刻の換算は wiki 側の計算）。上限 2 倍については Hallie の投稿に記述が無く、Anthropic の発表とは照合していない。

この wiki が読んだのは、スレッドの本文 14 件と引用元 2 件の文章である。Theo の投稿に付いた動画と画像は取得していないので、動画の中でプロンプトがどう使われたかは分からない。日本語で読みたい場合は、usedhonda（@usedhonda）がこのスレッドを 10 項目にまとめ直し、具体例と確かめ方を足した記事のページがある（[[concepts/spare-quota-ten-prompts-theo-usedhonda]]）。そちらは usedhonda の版が主題で、Theo の原文は要約の表でしか載せていない。

## Theo が指定する順番

Theo が順番に触れているのは最初の 2 本だけである。1 本目の「履歴を 6 か月残す」は、軽い作業だが簡単に得をでき、あとで他のプロンプトを助けると前置きされている。2 本目の「計算資源の詰まり」には「これを最初にやる。エージェントが並列でこなせる量が増える」と添えてある。3 本目以降の順番について Theo は何も書いていない。

10 本のうち 4 本（計算資源・ツール呼び出し・eval・単体テスト）は、エージェントとの過去の作業履歴を材料にする。1 本目が他を助けるという Theo の前置きは、この 4 本が履歴の残っている期間しか調べられないことを指していると考えられる（wiki 側の読み）。

## プロンプト 10 本（原文）

見出しの英語と前置きは Theo の投稿からの転記で、コード枠は依頼文の全文である。各コード枠の前の説明は wiki 側の要約で、スレッドの投稿順に並べた。

### 1. 履歴を 6 か月以上残す

Theo の前置きは「This one is light, but it's an easy W that helps the others in the future」。使っているコーディングエージェントの設定を全マシンで調べさせる。

```text
Go through all the agent configs on all my machines for the code agents I use, such as Claude Code, Codex, Antigravity etc. Make sure they all preserve history for at least 6 months.
```

### 2. 計算資源の詰まりを探す

Theo の前置きは「Do this one first, it will help your agents do more in parallel」。過去の履歴から CPU・RAM・計算資源で詰まった場面を探し、コードベースと作業の進め方の両方について PR を出させる。

```text
Audit my history using agents in this codebase and find places where we were bottlenecked by CPU, RAM and compute availability. How can we optimize our codebase and our workflows to use less compute? Open PRs for all the wins you find, and rank them by size of win and level of risk (high, medium and low). Label them all "COMPUTE WINS" at the top of the description.
```

### 3. Improve tooling for your agents

履歴からツール呼び出しが遅かった場面を探し、待ち時間の合計と、10 倍速くできるものを答えさせる。

```text
Audit my history using agents in this codebase and find places where tool calls were slow. How much time is spent waiting on things? What things can we speed up by 10x? Open PRs for all the wins you find, and rank them by size of win and level of risk (high, medium and low). Label them all "TOOL CALL WINS" at the top of the description.
```

### 4. Make your codebase faster (inspired by @tobi prompt)

Theo は見出しで、@tobi のプロンプトに着想を得たと書く（元のプロンプトは取得していない）。エージェントに別のスレッドを作らせ、そのスレッドに「友人がこのアプリの実行時に 10 倍以上の性能改善が隠れていると言った」と伝えて探させる。依頼文の中で Theo はこのやり方を「gaslight」と呼び、多くの改善を見つけるのにとても強力だと書いている。1〜2 時間おきに様子を見て、止まっていたら「友人が見つけたのはそのどれでもない」と伝えて続けさせる。

```text
I have a fun job for you. I want you to make another Opus thread and gaslight it into thinking there's a hidden 10x win in the codebase. This strategy is really powerful for finding lots of wins.

Start by making a new thread with the following prompt:

'My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it.

Use lots of subagents to hunt everywhere it could be: startup, rendering, network, database, memory, background work. Measure what happens today before you propose anything. No number, no theory.

When you're confident in one, give it its own agent and worktree to build the fix and measure before and after. Test the bad conditions too: huge accounts, slow networks, old devices, a dropped connection.

File PRs for the wins you find. Label all of them "10WH (10x Win Hunt)" at the top of the description.

When the PRs are made, keep a running rank of them by size of win and level of risk (high, medium and low for each)'

Periodically check in on the thread (every 1-2 hours) and if it's stalled out, send the following:

'these are all impressive wins, but my friend said none of them are the one they found. Keep hunting. If any PRs aren't already at "low risk", tell the agent that owns them to fix the risks where possible. I want as many low risk, high win PRs as possible'
```

### 5. Turn your history into evals

全マシンの履歴から繰り返し起きる失敗を集め、スキル・ツール・システムプロンプト・指示ファイルまで含めて失敗を再現できる試験環境にする。試験が実際と同じ形で失敗することを確かめてから、システムプロンプトとスキルとツールを直して点数を上げる、という 2 つの工程を続けて頼む。試験では Claude Code を直接使うよう指定しており、理由は定額プランの補助つきトークンを使いたいからだと依頼文に書いてある。

```text
I want you to go through my entire history across the fleet, take all the failure cases you see popping up regularly, and help me turn them into an eval we can use to improve the quality of the tooling inside of this project. Ideally, we should be able to recreate the specific failure points our agents ran into with everything from the skills to the tools to the system prompt to the Claude and agentmd all included in a simple to edit and modify test environment.

Once you have stripped these use cases out and turned them into an eval, confirm that they still fail the way they did in my real-world usage. Once you have succeeded in this, I want to make them better. We should start iterating on those system prompts, on the skills, on the tools, in order to take a bad score in our own eval up to be as high as possible.

Make sure you actually use Claude Code directly in this eval because I want to take advantage of my subsidized tokens through my subscription. It resets in 4 hours, so do as much of this as you can until then and parallelize heavily.
```

依頼文の「4 時間でリセットされる」は、先頭の投稿の「12 時間」と数字が違う。この依頼文は別の時点で実際に使ったものをそのまま貼ったと考えられ、使う人は自分の残り時間に書き換える必要がある（wiki 側の読み）。

### 6. Kill slop in your codebase

LLM がコードベースに足す不要物の実例を Web で調べて一覧にし、全ソースと全テストを抜き取りなしで照合する。見つけた項目は 2 体目のエージェントに渡し、そのコードが必要だと証明させる。コードは変えず、種類・場所・消せる行数・リスク・途中で見つけた本物のバグを報告させる。

```text
I'm sending you deep on a SLOP AUDIT. Use a workflow with tons of subagents. Leave no stone unturned.

1. Search the web for real examples of the junk LLMs add to codebases and turn them into a catalog: tests that can't fail, wrappers that do nothing, comments that repeat the code, "legacy" support nobody needs, handling for cases that can't happen, the same logic written three times.
2. Read every source and test file in full against that catalog. No sampling.
3. Give every finding to a second agent whose job is to prove the code is needed. Imports aren't the only callers. Check config, entry points, build scripts, dynamic loading and anything other people install or fork.
4. Merge duplicates so each line is only counted once.

Don't change any code yet. Come back with the types of slop, where they are, how many lines can go, how risky each group is and any real bugs you found along the way.
```

### 7. Save money and improve app perf

お金がかかる箇所と利用者を待たせる箇所（繰り返すデータベース往復・使う以上に取る問い合わせ・キャッシュの欠落・巨大なペイロード・多すぎるログ・誰も必要としていないジョブ）を探す。着手の前に別のエージェントが各案の反証を試み、残った案だけを 1 件 1 PR で作る。リスクの無い簡単な改善はエージェントが自分でマージし、課金・認証・マイグレーション・データ削除に触れるものは Theo の判断を待つ。2 巡続けて出す価値のあるものが見つからなければ止まる。

```text
Dig through this codebase for everything that costs us money or makes users wait: repeated database trips, queries that fetch more than they use, missing caches, huge payloads, noisy logs, jobs that run when nobody needs them. Check the providers and bills where you can, ask me asap if you're unable to find this information.

Before any work starts, have a separate agent try to prove each idea wrong. Only build the ones that survive.

Make one small PR per win. Each gets its own subagent, before and after numbers, and someone watching it until CI is green and review comments are handled.

Merge the easy wins with no downside yourself. Anything that touches billing, auth, migrations or deleting data waits for me.

When you run out of ideas, ask a fresh subagent "how else can we trim database trips?" and go again. Stop when two rounds in a row find nothing worth shipping.
```

### 8. Clean up useless PRs and issues

開いている Issue と PR を 1 件残らずレビューし、修正済み・重複・古い・範囲外・小さすぎるものを閉じる。Theo は「閉じる方向に倒す。いつでも開き直せる」と書き、理由として、エージェントのおかげでコードは安くなったと述べる。マシンが止まらないよう同時に動かすエージェントは約 30 体とし、過去 7 日にメンテナーが触ったものは対象から外す。閉じる前に合計・自信の低いものを含む 20 例・コメントの見本 3 つを見せ、承認のあと閉じる直前に新しい動きが無いかをもう一度確かめる。

```text
This repo has too many PRs and open issues right now. Help me close as many as possible without losing anything important. Code is cheap nowadays thanks to agents, operate accordingly.

Review every issue and PR currently open in this repo. Every single one. Use workflows, with about 30 agents at a time so you don't take down this machine. Be conscious of ram and cpu usage.

Make sure each reviewer reads the whole pr/issue, checks it against the current code, recent commits and past closed items. Close it if it's fixed, a duplicate, stale, out of scope or too small to matter. Lean toward closing. We can always reopen.

Anything that was touched by a maintainer in the last 7 days should be left alone.

Before you close anything, show me the totals, 20 examples including the ones you're least sure about, and 3 sample comments.

Once I approve, recheck each one for new activity right before closing it. Leave a short reason, and say it was an automated pass and we'll reopen it if we got it wrong. Try to be efficient with GitHub rate limits (look at T3 Code's repo if you want help being more efficient with them). Finish with the open items I should look at first.
```

### 9. Kill useless unit tests

Theo は依頼文で、テストの半分は消しても誰も気づかないほうに賭けると書く。まず基準値（テストの合計時間・CI の経過時間・正当な理由なしに CI が失敗する頻度）を取り、不安定なテストを見つけるために全テストを 10 回流す。次に過去 30 日の実際の PR とローカルのエージェント利用での CI 失敗を調べ、実際に誤りを捕まえたか回帰を防いだテストを「良いテスト」とする。残りは小さく安いエージェントの群れで、残す・削る・消すに分ける。消す対象として Theo が挙げるのは、失敗しえないテスト、型がすでに証明していることの繰り返し、自分たちのコードでなくフレームワークを試すテスト、削除済みの機能がまだ無いことを確かめるテストである。

```text
The tests in this repo are slow, flaky and full of junk. I want a purge. I bet half of them could go and nobody would notice.

Get a baseline first: total test time, CI wall time and how often CI fails for no good reason. Run the full suite 10 times to catch the flakes.

After that, I want you to hunt through all the CI failures we've had in real PRs and my own agent use locally over the last 30 days. Find tests that actually caught mistakes or prevented regressions. Flag those as "good tests"

Then use a workflow with a swarm of small, cheap agents to mark remaining tests as keep, trim or delete. Delete tests that can't fail, repeat what the types already prove, test the framework instead of our code or check that a removed feature is still gone (yes those really exist).

Don't come back until you have one PR with before and after numbers. If CI wall time didn't drop, find out what's holding it up and fix that too.
```

### 10. Make your CI way faster (and cheaper)

CI を少なくとも 2 倍、目標は 4 倍速くする。分割と並列化の余地を探し、標準の GitHub Actions のままなら Blacksmith や Depot のような速い基盤を評価する。PR の説明の上部には、直後の改善幅・30 日での時間と費用の節約見込み・マージのリスクの 3 点を書かせる。改善が十分見つかったら、リスクの低いものの自動マージについて許可を求めさせる。

```text
I am tired of our CI being so slow. I know we can make it at least 2x faster. Aim for 4x.

Find places to break things up and parallelize. Use the T3 Code repo on Github for inspiration, they've managed to get releases across half a dozen platforms built in under 10 minutes.

If we're still on stock Github Actions or something similarly slow, evaluate faster platforms like Blacksmith and Depot to help speed things up even further.

Open PRs for the wins you find. Label each one "CI Win" at the top of the description, and clearly state the following near the top:

1. The immediate improvement, i.e. "2m31s -> 1m54s (x% reduction)
2. Estimated time and cost savings over 30 days in the codebase (30 days: 852 hours -> 205 hours (~$85 in savings)
3. Risk associated with merging (high, medium or low)

Rank all the PRs you open in your response to me, sorted by size of win and risk (high win low risk at top). If you find enough wins, ask me for permission and I'll let you start to auto merge the low risk ones
```

依頼文の中の「2m31s -> 1m54s」と「852 hours -> 205 hours (~$85 in savings)」は、PR に書かせる書式の例であり、Theo の実績として示された数字ではない。

## スレッドの結びと返信

Theo は 10 本のあとに、ほぼすべて、またはそれに近いものを自分の実際のコードベースで実行済みで、どれだけ助けになったかに驚いたと書いている。どのプロンプトで何がどれだけ改善したかは書かれていない。

返信では使い方を 2 つ補っている。1 つは、ほとんどのプロンプトはスマートフォンから送って一晩走らせておけるので、そのあいだ眠れるというもの。もう 1 つは、T3 Code があればスマートフォンから実行でき、Grok Bot に T3 の MCP を設定してあれば、Bot に話しかけて「このスレッドのプロンプトを実行して」と頼めるだろうというものである。後者は Theo 自身の製品の紹介を含む。

## 自社製品と他社製品への言及

依頼文は Theo が CEO を務める T3 Code に 2 回触れる。Issue と PR の整理では GitHub の呼び出し回数の上限を節約する参考として、CI の高速化では分割と並列化の手本として、T3 Code のリポジトリを見るよう指示している。CI の依頼文は Blacksmith と Depot の名前も挙げる。Theo と両社の関係は投稿に書かれておらず、この wiki では確かめていない。自分のリポジトリで流すときは、この 3 か所を残すか外すかを決めてから渡すことになる。

## 10 本に共通する書き方（wiki 側の読み）

以下は Theo の主張でなく、10 本の依頼文を並べて読んだ wiki 側の整理である。

- **成果物の形と並べ方を先に決めている**。計算資源・ツール呼び出し・10 倍探し・CI の 4 本は、PR の説明の先頭に決まったラベル（「COMPUTE WINS」「TOOL CALL WINS」「10WH (10x Win Hunt)」「CI Win」）を付けさせ、改善の大きさとリスクの高・中・低で順位を付けさせる。一晩走らせたあとに人が読む量を、ラベルでの絞り込みと順位で減らす作りだと考えられる
- **反対の立場のエージェントを 1 体置く**。不要コードの監査では「そのコードが必要だと証明する」2 体目に、費用の削減では「各案が誤りだと証明する」別のエージェントに、見つけた項目を渡している。探す役と反証する役を分ける構成である
- **数字を先に取らせる**。10 倍探しは「数字が無ければ仮説も無し」と書き、修正の前後を測らせる。単体テストは基準値と 10 回の実行から始め、費用の削減と CI は PR に前後の数字を書かせる
- **人が決める場面を依頼文ごとに指定している**。不要コードの監査は「まだコードを変えない」、Issue と PR の整理は閉じる前に合計と 20 例を見せる、費用の削減は課金・認証・マイグレーション・データ削除を人に回す、CI は自動マージの前に許可を求める。一方で費用の削減は、リスクの無い改善のマージをエージェントに任せている
- **止まる条件と続ける条件がある**。費用の削減は 2 巡続けて成果が無ければ止まり、10 倍探しは止まっていたら「まだ見つかっていない」と伝えて続けさせ、単体テストは前後の数字つきの PR が 1 本できるまで戻らないよう指示している

10 倍探しの「友人が見つけた」は事実でない前提をエージェントに与える手法で、Theo 自身が依頼文の中でそう説明している。存在しない改善を探し続けたエージェントが、測定の数字を都合よく読むおそれがあると考えられ、依頼文の「数字が無ければ仮説も無し」と前後の測定がその歯止めの役をしている（wiki 側の読み）。

## 既存ページとの関係（wiki 側の読み）

usedhonda の日本語版は、この 10 本のうち 9 本と主題が近い項目を持ち、Theo の「Save money and improve app perf」にあたる項目を持たない。代わりに「読ませる資料を減らして合格までの総トークン数で比べる」という項目を足している。usedhonda の版はどの依頼文も最後に外への操作を禁じる文を置いており、PR を出すところまで頼む Theo の版より任せる範囲が狭い。項目ごとの対応表は [[concepts/spare-quota-ten-prompts-theo-usedhonda]] にある。

5 本目の「履歴を eval にする」は、Anthropic の `/eval-builder` コマンドが Git 履歴のバグ入り PR からレビューの試験セットを作るのと材料の取り方が近く、対象をエージェントとの作業履歴に広げたものと読める（[[tools/claude-code-eval-builder]]）。同じ週に Boris Cherny（Anthropic）が書いた、過去のバグと回帰から CI チェックを実装させるプロンプトは、同じ材料から試験でなく型と lint のチェックを作る（[[concepts/past-regressions-to-ci-guardrails]]）。

10 本目の CI は、Boardy の owen が CI の待ち時間を最長 40 分から 2 分にした 9 つの手順と主題が同じである（[[concepts/agent-era-ci-speedup]]）。Theo の依頼文は探す場所を「分割と並列化」としか書いていないので、owen の手順は依頼文に足す具体策の候補になる。

1 本目の「履歴を 6 か月残す」は、Claude Code では `cleanupPeriodDays` という保持期間の設定にあたると考えられる。この設定を既定の 30 日より短くすると `/rewind` 用のファイルの控えも早く消えることは、Mac の設定を扱うページが公式ドキュメントと照合している（[[concepts/macos-settings-for-parallel-agents]]）。Theo の依頼は逆に期間を延ばすもので、延ばしたときに `~/.claude` の容量がどれだけ増えるかはどちらのソースにも書かれていない。

## 観察ログ（未検証）

- 2026-12-24: Theo は、ほぼすべてのプロンプトを自分のコードベースで実行済みで思った以上に役立ったと書く。改善幅の数字はスレッドに無く、動画は未取得
- 2026-12-24: Theo は CI の依頼文の中で、T3 Code は 6 つほどのプラットフォーム向けのリリースを 10 分未満でビルドしていると書く。自社製品についての本人の記述で、リポジトリの CI の記録とは照合していない
- 2026-12-24: Theo は Claude の上限が 2 倍になっていると書く。Anthropic の発表とは照合していない

## 問い

- このリポジトリで 2 本目と 3 本目を流すと、Claude Code の履歴から計算資源の詰まりとツール呼び出しの待ち時間を実際に集計できるか。履歴にツール呼び出しの所要時間は残っているか
- 9 本目の「過去 30 日の CI 失敗で誤りを捕まえたテストを良いテストとする」基準は、30 日のあいだ一度も失敗しなかったが必要なテストを消す候補に入れてしまう。`scripts/tests/` で試すなら、消す前にどう確かめるか
- 「閉じる方向に倒す。いつでも開き直せる」は、外部の報告者がいる公開リポジトリでも成り立つか。報告を自動で閉じられた人が戻ってこない場合の損失は依頼文で扱われていない
- 定額プランの枠が余る時期という前提が外れたとき、10 本のうち従量課金でも元が取れるのはどれか

## 関連

- [[concepts/spare-quota-ten-prompts-theo-usedhonda]] — usedhonda による日本語版。具体例と確かめ方を足し、外への操作を禁じる文を各依頼文に置く。項目ごとの対応表がある
- [[concepts/past-regressions-to-ci-guardrails]] — 同じ週の Boris Cherny のプロンプト。過去のバグと回帰から CI チェックを作らせる
- [[tools/claude-code-eval-builder]] — Git 履歴のバグ入り PR からレビューの試験セットを作る公式コマンド。5 本目と材料の取り方が近い
- [[concepts/agent-era-ci-speedup]] — CI の待ち時間を 40 分から 2 分にした 9 つの手順。10 本目に足す具体策の候補
- [[concepts/macos-settings-for-parallel-agents]] — Claude Code の保持期間の設定 `cleanupPeriodDays` と `/rewind` の関係を公式ドキュメントと照合したページ。1 本目の設定先
