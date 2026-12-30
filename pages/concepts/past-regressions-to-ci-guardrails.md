# 過去のバグと回帰から、それを防げたはずの CI チェックを作らせるプロンプト（Boris Cherny）

> **TL;DR**: Claude Code を作った Boris Cherny（Anthropic）が「大きな既存コードベースで試すと面白い」と紹介したプロンプト。過去のバグと回帰をすべて調べさせ、それを防げたはずの CI チェックを型や lint 規則のような単純な手段を優先して実装させ、過去の不具合の 90% を防げる状態になるまで改善を繰り返させる。Cherny によれば、Claude は 90% に届きにくいが、Claude Code のコードベースでは一晩で 30〜40% くらいに届いた。

ブックマークされた投稿（2026-12-27）は「大きな brownfield のコードベースで試すと面白いプロンプト」という 1 文で、中身は Cherny が前日に書いた返信の引用である。brownfield は、新規でなく長く使われてきた既存のコードベースを指す。ブックマークのキャッシュでは引用が途中で切れていたので、X API で返信の全文と返信先の投稿を取り、ノートに保存した。

## 会話の流れ

発端は、Cherny が 2026-12-23 のスレッドの 12 番目に書いた「難しすぎると思うことを頼む」である（[[concepts/boris-cherny-claude-code-workflow-2026]]）。テストを 1 つ直す代わりに、すべてのテストを直して直った状態を保たせる、という例がそこに挙がっていた。

Vivian Cromwell（@viviancromwell・プロフィールは「Product & Design」「Making @timefireai」）は 2026-12-26 にこの投稿を引用し、試してみる大きな依頼を考えたとして 3 つを挙げた。

1. すべてのチェックを緑に保ち、人が必要なときだけ知らせる
2. サイトの全ページを 1 秒未満で読み込めるようにし、その状態を保つ
3. リポジトリの文書をすべて読み、コードと合わなくなった行を直す

Cromwell は、もう 1 つ大きな依頼があるが、うまくいくか少し自信がないので公開しないと書いている。

Cherny はこれに「すばらしい」と返信し、1 番目の別の版として自分が気に入っているものを「1b」として書いた。

## プロンプト

```text
Look at every past bug and regression, and implement the ci checks that would have prevented them. Prefer simple checks like using types and lint rules where possible. Make sure your fixes are robust and won’t quickly regress as the codebase evolves. Hill climb until you find the guardrails that would have prevented 90% of past breakages.
```

訳すと「過去のバグと回帰をすべて調べ、それを防げたはずの CI チェックを実装して。可能なところでは、型や lint 規則を使うような単純なチェックを優先して。修正が頑健で、コードベースが変わってもすぐに回帰することがないようにして。過去の不具合の 90% を防げたはずのガードレールが見つかるまで、少しずつ改善を続けて」となる。

Cherny は結果も添えている。Claude は 90% に届くのに苦労するが、Claude Code のコードベースでは一晩動かしたあと「30〜40% くらい」に楽に届いたという。割合をどう測ったか（どの期間のバグを母数にし、防げたかどうかを誰が判定したか）は投稿に書かれていない。

## プロンプトの作り（wiki 側の読み）

以下は Cherny の説明でなく、プロンプトの 4 文を読んだ wiki 側の整理である。

- **材料は過去の実績**。「起きそうなバグ」でなく、実際に起きたバグと回帰から始めるので、作られるチェックはそのコードベースで現に起きた種類の誤りに向く
- **手段に優先順位がある**。型と lint 規則は実行が速く、結果が毎回同じになる。エージェントが大量に push する環境では、遅いテストを足すより CI の待ち時間への影響が小さいと考えられる
- **チェック自体の寿命を求めている**。3 文目は、作ったチェックがコードの変化で役に立たなくなることを避けるよう求めている。特定の行やファイル名に結びついたチェックでなく、誤りの種類を止めるチェックを作らせる指定と読める
- **数値の目標と続ける条件がある**。「90% を防げるまで続ける」は、Cherny がスレッドの 10 番目で示した例（CI 時間の 90 パーセンタイルを 5 分未満にして、毎週調整を続ける）と同じ形である

