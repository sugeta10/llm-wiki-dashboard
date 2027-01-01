# slop 対策としての形式検証（Latent Space の業界整理）

> **TL;DR**: Latent Space が 2026-11-20 の記事で、AI が書くコードの品質問題（slop）への対策として形式検証を取り上げ、AI が証明を書き証明支援系 Lean が検査する方式を軸に &Truth・Harmonic・Theorem・Axiom Math の 4 社の取り組みを整理した。iwashi（@iwashi86）がこれを日本語の箇条書きメモにしている。

```mermaid
flowchart LR
  S["開発者: 仕様をエージェントと詰める"] --> A["AI エージェント: コードと証明を書く"]
  A <-- "裏で連携" --> L["形式検証ツール: Lean などが証明を検査"]
  A --> O["最初から動くコード"]
```

テストを走らせる、AI に自分の出力を批評させる、別のモデルに判定させる、という今の「検証」は多くの問題を見つけるが、見つけ終わったかどうかを教えてくれない。記事が取材した Clark Barrett（&Truth 共同創業者・共同 CEO、Stanford 大学教授、自動推論エンジン cvc5 の共同開発者）は、形式検証との主な違いを「いつ終わったと分かるか」だと述べ、既存の手段では「全部見つけたのか、使っているツールでは見つけられない問題がまだ 1 つ潜んでいるのか」が確信できないと説明している。形式検証は、ソフトウェアやハードウェアの正しさを数学的な証明と論理で確かめる手法で、記事は AI の数学能力の伸びによってこれを提供する AI 企業が増えたと書いている。

iwashi（Yoshimasa Iwase、NTT ドコモビジネスの EM と自己紹介）は 2026-11-29 の X ポストで「形式検証の記事が増えてきた」と前置きし、この記事を箇条書きで要約した。本ページの記述は記事本文に基づき、iwashi のメモと記事で内容が違う箇所は下の節にまとめた。

## いま使われている形式検証

記事によると、cvc5 は SMT（satisfiability modulo theories）のソルバーで、Amazon のエージェント型開発環境 Kiro では仕様の分析とテスト生成に使われている。Barrett は、自分のツールが研究室のアイデアから「Amazon の本番パイプラインで 1 日に何十億回も呼ばれる」ものになったと語っている。

## Lean の役割

Lean はオープンソースのプログラミング言語兼証明支援系である。Barrett は Lean の働きを「間違えていないことを確かめるだけ」の「数学のための非常に高度なチェッカー」と説明している。証明を書くのは AI や自動推論の技法で、Lean は書かれた証明の各段階を検査する。Harmonic は自社サイトで、同社の自動定理証明器 Aristotle では AI が証明を書き Lean が全段階を検査するので、結果は AI が正しいことに依存しないと述べている。

記事は直近の数学の話題として、Anthropic の数学者 Levent Alpöge が Claude を使って 167 年来のリーマン予想を証明したと主張し、その証明を Lean で公開したという報道に触れている（この主張の扱いは [[concepts/superintelligence-is-arriving]] に報道と異論を収録している）。

## 4 社の取り組み

次の表は記事に書かれている範囲の転記である（日本語訳は wiki 側による。空欄にあたる項目は記事に記載が無い）。

| 企業 | 製品・ツール | 記事が書いている狙い |
|---|---|---|
| &Truth（読みは「and truth」、新規参入） | &Atlas（世界のオープンソースコードの地図、C 言語から開始）／Lean の上に作る「verification machine」 | どの言語のコードでも読み、厳密に述べられた要件を満たすかを証明し、人間が全行を理解しなくても信頼できるようにする。セキュリティが主要な焦点で、Barrett は世界中の C コードがメモリ安全かを確かめ、安全でなければ問題の箇所を示す使い方を挙げた |
| Harmonic | Aristotle（自動定理証明器） | AI が証明を書き Lean が全段階を検査する |
| Axiom Math | AxiomProver（Lean の証明を生成する AI システム）／AXLE（証明を探索・検証・操作するツールキット） | 形式検証を、数学的推論システムの学習に正しさのフィードバックを与えるために使う。CEO の Carina Hong は 6 月の Latent Space の取材で、形式検証は誤りや幻覚を取り除くだけでなく「brilliance を拡大すること」「超知能のこと」だと述べた |
| Theorem | 記事に製品名の記載なし | セキュリティが焦点。自社サイトで「検証は、攻撃者が規模を拡大しても持ちこたえる唯一の防御」と述べる。Anthropic と協業し、LLM が形式的なソフトウェア検証をはるかに大きな規模で実行可能にしつつあるという題のブログ記事を出した |

Theorem と Anthropic の記事について、Latent Space は次の点を紹介している。形式検証は現状トークンを多く使うが効率は上がりつつあり、36 件の小さな検証課題で Opus 5.5 は Opus 5 より約 40% 少ないトークンで 50% の解決率に達したと Anthropic が報告した。両社は「LLM-scaled formal verification」を、これまで現実的でなかった規模でセキュリティの保証を与える有望な方法と位置づけている。記事に載っている Anthropic の図は Lean でなく Rocq を使った例である。

## 開発者の作業はどう変わるか

&Truth は自社サイトで、開発者は vibe-coding から「veri-coding」へ移ると述べている。Barrett の説明では、検証の仕組みをエージェントにつなぐと、作りたいものを頼む流れは変わらず、仕様をエージェントと詰める作業が少し加わり、エージェントが裏で形式検証ツールと連携する。Barrett は、利用者から見た違いは「コードが最初から動くこと以外ほとんど無い」と語っている。記事はここから、開発者の時間はコードを書くことやコードレビューよりも、仕様を書くこととレビューに多く使われるようになると書いている（原文は「spec writing and reviewing」）。

