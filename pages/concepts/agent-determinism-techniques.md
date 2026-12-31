# 「ソフトウェアファクトリー」の代わりに調べる具体的な技法の一覧（Lauren・@poteto）

> **TL;DR**: Grok Bot チームの Lauren（@poteto）は 2026-12-07 の X 投稿で、「software factory」は意味が拡散して中身のない言葉になったと述べ、代わりにエージェントに調べさせて自分のコードベースへ実装できる技法を 7 分類の一覧にした。分類はコードベースの形・静的解析・テスト・形式手法・ランタイム・フィードバックループ・エージェントの判断で、最初の 6 つはエージェントの判断を決定論的な検査へ移す手段、最後の 1 つは eval で効果を確かめたうえで使う残りの部分である。

> 📌 X bookmark: 25,575（2026-12-09 時点）

Lauren は「software factory」という語について、数か月前には役に立ったかもしれないが、いまは意味が広がりすぎて何も指さない言葉になり、早く使われなくなってほしいと書く。代わりに勧めるのは、エージェントとの仕事の結果を実際に良くする技法を個別の名前で語ることである。一覧は本人の AI Engineer 講演から抜き出したもので、網羅的ではないと断っている。投稿末尾のリンク先は、YouTube の AI Engineer チャンネルにある講演「All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI」で、この wiki では [[concepts/organic-architecture]] に kaito（@cu30rry_）のまとめ経由で収録している。ブックマーク時の本文は冒頭で途切れており、以下は X API から取得した全文にもとづく。

Lauren が一覧に添えた主張は 4 点ある。

- **使い方**: 一覧の各項目は、エージェントに調査と説明を頼める題材である。ソフトウェアエンジニアは自分の技能としてこれらを学び、自分のコードベースに自分で実装できる
- **決定論へ移す利点**: 技法の大半はエージェントの判断を決定論へ移すもので、結果が予測しやすくなり、コードベースが自分自身を統治するぶんトークン効率も大きく上がる
- **ベンダーに縛られない**: できあがるのは自分が所有するコードなので、特定ベンダーの専有製品に固定されない
- **判断が要る部分は eval する**: ルールやスキルの形でエージェントの判断を必要とするものはごく一部で、それらは結果を本当に良くするかを eval で厳密に確かめる必要がある。eval スイートはどのハーネスでも自分で簡単に作れ、エージェントに頼めばよい

投稿は「最良の『ファクトリー』は、自分のコードで自分が設計して作るものだ」という一文で前半を締める。

## 7 分類の一覧（投稿からの転記）

括弧内は Lauren が各分類の見出しに添えた説明である。

| 分類 | 挙げられた技法 |
|---|---|
| 1. Codebase shape（正しいことが楽なことになる形） | 型システム・不正な状態を表現できなくする設計・refinement types／リファクタリング・deep modules・明確なモジュール境界／リポジトリ全体の変更に使う codemod（検索置換でなく構文木を編集するツールで行う）／エージェントが誤ったパターンをコピーできないよう、デッドコードと旧 API を削除する |
| 2. Static analysis（何も実行する前に問題を捕まえる） | 型検査・カスタム lint ルール・フォーマッタ／アーキテクチャと import 境界の検査・依存ルール／デッドコードと未使用 export の検出 |
| 3. Testing（例に対して振る舞いを確かめる） | 統合テストと end-to-end テスト（単体テストは減らす）／snapshot・expect テストと golden テスト／property-based testing・ファジング／model-based testing・differential testing（2 つの実装を比べる）・contract テスト／mutation testing（テストが実際にバグを捕まえるかを確かめる） |
| 4. Formal methods（すべての入力について振る舞いを証明する） | TLA+ によるモデル検査／Lean や Coq のような証明支援系／Z3 のような SMT ソルバ・契約による設計 |
| 5. Runtime（本番で実際に起きることを確かめる） | ランタイム検証・アサーション・不変条件／決定論的シミュレーションテスト（FoundationDB と Antithesis が行っている）・record and replay／オブザーバビリティとトレーシング・フィーチャーフラグ・カナリアリリース |
| 6. The feedback loop（上のすべてをエージェントが使えるようにするもの） | CI ゲート・hermetic で再現可能なビルド・サンドボックス環境／速いテストループ・eval |
| 7. Agent judgment | ルール・スキル・プロンプト・コードレビュー。上のどのツールでも決められないことにだけ使う |

## 逆ピラミッド・講演版との対応（wiki 側の読み）

以下は wiki 側の整理で、Lauren は今回の投稿で過去の層の図との対応を書いていない。

