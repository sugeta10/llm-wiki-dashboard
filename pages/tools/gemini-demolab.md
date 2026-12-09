# Gemini DemoLab（Gemini チームのスキル集と deep-research スキル）

> **TL;DR**: Gemini チームが GitHub の google-gemini/demolab で公開しているエージェントスキル集（Apache 2.0）。収録 3 本のうち deep-research は、主担当のエージェントが並列のサブエージェントに調査を割り振り、一次情報で裏を取って引用つきの報告書にまとめる手順を 5 ステップで書いたもので、Claude Code・Cursor・Codex などにも入れられる。

```mermaid
flowchart TD
  A["1. Orient: 範囲を確かめ 3〜5 の副質問に分ける"] --> B["2. Gather: research サブエージェントを並列に起動"]
  B --> C["3. Evidence: 一次情報で確認し引用を返させる"]
  C --> D["4. Gaps: 止まった担当を打ち切り 追加調査は 1 回"]
  D --> E["5. Synthesize: 引用つき報告書を書く"]
```

調査を 1 体のエージェントに任せると、検索結果の抜粋をそのまま根拠にしたり、1 つの切り口を掘り続けて終わらなかったりする。deep-research スキルの SKILL.md は、この 2 点に対して「副質問を重ならないよう分けて並列に走らせる」「検索回数の上限に達したら、確認できた分と残った空白を返させる」という予算つきの分業で答えている。あきらパパ（@akira_papa_IT、システム開発とプログラミング教育を仕事にしていると自己紹介する個人）は 2026-11-28 の X ポストで、Google の Deep Research のスキルがオープンソースで公開され Claude Code・Codex・Cursor でも動かせると紹介し、手順が 5 ステップだけで作り込みの跡が分かるので、これを見て自分のディープリサーチスキルを自作するのがおすすめだと述べた。

## リポジトリの位置づけ

README は DemoLab を「Gemini チームによる、クリエイティブ・フロントエンド・実験的なエージェントスキルのライブラリ」と説明している。末尾の Disclaimer には、Google が公式にサポートする製品ではなく、Google のオープンソース脆弱性報奨プログラムの対象でもないと書かれている。Gemini API・Live API・公式 SDK を扱うスキルは別リポジトリの google-gemini/gemini-skills にあると README は案内している。

収録スキルは次の 3 本（README の表からの転記、日本語訳は wiki 側による）。

| スキル | README の説明 |
|---|---|
| `deep-research` | 並列のサブエージェントを起動し、各自が検索・一次情報の確認を行い、引用つきの報告書に統合する、複雑な主題のマルチエージェント調査 |
| `gemini-frontend-design` | 依頼内容に合わせて洗練された Web サイト・Web アプリを設計し作る。最初の画面の形式・レイアウト・色・タイポグラフィ・独自の画像・コピー・モーションを扱う |
| `nano-banana-parallax` | Gemini Nano Banana 3 の透過画像・Node.js と sharp の RGBA パイプライン・Playwright のピクセルコントラスト QA を使い、スクロール連動の 4K 多層 2.5D パララックスのストーリーサイトを作る |

## deep-research の 5 ステップ

SKILL.md は冒頭でエージェントに「並列のサブエージェントを指揮する主任研究者として振る舞い、根拠のある報告書に統合せよ」と指示し、続けて次の 5 ステップを置いている。description には、広い調査・多角的な調査・網羅的な比較に使い、単純な事実確認には使わないと書かれている。

1. **方向を定める**。範囲の確認は本当に曖昧なときだけ行う。不慣れな主題なら全体像をつかむ検索を 1 回走らせる。狭い問いや単一の事実確認は直接答えるかサブエージェントを多くて 2 体にとどめ、広い主題は重ならない 3〜5 の副質問に分ける（遅いモデルや思考量の多いモデルでは 2〜3 に抑える）
2. **並列に集める**。`research` サブエージェントを同時に起動する。副質問がライブのページやログインが要るページの全文読みを必要とするときは `browser` を使う。サブエージェントのツールが無い環境では検索の各系統を自分で実行する。各サブエージェントには別々の切り口・期間・情報源の範囲と、Web 検索またはツール操作 8〜12 回までの予算を渡す
3. **根拠を一次情報に保つ**。検索結果の抜粋でなく一次情報で主張を確かめ、重要な数値には原文の引用か生の出力を付けるようサブエージェントに伝える。予算に達したときは同じ検索を繰り返さず、確認できた部分的な発見と残った空白を返させる
4. **空白を埋め、遅い担当で止まらない**。結果は届いた順に読む。大半が終わって 1 系統だけ止まっているなら、その担当を打ち切って先へ進む。重要な空白が残る場合だけ的を絞った追加調査を 1 回行い、検証用のサブエージェントを新しく立てるのは重大な判断に使う報告書かデータの多い報告書に限る
5. **統合する**。セッションの成果物ディレクトリがあればそこへ、ヘッドレス実行なら返信に、最終報告書を書く。文体は Simplified Technical English、引用はクリックできるインライン形式、冒頭に 2 文の要約を置き、情報源が食い違うかデータが欠けるときは短い Unresolved 節を付ける。成果物を書いたときのチャット出力は短い案内と主な判断だけにする

SKILL.md の frontmatter は author を Google Gemini、version を 1.0.0 としている。

## README が示す評価

README の Performance 節は次のように書いている。いずれも Gemini チームの自己評価で、評価データや手順はリポジトリに含まれていない。

