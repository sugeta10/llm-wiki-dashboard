# Claude Forward Deployed Engineer path

> **TL;DR**: Anthropic がパートナー向け学習サイトに置いた FDE（顧客の現場に入って AI を業務に組み込むエンジニア）向けの学習パス。11 コース・約 9.5 時間・自己ペースで、修了時の到達点は「顧客のユースケース 1 件についてパイロット計画を書ける」こと。

```mermaid
flowchart LR
  A["Core<br/>4コース"] --> B["Role courses for building<br/>5コース"]
  B --> C["Role courses for delivering the pilot<br/>2コース"]
  C --> D["Claude Certified Developer<br/>Foundations 試験"]
  D --> E["Developer Professional"]
  D --> F["Architect Professional"]
  D --> G["Claude Code partner badge"]
```

[[concepts/forward-deployed-engineer]] はこれまで、収益モデルや組織構造の観点で論じられてきた。このパスは同じ職種を「何を学べば顧客をパイロットまで連れていけるか」という学習項目の並びとして示す。11 コースのうち実装に関わるのは 5 本で、最後の 2 本は効果の測り方と社内への広げ方に充てられている。Anthropic はパスの冒頭で対象者を「ソフトウェアを作り、クライアントのチームと直接働いた経験がある人」と書く。

このパスを紹介した Suraj Sharma（@suraj_sharma14、自己紹介は「ビルダーが AI・スタートアップ・海外の機会に入るのを助ける」）は、FDE を OpenAI・Anthropic・Perplexity がそろって採用している職種だと述べ、「パス全体は Claude Partner Network の会員向けだが、AI FDE が実際に何をするかを最もはっきり示した地図だ」と評する。投稿の結びは「モデルを作らずに AI の仕事をしたいなら保存しておくとよい」である。

## 到達点と前提

Anthropic のパスページによると、修了時にできることは、顧客のユースケースについてパイロット計画を書くことである。計画に含めるものとして、比較の基準にするベースライン、作り始める前に合意する成功指標、ユースケースのうち最初に出荷する部分、最初の利用者群の迎え入れ方の 4 点が挙がる。

パスは Claude Developer path と 9 コースを共有しており、そちらを修了済みなら残りは 2 コース・合計約 100 分だとページは書く。Core のコースは一度修了すると、それを含むすべてのパスで修了扱いになる。

## 11 コース

以下はパスページの記載の転記で、所要時間と説明文は Anthropic によるものである。

| 番号 | 区分 | コース | 所要時間 | パスページの説明 |
|---|---|---|---|---|
| 1 | Core | AI Capabilities and Limitations | 約 60 分 | パイロット初日から利用者に説明することになる限界（Claude Academy 上のコース） |
| 2 | Core | AI Fluency for Builders | 約 45 分 | 委任・記述・見極め・入念さの 4D フレームワークを、作る仕事に当てはめる |
| 3 | Core | Claude Platform and Model Foundations | 約 60 分 | プロンプトを書く前に下す 4 つの決定（entry point・capability features・モデル・コンテキスト） |
| 4 | Core | Choosing the right Claude model | 約 10 分 | どのモデルがどの種類のタスクに合うか、各モデルがレート制限をどう使うか（Claude Academy 上のチュートリアル） |
| 5 | Building | Claude Platform 101 | 約 90 分 | 最初の API 呼び出しから、エージェントループ・ツール・拡張思考・スキル・MCP・コンテキスト管理・managed agents まで |
| 6 | Building | Claude Code 101 | 約 60 分 | 顧客のリポジトリで試作に使うツール |
| 7 | Building | Claude Code in action | 約 60 分 | 顧客のリポジトリで長時間の手放しセッションを走らせ、権限モード・フック・検証で制御する |
| 8 | Building | Introduction to Model Context Protocol | 約 60 分 | Claude を顧客のシステムにつなぐ |
| 9 | Building | Introduction to agent skills | 約 30 分 | うまくいったやり方を、顧客のチームが再利用できる形にまとめる |
| 10 | Delivering | Delivery Methodology | 約 40 分 | ユースケースを見極め、パイロットを設計し、ベースラインを取り、定着とリスクを管理する |
| 11 | Delivering | Driving enterprise adoption of Claude | 約 60 分 | 顧客が利用開始から全社規模へ進む過程（サクセスチーム・イネーブルメント・ローンチ・次のワークロード探し） |

10 番の Delivery Methodology について、同じページ下部のコース概要は「技術的な導入は簡単なほうの部分だ」と書き出し、構造的な ROI があるユースケースの見極め、チャンピオン（社内の推進役）の育成、案件を頓挫させる失敗の型への先回りを扱う範囲に挙げる。11 番の概要は、成功している企業顧客が使う 3 段階の枠組みを教えると述べる。

Sharma の投稿は同じ 11 本を Foundations・Building・Delivering の 3 区分で紹介しており、区分名はパスページの Core・Role courses for building・Role courses for delivering the pilot に対応する。

## 修了後の進路

パスページは、このパスが向かう資格を **Claude Certified Developer - Foundations** の試験だとし、この資格が Claude Partner Network のパートナー階級に算入されると書く。試験の準備コースは別にあり、プロンプト・エージェントとツール利用・評価・セキュリティを掘り下げる約 13 時間の内容だという。

