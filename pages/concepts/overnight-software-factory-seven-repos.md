# 「夜通しのソフトウェア工場」と 7 つのリポジトリ（小码哥による Lauren Tan の手法の紹介）

> **TL;DR**: 中国語圏の開発者である小码哥（@objboya）が、Grok Bot チームの Lauren Tan（@poteto）の開発手法を「寝ている間に AI のチームがコードを書き、テストし、PR を合併する工場」として 4 つの要点と 7 つの公開リポジトリにまとめた X 投稿。4 つの要点は、コードを書かない主管 Bot・録画の証拠がなければ合併しない自動検収・失敗を Lint 規則と記憶に固定すること・就寝前の一文と高リスク操作の承認境界である。ただし Lauren 本人が「夜通しの工場」という一式を発表した投稿は取得した範囲に無く、この枠組みは 4 日前の Codez（@0xCodez）の投稿を起点にした第三者の再構成だと考えられる。

小码哥の投稿は「昨夜は pstack に驚き、今日は彼女が完全に公開した『通宵软件工厂（夜通しのソフトウェア工場）』のやり方を見た」という書き出しで、Lauren 個人が 1 か月に 3,127 本、チーム全体で月 10,926 本の PR を合併し、ロールバック率は 200 分の 1 だと紹介する。小码哥はこれを「AI でコードを書く」段階ではなく「24 時間閉まらない無人のソフトウェア工場」だと表現し、中心にあるのは 1 体の AI を走らせ続けることではなく、実在の開発チームの工程をエージェントの中へ移したことだと述べる。

小码哥は X のプロフィールで、昼はコードを書き夜は自分の最初の iOS アプリを作っている個人開発者だと自己紹介している。Lauren のチームの一員ではなく、投稿に Lauren の一次資料へのリンクは無い。以下の 4 つの要点と数字は小码哥の投稿からの転記で、Lauren の発言と照合できたものは「出どころの確認」の節に分けて書く。

```mermaid
flowchart LR
  A["就寝前の一文"] --> B["主管 Bot が割り振る"]
  B --> C["実装する Bot"]
  C --> D["Playwright で操作を録画"]
  D --> E["Bombadil で破壊的テスト"]
  E --> F{"録画の証拠があるか"}
  F -- ある --> G["合併"]
  F -- ない --> C
  G --> H["朝に動画で検収"]
  H --> I["失敗を Lint 規則と記憶へ"]
  I --> B
```

図は小码哥の 4 つの要点を wiki 側で 1 本の流れに並べたもので、投稿に図は無い。

## 4 つの要点（小码哥の投稿からの転記）

1. **コードを書かない主管 Bot を置く**。主管 Bot は仕事の割り振りと管理だけを担当する
2. **仕事の多くを自動検収に置く**。書き終えただけでは完了にせず、Playwright で自動操作して画面を録画し、Bombadil で粗探しの破壊的テストをする。録画の証拠が無いものは合併しない。人は起きてから動画だけを見て検収する
3. **一度失敗したら、誤った例をすぐ消し、Lint 規則と永続的な記憶に固定する**。小码哥はこれで工場が回るほど安定すると書く
4. **就寝前に一文の指示を出す**。文面は「もう寝る。この一群のタスクを続けて処理し、CI がたまに失敗しても、できるだけ夜明けまでに合併し終えて」で、ログインや支払いといった高リスクの操作には承認の境界を固定しておく

## 7 つのリポジトリ（投稿のリンクと GitHub の記載）

小码哥は「この工場で使われている 7 つの公開リポジトリ」として次を挙げる。役割の列は小码哥の説明、description の列は 2026-12-31 に GitHub API が返した各リポジトリの説明文である。

