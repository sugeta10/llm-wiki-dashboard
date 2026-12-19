# X アルゴリズム Phoenix（2026年5月改変）

2026年5月15日、X（Twitter）のアルゴリズムが大規模に改変された。ソースコードは GitHub の公開リポジトリ **xai-org/x-algorithm** で確認できる。

## 変更の概要

- **Grokベースの新システム「Phoenix」** が導入された
- 従来の「いいね集め」や「量産投稿」によるバズは機能しなくなった
- アルゴリズムの評価軸が根本的に変化している

## 実務的含意

| 旧戦略（非推奨） | 新戦略 |
|----------------|--------|
| いいね数の最大化 | エンゲージメント品質重視 |
| 量産投稿 | 少数・高品質投稿 |
| リアクション狙いの投稿 | ユーザーに価値をもたらす投稿 |

アルゴリズムが公開リポジトリで読めるため、仕組みを直接確認してコンテンツ戦略に反映することが可能になった。

## 関連

- [[tools/xurl]] — X API v2 CLI（投稿・検索・インプレッション取得）
- [[concepts/prompt-engineering]] — X上でのAIプロンプト共有・マーケティング戦略にも関連
- [[tools/x-research-skills]] — 同じ Grok を、ランキング側でなく検索側から使う構成。Claude Code / Codex の X リサーチを xAI API に委譲する（@HayattiQ）
- [[concepts/x-ops-subagent-company]] — 直近24時間に伸びた投稿の構造を先に調べさせる Claude Code サブエージェント構成の X 運用（@giver_itora26）
- [[business/x-article-logical-operation]] — 「アルゴリズムを理由に始めない」と書く高橋雅人（@smark_x）の X 記事運用論。人が手を止めて読む理由からタイトルと冒頭を組み立てる8つの型
- [[business/personal-brand-from-zero-playbook]] — Benjamin Chan の X 記事。リンクのコピーは「いいね」の約 40 倍の重みを持つと書く個人ブランドの手順書（数字の出典は記事に無い）