- `deep-research`: Gemini 4 モデルでの数百回のブラインド評価で、審査者はこのスキルを使った出力を 90% 超の割合で好んだ
- `gemini-frontend-design`: 利用者は、スキルなしの出力に対して 67%、人気のあるサードパーティ製フロントエンドデザインスキルに対して 75% の割合で、このスキルを使った出力を好んだ。README は、モデルごとにデザインの癖があり、このスキルは Gemini 4 モデルから最良の結果を引き出すために書いたと説明している
- `nano-banana-parallax`: README は Nano Banana 3 を、画像の透過をネイティブに扱える最初の Nano Banana モデルと説明し、レイアウトの一貫性・被写体が隠れないこと・WCAG コントラスト・Playwright による自動 QA を広く試験したと書いている

## インストール

README は個別のスキルを入れる方法を推奨とし、次の経路を載せている（コマンドは README からの転記）。

| 経路 | コマンド |
|---|---|
| Vercel skills CLI | `npx skills add google-gemini/demolab --skill deep-research` |
| Context7 skills CLI | `npx ctx7 skills install /google-gemini/demolab deep-research` |
| Antigravity | `agy plugin install https://github.com/google-gemini/demolab` |
| Claude Code | `/plugin marketplace add google-gemini/demolab` の後に `/plugin install demolab@demolab` |
| Cursor | `/add-plugin google-gemini/demolab` |
| OpenAI Codex | `codex plugin marketplace add https://github.com/google-gemini/demolab` の後に `codex plugin add demolab@demolab` |

## 位置づけ（wiki 側の読み）

以下は wiki 側の推論で、Gemini チームやあきらパパの主張ではない。

- **製品の Deep Research そのものの公開ではないと考えられる**。README と SKILL.md に、Gemini アプリや API の Deep Research 機能と同じ実装だという記述は無い。公開されたのは、コーディングエージェントに調査の進め方を教える 5 ステップの手順書である。API 経由で Google の Deep Research エージェントを呼ぶ経路は [[tools/gemini-api-cli]] の `agent run` にあり、こちらは調査を Google のサーバーで実行させる方式、本スキルは手元のエージェントとその検索ツールで実行する方式という違いがある。
- **「90% 超」は Gemini 4 モデルでの値**。あきらパパが書くとおりスキルは Claude Code・Codex・Cursor に入れられるが、README の評価は Gemini 4 モデルで行われており、他のモデルで同じ差が出るかは書かれていない。`research` と `browser` というサブエージェント名も実行環境が用意している前提で、無い環境では手順 2 の代替（自分で検索の各系統を実行する）に切り替わる。
- **手順の大半は止め方の指定**。5 ステップのうち、副質問の数の上限・検索 8〜12 回の予算・予算切れ時の返し方・止まった担当の打ち切り・追加調査は 1 回という指定は、どれも調査を終わらせるための条件である。[[concepts/multi-agent-patterns]] の Fan-Out 型に、各担当の予算と打ち切りの規則を足した形と読める。[[concepts/single-agent-loop]] はサブエージェントを主ループに畳む方向を示す Anthropic の記事で、本スキルも狭い問いでは直接答えるよう書いており、分業を常に選ぶ設計ではない。
- **報告書の文体に制御言語を指定している**。手順 5 の Simplified Technical English は、[[concepts/asd-ste100-llm-writing]] で Andrej Karpathy が LLM の説明を読みやすくする tip として挙げた ASD-STE100 と同じ系統の指定と考えられる。

## 観察ログ（未検証）

- 2026-12-10: 「数百回のブラインド評価で 90% 超」「67%／75%」は README の自己申告で、比較対象の出力・審査者・課題の内訳は公開されていない。GitHub API で確認したスター数は 6,365、deep-research の SKILL.md は 2026-11-27 のコミット 1 件で追加されている

## 問い

- この vault の調査系スキル（wiki-research-radar など）に、検索回数の予算と「予算切れなら確認済みの分と空白を返す」という返し方を入れると、調査が終わらない事例は減るか
- Claude Code に入れて同じ問いをスキルあり・なしで走らせたとき、Gemini 4 での「90% 超」に近い差が出るか（[[papers/2026-li-skillsbench]] の対試験の考え方で確かめられる）
- `gemini-frontend-design` と、[[tools/ui-skills]] に載っている他社製デザインスキルは、指示の中身がどこで違うか（SKILL.md 本文は未収集）

## 関連

- [[tools/gemini-api-cli]] — Google 公式の CLI。Google の Deep Research エージェントを API 経由で呼ぶ経路で、本スキルは手元のエージェントに調査手順を持たせる経路
- [[concepts/multi-agent-patterns]] — Fan-Out 型のマルチエージェント設計。本スキルはその型に予算と打ち切りの規則を足した実例
- [[tools/claude-code-subagents]] — Claude Code のサブエージェント。本スキルの手順 2 を Claude Code で実行するときの実体
- [[concepts/single-agent-loop]] — サブエージェントを主ループに畳む Anthropic Applied AI の記事。分業する条件を絞る向きの議論
- [[concepts/asd-ste100-llm-writing]] — 制御言語 ASD-STE100 で LLM に説明させる Karpathy の tip。本スキルは報告書の文体に Simplified Technical English を指定している
- [[tools/ui-skills]] — UI 向けスキルのカタログ。本リポジトリの `gemini-frontend-design` と同じ用途のスキル群
- [[companies/google]] — Gemini チームの所属先。README は公式サポート製品ではないと断っている