| 小码哥が書く役割 | リポジトリ | GitHub の description | 最終 push |
|---|---|---|---|
| 複数エージェントの編成 | [poteto/noodle](https://github.com/poteto/noodle) | Orchestrate agents using skills | 2026-03-19 |
| 中核の 60 スキル | [cursor/plugins の pstack](https://github.com/cursor/plugins/tree/main/pstack) | （ディレクトリの実在だけ確認） | — |
| 古いコードの構造の整理 | [poteto/how](https://github.com/poteto/how) | skill for explaining architecture | 2026-04-14 |
| 検収の流れの例 | [poteto/verification-skill-example](https://github.com/poteto/verification-skill-example) | Example: project-local verification skill + large-app feature map (fictional Atlas / Harbor Labs) | 2026-07-30 |
| 自動操作と録画 | [microsoft/playwright](https://github.com/microsoft/playwright) | Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API. | 2026-12-31 |
| 破壊的な粗探しのテスト | [antithesishq/bombadil](https://github.com/antithesishq/bombadil) | Property-based testing for web and terminal UIs | 2026-12-30 |
| 永続的な記憶と振り返り | [poteto/brainmaxxing](https://github.com/poteto/brainmaxxing) | stupid simple persistent memory and skill improvement | 2026-02-27 |

7 本とも実在する。Lauren 個人の 4 本のうち noodle・how・brainmaxxing は最終 push が 2026 年 2〜4 月で、小码哥が引く月 10,926 本という数字の時期（他の投稿によると 2026 年 10 月）より半年ほど前から更新されていない。このため、3 本が現在の Grok Bot チームの工程でそのまま使われているとは、リポジトリの記録からは言えないと考えられる。README とコードは読んでいない。

## 出どころの確認（wiki 側の調査）

小码哥は Lauren が「完全に公開した」と書くが、その元になる Lauren の投稿は見つからなかった。確かめた範囲は次のとおりである。

- **Lauren 本人の直近の投稿に該当するものが無い**。X の検索で 2026-12-24 から 12-31 までの Lauren の投稿（返信を除く 17 件）を取得したが、「夜通しの工場」や 7 リポジトリの一式を示す投稿は無かった。overnight・sleep・bombadil・3,127・10,926 などの語で返信を含めて検索した結果も 0 件だった。検索できるのは過去 7 日分だけで、それより前の投稿と、講演・ポッドキャストは確かめていない
- **同じ枠組みの最も早い投稿は Codez のもの**。Codez（@0xCodez・プロフィールは Content creator）は 2026-12-26 に「Lauren Tan shared her personal setup and 10 GitHub repos for building software factories overnight」と書き、INTENT・AGENTS・CODEBASE・PROOF・MATH の 5 層と 10 本のリポジトリを並べた。小码哥の 7 本は、この 10 本から React Compiler・TLA+・Lean を除いたものと一致する。Codez の「overnight」は「一晩で工場を作る」とも「夜のあいだ動かす」とも読め、Codez が引用しているのは Lauren の投稿ではなく、別の著者 Movez（@0xMovez）が GPT-6.3 Astra で夜間に走らせる手順を書いた X 記事である
- **チームの規模と品質の数字は、既存ページの記録と整合する**。[[concepts/organic-architecture]] は、Lauren の AI Engineer の講演の説明文として「月 11,000 PR・revert 率約 0.5%」を記録している。小码哥の 10,926 本と 200 分の 1（0.5%）はこれと合う。個人で月 3,127 本という数字は、この wiki が持つ Lauren の一次資料には無い
- **要点の一部は Lauren の既知の主張と重なる**。録画や画面の証拠で検収する考え方は、[[concepts/organic-architecture]] の「コードレビューの工程が検証用の成果物を確認するものになった」という記述と重なる。失敗を Lint 規則へ移す考え方は、[[concepts/agent-determinism-techniques]] の 7 分類（エージェントの判断を決定論的な検査へ移す）と重なる。就寝前の一文の文面と、主管 Bot という役割の名前は、Lauren の一次資料では確認できていない

Lauren 自身は 2026-12-29 の投稿で、新しいプロジェクトについて別の描き方をしている。プロジェクトはすべて Grok の @build で管理され、Lauren は主コーディネーターの Project とやり取りしながら研究と方向づけを続けていて、「まだかなりループの中にいる」と書く。さらに「スキルと構造化されていない文章はとても少ない。代わりに機械的な強制と極端な Shift Left が大量にある」と述べ、詳細は今後共有するとしている。小码哥が「中核の 60 スキル」を挙げるのに対し、本人はスキルを減らす方向を語っていて、これは [[concepts/principles-goals-research-three-skills]] の「2027 年には 3 つのスキルで足りる」という投稿とも向きが同じである。

Lauren は 2026-12-27 にも「PR の本数というミームについて多くの人が気づいていないこと（what a lot of people miss）」として、品質を妥協せずにチームの速度を加速させることが長期の競争を決め、それには難しいエンジニアリングの仕事への献身が要ると書いている。PR の本数だけを前面に出す紹介のされ方に、本人が補足を入れた形だと考えられる。

## この投稿から持ち帰れること（wiki 側の読み）

小码哥の投稿は、出どころを割り引いても、手順の順序について 1 つの読みを与える。4 つの要点のうち 2 番（録画の証拠がなければ合併しない）と 3 番（失敗を Lint 規則へ）は、夜間かどうかに関係なく検査を機械に移す仕組みで、4 番（就寝前の一文）はその仕組みがあって初めて安全に使える指示だと考えられる。Codez の投稿も「失敗を Lint 規則にする→エージェントが写す古いコードを消す→1 体に自分の仕事を証明させる→それからエージェントを増やす」という順序を示し、エージェントを増やすところから始めると質の低いコードが速く出るだけだと書いている。

就寝前の一文だけを取り出すなら、[[concepts/overnight-delegation-prompt]] の「8 時間お願いプロンプト」と同じ型である。あちらは製品の機能に乗せた 1 文の委任で、小码哥の描く工場は同じ 1 文の手前に、割り振り・録画・破壊的テスト・承認境界を置いている点が違う。

## 観察ログ（未検証）

- 2026-12-30: Lauren 個人が 1 か月に 3,127 本の PR を合併したという数字。小码哥を含む複数の第三者の投稿に出るが、Lauren の一次資料では未確認
- 2026-12-30: 同じ話題の他の投稿に出る数字（月の合併 PR が 6 月の 809 本から 10 月の 10,926 本へ、Lint 規則が 7 から 167 へ、冗長なコメントが 65,824 から 1,227 へ）。出どころは未確認で、Lauren の AI Engineer の講演の字幕にあたれば確かめられると考えられる

## 問い

- Lauren の AI Engineer の講演（17 分 31 秒）の字幕に、3,127 本・809 本・Lint 規則 167 本の数字と、就寝前の一文は出てくるか。[[concepts/organic-architecture]] は講演の字幕を未収集としている
- Lauren が「今後共有する」とした新しいプロジェクトの詳細（機械的な強制と Shift Left の中身）が出たら、本ページの 4 つの要点と照合する
- 録画の証拠を合併の条件にする運用は、このリポジトリの自動ジョブの検証に使えるか。画面を持たない処理では、録画の代わりに何を証拠にするか
- noodle・how・brainmaxxing は pstack に吸収されたのか、別の用途で残っているのか。[[tools/pstack]] のページには 3 本の名前が出てこないので、各リポジトリの README を読んで確かめる

## 関連

- [[tools/pstack]] — 小码哥が「中核の 60 スキル」と呼ぶ Lauren のスキル群。README の転記がある
- [[concepts/organic-architecture]] — Lauren の AI Engineer の講演。月 11,000 PR・revert 率約 0.5% と検証への投資の一次に近い記録
- [[concepts/agent-determinism-techniques]] — Lauren が「software factory」という語の代わりに示した技法の 7 分類
- [[concepts/principles-goals-research-three-skills]] — Lauren の 3 スキルの投稿。スキルを減らす方向の本人の発言
- [[concepts/overnight-delegation-prompt]] — 就寝前の一文で委任するプロンプト。本ページの 4 番と同じ型
- [[concepts/harness-engineering-roadmap]] — 本ページの枠組みの起点と考えられる Codez（@0xCodez）が整理した別の構築ロードマップ
