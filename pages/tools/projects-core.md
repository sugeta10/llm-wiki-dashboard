# projects-core｜Claude Projects の指示と skill を 1 つの GitHub リポジトリからそろえる plugin

> **TL;DR**: Yuichi Uemura（@u1）が自作して公開した plugin で、private の設定リポジトリ 1 つに置いた AGENTS.md を毎時すべての Claude Projects のプロジェクト指示へ反映し、skill・hook・output style を marketplace 経由で配り、会話途中の更新時と compact の直後に最新の指示と skill を入れ直す。

```mermaid
flowchart TD
  R["設定リポジトリ（private）<br>AGENTS.md と plugins/"]
  P["projects-core が毎時<br>AGENTS.md の変更を確認"]
  C["コーディネーターが<br>プロジェクト指示を更新"]
  M["claude.ai の marketplace<br>自分の plugin"]
  N["全プロジェクトの新しい会話"]
  H["projects-core の hook"]
  L["実行中の会話<br>compact 直後の会話"]
  R --> P --> C
  R --> M --> N
  R --> H --> L
```

図はこのページの本文から描いたもので、記事の図（図 3 など）は取得したソースに含まれていない。

Uemura が解こうとしたのは、Claude Projects のプロジェクト数が増えると共通ルールの管理が手作業に戻るという問題である。Uemura は 10 プロジェクトほどで通常業務を回しており、毎日のように更新するプロジェクト指示と 30 個ほどの skill を全プロジェクトでそろえる作業が増えたと書く。ローカルの Claude Code では CLAUDE.md を 1 か所直せば済んだが、Claude Projects ではプロジェクトごとの設定画面に貼り直す必要があった。Uemura はがん治験支援のスタートアップ CLINIAL の取締役 COO で、開発・運用の職種を一通り経験したとプロフィールに書いている。

## Uemura が Claude Projects へ移った理由

Uemura は移行前に試した構成と、止まった理由を次のように書く。

- ローカルの Claude Code: セッションが使い捨てで、切り替えも進捗確認もすべて自分が行う
- Grok Bot: トークン消費と日本語の調整で行き詰まった
- Orca bot とカンバンボードの組み合わせ: タスクの順番と合流を人が決め続けるので速度が出ない

Uemura のまとめは、作業の切り分けと軌道修正を人が持つ限り、何並列にしても自分がボトルネックになる、である。Claude Projects（[[tools/claude-projects-threads]]）では、プロジェクト全体の窓口であるコーディネーターと、クラウド上でリポジトリを clone して動く作業単位のスレッドが最初から分かれている。やりたいことをコーディネーターに話すと範囲と前提のついたスレッドが立ち、進捗の追跡と軌道修正もコーディネーターが行う。Uemura によると、コーディネーターはスレッドでの人と LLM の対話を常に見ていて、うまく動いていないときに割り込んだり、自走中のスレッドが止まっていたら続けさせたりする。人が担うのは「何を作るかと要件を決めること」だけになったと Uemura は書く。

効果について Uemura は、測った数字ではないと断ったうえで、体感で生産性が 5 倍ほどに上がったと述べる。

## プロジェクトが増えて起きた 3 つの問題

1. **プロジェクト指示の手作業と意図しない書き換え**: 共通ルールを直すたびに各プロジェクトの設定画面で貼り直すことになり、履歴が残らず転記の漏れが起きる。UTF-8 で 16,000 バイトの上限は書き込むまで分からない。会話の中で Claude 自身が指示を書き換えてしまうので、普段の会話からの更新を外す必要があった
2. **skill・hook・output style の配布**: リポジトリに置くだけでは使えず、plugin にまとめて claude.ai の marketplace から入れる必要がある
3. **会話途中の変更と compact 後のルール抜け**: Claude Projects では compact 後にプロジェクト指示と読み込んだ skill が要約に置き換わってルールが落ち、会話途中の更新も実行中の会話には届かない。Uemura は、Claude Code 単体では compact の問題がここ数か月でかなり解消されていたと書いている

## 仕組み：設定リポジトリ 1 つと 2 つの plugin

自分の GitHub に private の設定リポジトリを 1 つ作り、指示（AGENTS.md）と自分の plugin（`plugins/<名前>/` 配下の skill・hook・output style）を置く。claude.ai には、公開の projects-core と自分の plugin の 2 つを marketplace から入れる。

- **プロジェクト指示の毎時反映**: projects-core が毎時 AGENTS.md の変更を確かめ、変わったプロジェクトだけ UTF-8 で 16,000 バイト以下かを確認してコーディネーターに更新を頼む。変わっていなければ何もせず、上限を超えていれば書き換えずに知らせる
- **skill・hook・output style の配布**: 設定リポジトリ自体を別の marketplace として claude.ai に登録し、自分の plugin として入れる。main を更新すると、claude.ai 標準の仕組みで新しいバージョンが全プロジェクトの新しい会話へ配られる
- **実行中の会話と compact 後の入れ直し**: 会話途中の更新時と compact の直後に、projects-core の hook が最新の指示と読み込んだ skill の中身を動いている会話へ入れ直す

