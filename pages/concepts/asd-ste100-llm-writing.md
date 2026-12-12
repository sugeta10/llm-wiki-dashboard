# ASD-STE100 で LLM に説明させる｜制御言語で出力を読みやすくする

> 📌 X bookmark: 64,763（2026-10-03 時点）

[[people/andrej-karpathy]] が「これから言語モデルの出力を理解することにずっと多くの時間を使うことになる」と前置きし、そのための tips の1つ目（Writing）として挙げた手法。LLM に何かを説明させるとき、**ASD-STE100** で書くよう頼むとうまくいった、と Karpathy は述べている。ASD-STE100 は語彙と文法を制限した**制御言語（controlled language）**の仕様で、Karpathy はこれが元々何のために作られたかを説明しかけたところでポストの本文が途切れている（続きと添付画像は未収集）。

wiki 側の補足として、ASD-STE100 は一般に Simplified Technical English（STE）と呼ばれ、航空宇宙・防衛分野の整備マニュアルを非ネイティブの読み手にも誤解なく読ませるために作られた規格として知られる。承認語彙を1語1義に絞り、短い文・能動態・1文1指示を求める。LLM の出力は語彙が華美で一文が長く、読み手が「わかった気」になりやすい。そこへ制約の明確な既存仕様を名指しで指定すると、文体指示を一から書くより少ない言葉で出力の形を揃えられる、という点が効く理由だと考えられる（Karpathy 自身の説明は未収集なので、これは推論）。

Karpathy の前置きは、LLM の出力量が増えて人間側の「読んで理解する」工程が重くなる、という見立てとして読める。[[concepts/cognitive-debt]] が扱う「AI の生成速度に人間の理解が追いつかない」問題に対し、出力側の書き方を制約して理解コストを下げる打ち手と位置づけられる。日本語出力の癖を事後に機械検査する [[concepts/llm-japanese-style-hooks]] とは、生成時の指示で縛るか、生成後に検査するかの違いがある。

## 問い

- ポストの続き（ASD-STE100 の由来以降の tips 2つ目以降）と添付画像の内容は何か。原ポストを取り直す
- 日本語の出力に同等の「名指しできる制御言語仕様」はあるか（例: やさしい日本語）。wiki ページや weekly の説明文で試すと読みやすさは上がるか
- 制御言語で書かせると、専門概念の説明の正確さが落ちる（承認語彙で言い換えられない語が出る）ことはないか

## 関連

- [[people/andrej-karpathy]] — 本手法を紹介した発信者
- [[concepts/cognitive-debt]] — AI の出力に人間の理解が追いつかない問題。本手法は出力の書き方側から理解コストを下げる
- [[concepts/llm-japanese-style-hooks]] — LLM の文体の癖を生成後に Hook で検査する手法。本手法は生成時に仕様で縛る側
- [[concepts/dsl-as-harness]] — @snakajima が本ポストへの返信で紹介した、DSL でエージェントの出力を縛る設計論。制御言語を DSL の一種として並べた
- [[concepts/feynman-technique-ai-era]] — 「わかった気」を説明で検証する学習法。読む側の理解を確かめる別方向の打ち手
- [[tools/gemini-demolab]] — Gemini チームの deep-research スキル。最終報告書の文体に Simplified Technical English を指定している
- [[concepts/good-writing-useful-clear-yours]] — Addy Osmani の文章指針。ASD-STE100 での書き直しを、モデルが 1 分で済ませる機械的な指示の例に挙げる