Cherny 自身が「90% には届きにくい」と書いていることからは、型と lint で止められるのは過去の不具合の一部で、残りは仕様の誤りや実行時の条件のように静的なチェックでは捕まえにくいものだと推測できる（この内訳は投稿に無い）。

## 既存ページとの関係（wiki 側の読み）

同じ週に T3 Code の Theo が投稿し usedhonda が日本語にまとめたプロンプト集にも、履歴から繰り返す失敗を集めて eval や回帰テストにする項目がある（[[concepts/spare-quota-ten-prompts-theo-usedhonda]]）。材料は同じで、Theo と usedhonda の版はエージェントの判断ミスも対象にして採点問題を作り、Cherny の版はコードのバグを対象にして CI のチェックを作る。

Anthropic が 2026-12-15 に出した `/eval-builder` コマンドは、Git 履歴からあとで直したバグを入れた PR を集め、コードレビューがそれを見つけられるかを測る（[[tools/claude-code-eval-builder]]）。過去のバグを「次は止められるか」の試験に使う点が共通し、止める場所がレビューか CI かで分かれる。

文章での注意書きを型・lint・テストへ置き換えるという方向は、Lauren（@poteto）がエージェント向けの文章の棚卸しで求めた手順と同じである（[[concepts/agent-text-ablation-audit]]）。Lauren の版は既存の文章から出発し、Cherny の版は過去のバグから出発する。チェックを増やすと CI の実行時間が延びるので、CI を速く保つ手順と組み合わせる必要があると考えられる（[[concepts/agent-era-ci-speedup]]）。

## 観察ログ（未検証）

- 2026-12-26: Cherny の記述では、Claude Code のコードベースで一晩動かして過去の不具合の「30〜40% くらい」を防げるガードレールに届いた。測り方と母数は示されておらず、出典はこの投稿だけ

## 問い

- 「防げたはず」をどう判定させるか。チェックを入れた状態で、バグを含んでいた過去のコミットに対して CI が失敗することを実際に確かめる手順を、プロンプトに足すべきか
- このリポジトリの過去の失敗（`scripts/data/auto_triage_state.json` に残る自動ジョブの失敗や、LESSONS.md に残る ingest のやり直し）を材料にすると、`scripts/validate_wiki.py` に足せるチェックは何個見つかるか
- 型と lint で止められなかった残りの 60〜70% は、どんな種類のバグか。Cherny や Claude Code チームが内訳を書いた発信はあるか
- Cromwell の 3 つの依頼（チェックを緑に保つ・全ページ 1 秒未満・文書とコードのずれを直す）のうち、このリポジトリで試せるのはどれか

## 関連

- [[concepts/boris-cherny-claude-code-workflow-2026]] — 発端になった Cherny の 12 項目のスレッド。12 番目の「難しすぎると思うことを頼む」への返信の中でこのプロンプトが出た
- [[concepts/spare-quota-ten-prompts-theo-usedhonda]] — 同じ週の Theo と usedhonda のプロンプト集。過去の失敗を eval と回帰テストにする項目がある
- [[tools/claude-code-eval-builder]] — Git 履歴のバグ入り PR からコードレビューの試験セットを作る公式コマンド
- [[concepts/agent-text-ablation-audit]] — 文章の注意書きを型・lint・テストへ置き換える Lauren のプロンプト
- [[concepts/agent-era-ci-speedup]] — CI の待ち時間を短くする手順。チェックを増やすときの前提になる
- [[concepts/spare-quota-codebase-prompts-theo]] — 同じ週の Theo のスレッドの原文。履歴の失敗を eval にする依頼文と、過去 30 日の CI 失敗から残すテストを選ぶ依頼文がある