- **層の並びは同じ向きで、項目が細かくなった**。[[concepts/agent-trust-inverse-pyramid]] の X 投稿版は 4 層（コードベース・静的解析・散文・人間レビュー）、講演版は 5 層（検証が独立）だった。今回の 1 と 2 はそのままコードベースと静的解析に対応する。講演版の「verification（formal, empirical）」は、今回の 4（形式手法）と 5（ランタイム）に分かれたと読める
- **テストと CI の置き場所が変わった**。講演の画像では tests と ci は静的解析の層に入っていた。今回はテストが独立した 3 番目の分類になり、CI は 6 番目のフィードバックループへ移っている
- **フィードバックループは層の図に無かった分類**。「上のすべてをエージェントが使えるようにするもの」という説明から、検査の種類でなく、検査をエージェントが速く繰り返し実行できる環境を指すと考えられる
- **散文と人間レビューは 1 つにまとまった**。7 番目は rules・skills・prompts と code review を並べており、4 層版で別だった散文と人間レビューを「エージェントの判断」として 1 分類にしている
- **eval の対象は 7 番目**。「ルールやスキルは eval で効果を確かめる」という今回の主張は、エージェント向けの文章を ablation eval で選別する同じ著者のプロンプト（[[concepts/agent-text-ablation-audit]]）と同じ手続きを指していると考えられる

用語については、講演を収録した AI Engineer チャンネルの説明文が「信頼できるソフトウェアファクトリー」という言い方をしており、[[concepts/organic-architecture]] の見出しにもこの語が入っている。Lauren は今回の投稿でも引用符つきで「factories」と書いており、語を使うなら技法の名前とあわせて語るよう求めていると読める。この wiki には Uber の費用の式を扱う [[concepts/software-factory-cost-equation]] のように、同じ語を題に持つ別の文脈のページもある。

## 問い

- この vault で 7 番目（散文）に置いている規則のうち、2 番目（静的解析）へ移せるものはどれか。`validate_wiki.py` と textlint フックは既に静的解析にあたる。CLAUDE.md の文章スタイルや wiki-ingest の LESSONS.md のうち、機械検査へ移せる行の件数を出す
- 一覧のうち自分が説明できない技法（refinement types・mutation testing・決定論的シミュレーションテストなど）を、Lauren の言うとおりエージェントに調べさせて説明させる。どれが個人の小さなリポジトリでも費用に見合うか
- 「単体テストは減らす」の根拠は投稿に書かれていない。講演の字幕で理由が述べられているか確かめる（[[concepts/organic-architecture]] では字幕が未収集）
- [[concepts/formal-verification-against-slop]] が整理した形式検証の提供企業の主張と、Lauren が 4 番目に挙げた TLA+・Lean・Z3 は、どの規模のチームから現実的になるか

## 関連

- [[concepts/organic-architecture]] — 一覧の抜き出し元になった講演のページ。5 層の逆ピラミッドと、コードベースを整える Organic Architecture を収録
- [[concepts/agent-trust-inverse-pyramid]] — 同じ著者の 4 層の指針。今回の一覧は各層の中身を技法の名前まで細かくしたもの
- [[concepts/agent-text-ablation-audit]] — 同じ著者のプロンプト。7 番目に残したルールやスキルを ablation eval で選別する手順
- [[tools/pstack]] — 同じ著者のスキル群。訂正を上位の層で直す `/correct` などを含む
- [[concepts/formal-verification-against-slop]] — Latent Space による形式検証の業界整理。4 番目の分類を扱う企業側の主張
- [[concepts/ai-coding-loop-formal]] — mizchi の TLA+／Z3 による仕様検査。4 番目の分類を個人が使った記録
- [[concepts/software-factory-cost-equation]] — 「ソフトウェアファクトリー」を題に持つ Uber の費用の式。Lauren が拡散したと言う語の別の使われ方
- [[concepts/dark-factory-mental-model]] — Zenn の ito の記事。仕事の違いを 4 つの設定項目に書き出し、ハートビートと収集・整理・遂行のエンジンで自走させる構想と自作アプリの実装例
- [[concepts/principles-goals-research-three-skills]] — 同じ Lauren の後日の投稿。検査へ移せない判断を設計原則・ゴールの測り方・実証的な調査の 3 スキルにまとめ、eval したうえで任せると述べる
- [[concepts/self-evolving-company]] — 福島良典の 2027 年予測。「ソフトウェアファクトリー」を定義し直して中心に置き、プロダクトに組み込まれる機能になると予測する
- [[concepts/overnight-software-factory-seven-repos]] — 第三者が Lauren の手法を「夜通しのソフトウェア工場」と 7 リポジトリにまとめた投稿。失敗を Lint 規則へ移す要点が本ページの分類と重なる