設定リポジトリの AGENTS.md は、ルート（全プロジェクト共通）・グループ（任意）・プロジェクト個別の最大 3 階層に分けて書ける。標準の AGENTS.md の書式のままなので、Claude Code や Codex でもそのまま読めると Uemura は書く。

設定画面や会話から直接変えた指示は次の反映で上書きされるので、変更は設定リポジトリの AGENTS.md に書く運用になる。

## 導入の 5 手順

必要なものは、Claude Projects が使えるアカウント（個人プランで可）、クラウド環境（Default で可）、GitHub である。コーディネーターとスレッドの最小の役割分担は、ひな形リポジトリ `u-ichi/projects-core-config-template` に入っている。窓口と調整を担う coordinator-rules と、利用者への確認を「目的や前提の変更・トレードオフ・戻せない操作・レビュー」の 4 つに絞る thread-rules が例として挙げられている。

1. `u-ichi/projects-core-config-template` の「Use this template」から自分の private リポジトリを作る。fork は private にできないのでテンプレートから作り、`plugins/example/` などを自分の名前に変える
2. `https://claude.ai/customize/plugins` で marketplace `u-ichi/agent-plugins` を追加し、projects-core を入れる。この時点で入れ直しの hook は全会話で動く
3. 同じ画面で手順 1 のリポジトリを marketplace として追加し、自分の plugin を入れる
4. 対象プロジェクトの Repositories に設定リポジトリを追加する（Claude GitHub App が必要）
5. コーディネーター（project chat）で「skill『config-sync』の『新しいプロジェクトに入れる』に従って初期設定して」と頼む。対応ディレクトリが登録され、初回の反映と毎時の定期実行が作られる

詳しい仕様は projects-core の README（`https://github.com/u-ichi/agent-plugins/tree/main/plugins/projects-core`）にあると Uemura は書く。この wiki では README を取得しておらず、上の内容は記事の記述だけに基づく。

## Uemura の現状の評価

Uemura は、Claude Projects の導入で大量のスレッドの整理・処理漏れ・再構成が大きく改善し、設定の世代管理と自動適用もできるようになって、直近 1 か月ほどは快適に仕事ができていると書く。

一方でモデルについては、Gemini 4 のリリース以降 Opus 5.5 が相対的に見劣りする度合いが日ごとに増していると述べ、コーディネーターによる管理の体験は大きく進んでいるので当面は併用になりそうだとしている。余談として、Claude Projects 自体の最適化はコーディネーターが自発的に進めようとするが、それに任せると設定が自己崩壊しやすいので、その修正を Gemini 4 Carbon にさせる仕組みを別に作って運用しており、これが最も合う形だと Uemura は勧めている。

## この wiki での位置づけ

Uemura は 7 月の [[concepts/claude-code-compact-recovery]] で、ローカルの Claude Code の compact で判断の構造が失われる問題に、state file への退避と 2 つの hook による復旧で対処していた。projects-core の「compact の直後に指示と skill を入れ直す hook」は、同じ著者が同じ問題をクラウドの Claude Projects で解き直したものと読める。[[concepts/claude-code-compaction-survival]] の公式の一覧では root の CLAUDE.md は圧縮後に再読込されるが、Uemura の記述では Claude Projects のプロジェクト指示は要約に置き換わるので、両者で挙動が違うことになる（この違いは公式ドキュメントでは確認していない）。

指示の正本を AGENTS.md に置いて複数のツールで読ませるやり方は [[concepts/agents-md-canonical]] と同じ方針で、projects-core はその配布先に claude.ai のプロジェクト指示を加えた形と考えられる。

## 観察ログ（未検証）

- 2026-12-07（Yuichi Uemura）: Claude Projects の導入で生産性が体感で 5 倍ほど。本人が「測った数字ではない」と断っている
- 2026-12-07（Yuichi Uemura）: プロジェクト指示の上限は UTF-8 で 16,000 バイト。公式ドキュメントでは確認していない

## 問い

- この vault のように CLAUDE.md と skill をリポジトリ内に持つ構成を Claude Projects へ移すとき、projects-core の 3 階層の AGENTS.md に何を移し、何をリポジトリ側に残すか
- compact 後にプロジェクト指示が要約へ置き換わるという挙動は、公式ドキュメントに記載があるか。README と合わせて確かめる
- 毎時の反映がコーディネーターへの依頼で行われるなら、反映 1 回あたりの使用量はどの程度か。プロジェクト数が増えたときの費用を README か実測で確かめる

## 関連

- [[tools/claude-projects-threads]] — コーディネーターが仕事をスレッドに分けてクラウドの Claude Code セッションで並列に進める新しい Claude Projects。本ページの plugin が前提にする製品
- [[concepts/claude-code-compact-recovery]] — 同じ著者 @u1 による、ローカルの Claude Code の compact への退避・復旧の設計
- [[concepts/claude-code-compaction-survival]] — Claude Code の圧縮後に何が戻るかの公式の一覧。Claude Projects 側の挙動との比較対象
- [[concepts/agents-md-canonical]] — AGENTS.md を正本にして Claude Code と Codex で設定を共通化する方針
