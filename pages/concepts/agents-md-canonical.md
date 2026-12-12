# AGENTS.md を正本にしたクロスエージェント設定

> **TL;DR**: Claude Code（CLAUDE.md を読む）とCodex（AGENTS.md を読む）で同じフォルダ環境を使うには、共通指示を AGENTS.md に一本化し、CLAUDE.md は @AGENTS.md で取り込む薄い補足にする。ただし共通化できるのは「指示文」だけで、skills/agents/hooks/MCP のような実行機構はツールごとに入口を分ける必要がある。

```mermaid
flowchart TD
  CX["Codex"] --> AG["AGENTS.md\n（正本：共通指示）"]
  CC["Claude Code"] --> CL["CLAUDE.md\n（Claude固有の補足）"]
  CL -->|"@AGENTS.md でインポート"| AG
  AG --> SH["共通層: guidelines/ ・ scripts/"]
  AG --> EX["実行機構: skills/agents/commands/hooks/MCP\n→ ツールごとに入口を分ける（自動移植されない）"]
```

ツールが違えば最初に読む設定ファイルの名前も違う。Claude Code は `CLAUDE.md`、Codex は `AGENTS.md` を入口として読む。両方を使いたいからと同じ内容を両ファイルにベタ書きすると、片方だけ更新されて定義がズレる「二重管理」に陥る。これを避ける構造が、共通指示の正本を1ファイルに寄せ、もう片方からインポートする設計である。

正本に **AGENTS.md** を選ぶ理由は3つ。第一に、Claude Code には `@ファイル名` で別ファイルを取り込むインポート機構があり、CLAUDE.md の中に `@AGENTS.md` と書けば AGENTS.md の内容を読み込める。Codex 側には設定ファイル内で別ファイルを自動インポートする同等の仕組みがないため、Codex が直接読む AGENTS.md を正本にし、Claude Code がそれを取り込む向きが自然になる。第二に、Anthropic 公式ドキュメント（How Claude remembers your project）でも、既に AGENTS.md を使うリポジトリでは CLAUDE.md から `@AGENTS.md` で読み込めば両ツールが同じ指示を見られる、と共存パターンとして案内されている。第三に、CLAUDE.md は Claude Code 専用のファイル名だが、AGENTS.md は Codex をはじめ複数のコーディングエージェントが参照する事実上の共通指示ファイルとして広がっており、将来別ツールを足すときも汎用的に効く。

## 共通化できる層と、できない層

最大の落とし穴は「AGENTS.md に書けば Codex でも同じ環境が再現される」という誤解である。AGENTS.md に書いた内容は、Codex にとっては基本的に**指示文（参照ドキュメント）**にすぎない。一方で skills・agents・commands・hooks・MCP は、ただ読まれるドキュメントではなく**実行機構**である。Claude Code の `.claude/skills/` を読ませても Codex 側の登録済みスキルとして自動発火するわけではないし、`.claude/agents/` を読ませても Codex のカスタムエージェントとして起動するわけではない。「設定を読める」ことと「同じように動く」ことは別問題。

| 層 | 例 | 共通化の扱い |
|---|---|---|
| 共通指示 | 文体・参照フォルダ・承認ルール・ルーティング方針 | AGENTS.md に正本を置き CLAUDE.md は @import で取り込む |
| 共通参照 | `guidelines/` ・ `scripts/` | 両ツールから参照しやすいファイル群としてそのまま共有 |
| 実行機構 | skills / agents / commands / hooks / MCP | ツールごとに入口を分けて別々に登録・有効化する（自動移植されない） |

したがって、Claude Code で育てた環境を Codex でも近い感覚で使うには、(1) 設定ファイルを AGENTS.md に一本化したうえで、(2) Codex 側の実行環境を別途足す、の二段構えになる。subagent の起動方法・hooks の有効化・外部連携の承認は、見た目が揃っても挙動確認が要る部分として残る。

## 正本のサイズ上限

1ファイルに寄せると、正本は両ツールの読み込み上限の両方に収める必要がある。@Voxyz_ai（2026-10-07）は AGENTS.md を細くするよう勧め、根拠として2つの上限を挙げた。Claude Code のドキュメントは各ファイルを200行未満に保つよう書いており、長くなるほど Claude が指示に従わなくなる。Codex は既定で最大32KiBまでしか読まず、それを超えた部分は読み飛ばす。

200行のほうは「従う度合いが下がる」柔らかい上限、32KiBのほうは超えた分が文字どおり読まれない硬い上限で、性質が違う。正本の末尾に書いたルールほど Codex で黙って欠落する恐れがあるので、重要な指示は前に置き、詳細は別ファイルへ逃がす構成が安全と考えられる（推論）。200行基準の詳しい背景は [[concepts/claude-code-instruction-methods]] にある。

## 実践者の運用例