## iwashi のメモと記事の違い

- **Harmonic が入っていない**。iwashi のメモが挙げる企業は &Truth・Axiom Math・Theorem の 3 社で、記事が扱う Harmonic と Aristotle には触れていない
- **「成果物の検証」は記事の別の節に由来する**。iwashi は人間の時間の使い道を「仕様の設計と成果物の検証」とまとめている。記事の該当段落の表現は「spec writing and reviewing」で、エージェントが納めたものの正しさを人間が確かめる必要は末尾の節「Verify all the outcomes」に書かれている。iwashi のメモは 2 つの節をまとめた表現と考えられる
- 数値と固有名（cvc5 が 1 日何十億回・&Truth の C 言語とメモリ安全性・Theorem と Anthropic の協業）は記事と一致している

## 位置づけ（wiki 側の読み）

以下は wiki 側の推論で、記事や iwashi の主張ではない。

- **記事は提供企業への取材に基づく**。発言の中心は &Truth の共同 CEO で、他 3 社の記述は各社サイトと過去の取材からの引用である。形式検証の限界についての記述は記事に無い。[[concepts/vibe-formal-methods]] の Kuniwak は、AI 対話だけで Lean や TLA+ を使うと、AI が推測した緩い仕様や、モデルと実装のずれによって、利用者が思う保証範囲と実際の保証範囲が食い違うことを実験で示している。Barrett の言う「いつ終わったと分かるか」は、仕様が正しく書けていることを前提にした終わりであり、「仕様を詰める作業が少し加わる」という部分に Kuniwak の指摘する難所が集まっていると考えられる。
- **同じ結論への 3 つめの経路**。[[concepts/verification-engineering]] では Shopify CEO が、最重要の仕事は検証エンジニアリングで形式検証が主役になると述べたと iwashi がメモしている。[[concepts/ai-coding-loop-formal]] では mizchi が TLA+・Quint・Z3・Lean・Alloy の使い分けを実務から棚卸ししている。本ページは提供企業からの整理で、経営者・実務者・提供企業の三者が「人間の仕事は仕様と検証へ移る」という同じ向きを述べていることになる。
- **既存の検証手段を置き換える話ではない**。[[concepts/agent-era-verification]] で Addy Osmani が挙げる E2E・プロパティ・差分の 3 種の検査は、Barrett も「非常に良い」「大量の問題を見つける」と認めている手段にあたる。違いは終わりの判定だけで、どの範囲のコードに証明の費用を払うかは記事に書かれていない。

## 観察ログ（未検証）

- 2026-12-10: 「36 件の小さな検証課題で Opus 5.5 が Opus 5 より約 40% 少ないトークンで 50% の解決率」は Latent Space による Anthropic のブログ記事の紹介で、元記事（anthropic.com/research/formal-verification）は未収集。「cvc5 が Amazon で 1 日何十億回」は Barrett 本人の発言
- 2026-12-10: 記事の署名は取得したページのメタ情報から確認できなかった。末尾の節が言及する「outcome engineering」の提唱者は、埋め込みが取得できず本文から分からない

## 問い

- Anthropic と Theorem のブログ記事は、36 件の課題の内容と、検証できたコードの規模をどう書いているか（元記事を取り込んで確かめる）
- 仕様が誤っていたときに veri-coding の流れはどこで気づけるか。Kuniwak の感度分析（mutation testing）を仕様に当てる工程は、4 社の製品に含まれているか
- この vault のスクリプト群で、証明の費用に見合う対象はあるか。状態遷移を持つ取り込みキューの処理は TLA+ のような軽い手法のほうが先ではないか

## 関連

- [[concepts/vibe-formal-methods]] — AI 対話だけで形式手法を使うときの保証範囲のずれ（Kuniwak）。本ページの企業が前提にする「仕様を詰める」工程の難しさを扱う
- [[concepts/verification-engineering]] — 同じ iwashi のメモ。Shopify CEO が形式検証を検証エンジニアリングの主役と述べたという記録
- [[concepts/ai-coding-loop-formal]] — mizchi による形式手法の使い分け（TLA+／Quint・Z3・Lean・Alloy）の実務での棚卸し
- [[concepts/agent-era-verification]] — Claude Code チームの検証工程（Addy Osmani）。Barrett が「終わりが分からない」とした既存手段の現在の運用
- [[concepts/superintelligence-is-arriving]] — Lean で書かれたリーマン予想の証明主張を前提にした Alexandr Wang の論考と、その報道
- [[companies/anthropic]] — Theorem と協業して LLM による大規模な形式検証の記事を出した企業
- [[concepts/etriel-research-swarm]] — AI の成果を Lean の証明検査つきで公開した個人の例（Yuki Obuchi の ETRIEL）。README は査読なしの研究ノートと明記
- [[concepts/agent-determinism-techniques]] — Lauren（@poteto）の技法の 7 分類の一覧。形式手法（TLA+・Lean や Coq・Z3）を 4 番目の分類に置く
- [[concepts/agent-verification-loop-lean-fast-robust]] — Warp の Ben Holmes の記事。プロパティテストとモデル検査の先に、証明つきの言語として Bend・Rattle・Blood を紹介する