その先としてページが示す分岐は 3 つある。

- 案件が本番運用へ進むなら、Claude Certified Developer - Professional の準備に進む。試験範囲はエージェントの設計・信頼性・可観測性・評価・コストと遅延・セキュリティ
- ソリューション設計を率いるなら、Claude Certified Architect - Professional の準備を始める
- 顧客に Claude Code を導入するなら、Claude Code partner badge を取る。バッジは無料で 8 コース・約 12 時間、その後にキャップストーンと評価がある。このパスにはバッジの 8 コースのうち 1 本が含まれる

パスに算入されない任意の教材として、サブエージェント入門（4 レッスン）、人とエージェントのチーム作り（6 レッスン・ベータ）、Deployment Architecture、The AI-native SDLC playbook（14 レッスン）、Building with the Claude API（75 レッスン）、同じ内容の Amazon Bedrock 版（73 レッスン）と Google Cloud の Agent Platform 版（75 レッスン）が並ぶ。

## 位置づけ

以下は wiki 側の読みである。[[tools/claude-academy]] が製品の使い方と AI の基礎を誰にでも無料で開いているのに対し、このパスは同じ教材の一部（1 番と 4 番は Academy 上の教材）に、顧客への届け方の 2 コースを足して職種別に束ね直したものと考えられる。[[concepts/claude-code-learning-path]] で @soniacuts が並べた Claude Code 101 と Claude Code in Action は、ここでは「顧客のリポジトリで使う」という文脈つきで 6 番と 7 番に入っている。

[[concepts/forward-deployed-engineer]] で @quxiaoyin は、組織図を作り直さない FDE の成果は小さいと批判し、@qumaiu は FDE の価値を現場と本体の循環に置いた。このパスが FDE の仕事として教えるのは、ユースケースの見極めからパイロット、利用の拡大までであり、顧客の組織再設計や、現場の知見を提供側のプロダクトへ戻す工程はコース名と説明文には現れない。パートナー企業の担当者を対象にした教材であることが、その範囲を決めていると考えられる。

パスの本体は Claude Partner Network の会員向けだと Sharma は書く。このwikiが持つキャッシュはパスの一覧ページのみで、各コースの中身と、会員でない人がどこまで受講できるかは確認していない。

## 日本語での紹介（@blackright0）

black（@blackright0、地政学・Big Tech・AI を扱う個人アカウント）は同じパスを「現場の解像度が高すぎる」と紹介した。引用する一節は「技術の導入はむしろ簡単なほう」で、上の 10 番 Delivery Methodology のコース概要の書き出しにあたる。black はこれを、AI 導入でつまずく現場が毎回取りこぼす核心だと評し、「PoC を作って終わり」「数字で語れず終了」「現場に定着せず消える」の 3 つを抜け出す方法が詰まっていると書く。

black が中身として挙げるのは、着手前の現状数値の残し方、パイロット後の効果証明、Claude Code での実装からチームへの引き継ぎの 3 点である。ツールを触る前の「設計と証明」まで体系化している点が大きいとし、FDE 志望者と AI 推進担当に勧めている。3 点のうち前の 2 つは到達点の節のベースラインと成功指標に、3 つ目は 6・7・9 番のコース説明に対応すると読める（対応づけは wiki 側の読みで、black が各コースを受講したうえでの評価かどうかは投稿から分からない）。

## 問い

- Delivery Methodology が扱う「構造的な ROI があるユースケースの見極め」と「案件を頓挫させる失敗の型」は、[[concepts/agent-adoption-walls]] の 7 つの壁とどこまで重なるか
- パイロット計画の 4 要素（ベースライン・成功指標・最初に出荷する部分・最初の利用者群）は、個人や小規模な受託の提案書にそのまま使えるか
- 会員でない個人が受けられる範囲はどこまでか。Claude Academy 上の 2 本以外は会員登録が要るのか

## 関連

- [[concepts/forward-deployed-engineer]] — この学習パスが対象にする職種。収益モデル・組織構造・批判の観点での整理
- [[tools/claude-academy]] — 誰でも受けられる公式学習サイト。このパスの 1 番と 4 番は Academy 上の教材
- [[concepts/claude-code-learning-path]] — 同じ公式講座（Claude Code 101・Claude Code in Action）を個人の独学向けに並べた 4 フェーズの教材地図
- [[companies/anthropic]] — 提供元。パートナー向け学習サイトと Claude Partner Network を運営
- [[concepts/agent-adoption-walls]] — FDE のやり方で企業にエージェントを入れるときに詰まる 7 つの壁（@kzkhykw）。Delivery Methodology が扱う失敗の型と対になる現場側の記録
- [[business/openai-openworks]] — OpenAI が同じ日に発表した、地域の AI 専門家を小規模事業者へ送るプログラム。企業向けの FDE に対する小規模事業者向けの形
- [[business/marketing-engineer]] — FDE と同じ進め方をグロース領域で行う職種という Kosuke の整理
- [[concepts/fde-evals-first-skill]] — Wonderful の FDE である Nico の X 記事。FDE の仕事を「理解する・証明する・出荷する」に分け、証明の手段として eval の用語・採点役 3 種・エラー分析・30 日の学習計画をまとめる