- **@showheyohtaki（2026-06-15）**: Claude の自動化系料金変更（2026-06-15 開始）をきっかけに、Claude Code 環境を Codex でも使えるよう棚卸しした実践として発信。自身は「10部門・約20人の仮想社員」を、guidelines/（思想と文体）・.claude/skills/（ワークフロー）・.claude/agents/（専門エージェント）・.claude/rules/（作業ルール）・hooks/（自動実行）・scripts/（よく使う処理）というフォルダ構成で運用していると述べる。棚卸しから移行までを人力で設計するのは重いとして、既存の Claude Code 環境を壊さず棚卸しして Codex 環境を構築する「一括移行プロンプト」を LINE で無料配布すると告知した（プロンプト本体は本ソースに含まれない）
- **@masahirochaen（チャエン・株式会社デジライズ代表、2026-08-29）**: Claude Code と Codex を併用する「二刀流」の設定と運用を保存版として投稿。大事なのは設定を丸ごとコピーすることではなく「どちらを使っても同じ基準で仕事が進む状態を作ること」だと述べ、こだわった点の筆頭に「共通ルールは AGENTS.md に1つだけ置く」を挙げる。残りの項目は添付画像内にあり本 vault では未捕捉。目的を設定の複製でなく基準の同一性に置く言い方は、本ページの「共通化できるのは指示文だけで、実行機構は別」という線引きと整合する（本 wiki の対応づけ）

## 問い

- このvault（CLAUDE.md と AGENTS.md がシンボリックリンクで同一内容）は既に一本化されているが、Codex 等から開いたとき skills/hooks の実行機構までは移植されない。Codex 側で発火させたいスキル・フックはどれで、どう別登録するか
- このvaultの CLAUDE.md（＝AGENTS.md）は200行・32KiBの両上限に収まっているか。収まらないなら、どの節をスキルや docs/ へ逃がすか
- @import で取り込む方式と、シンボリックリンクで同一ファイルを指す方式は、保守性・他ツール互換でどちらが優れるか
- 「共通指示 vs 実行機構」の線引きは、[[concepts/cursor-instruction-methods]] の5分類（AGENTS.md/Rules/Commands/Skills/Subagents）とどう対応するか
- @masahirochaen の言う「どちらを使っても同じ基準で仕事が進む」を満たす最小の共通層はどこまでか。共通ルール（AGENTS.md）だけで足りるか、レビュー基準・完了条件まで揃えて初めて二刀流と言えるか

## 関連

- [[concepts/cursor-instruction-methods]] — AGENTS.md を含む5つの指示手段を適用タイミング×再利用範囲×コンテキスト分離で使い分けるフレーム。本ページの「指示文 vs 実行機構」と同じ境界を別軸で整理
- [[concepts/ai-session-handover]] — AGENTS.md/Skill を後続エージェントへの引き継ぎ入口として使うパターン（こちらはセッション間、本ページはツール間の移植）
- [[concepts/claude-code-context-hierarchy]] — Memory/Slash commands/Permissions/MCP が同一4層構造に従う設定設計。設定をどこに置くかの軸
- [[concepts/claude-md-rules]] — CLAUDE.md/AGENTS.md に仕込む行動ルールの中身
- [[tools/claude-code]] — `@ファイル名` インポート機構を持つ側
- [[tools/openai-codex]] — AGENTS.md を入口として読む側
- [[tools/claude-code-mods]] — Claude Code 側の AGENTS.md 対応は `agents-md` Mod で実装され、`instructionFiles` で CLAUDE.md のみ／フォールバック／両方読み／組織管理のみを選べる（nogu の解説）
- [[concepts/open-knowledge-format]] — AGENTS.md/CLAUDE.md のアドホックな慣習を、フォーマットとして標準化しようとするGoogle Cloud発の仕様
- [[concepts/gpt-6-astra-skills-prompting]] — Codex チーム（Eric Provencher）が GPT-6 Astra 向けに AGENTS.md の各行を「まだ要るか」で再審査せよと述べる指針。正本に集めた後の減らし方の側
- [[concepts/no-backward-compat-agents-md]] — AGENTS.md に書く中身の一例：開発中・社内向けという前提を宣言して後方互換とデータ移行を止める1文（@sesere115・Codex）
- [[concepts/ai-coding-loop-formal]] — AGENTS.md のグローバルプロンプトは基本書かず、選択肢が複数あるときの判断基準と一般的でない制約だけ書くという中身側の方針（mizchi）
- [[papers/2026-xu-stale-instruction-files]] — CLAUDE.md / AGENTS.md が古くなるとコードより優先されることを Claude Code と Codex CLI の両方で実測した研究（Xu & Wu）。対策の 1 文は `~/.claude/CLAUDE.md` と `~/.codex/AGENTS.md` の両ユーザーレベルファイルに同文を置く
- [[papers/2026-tsuchida-agents-md-wording]] — 1 つの AGENTS.md を複数のハーネス／モデルで共有すると、ある環境で選んだ書き方が別の環境で同じように守られるとは限らない（言い切りが勝つか理由つきが勝つかが組み合わせで入れ替わる）ことを実測した研究（Tsuchida ら・NAIST）。正本を 1 本化する運用の注意点
- [[tools/projects-core]] — Yuichi Uemura（@u1）の plugin。AGENTS.md をルート・グループ・プロジェクトの最大 3 階層で書き、claude.ai のプロジェクト指示へ毎時反映する
