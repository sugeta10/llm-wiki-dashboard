> 孤立理由: UIエンジニア/デザインエンジニア特化のスキルカタログサイト。[[tools/claude-code-plugins]]（汎用マーケットプレイス）との棲み分けが確立されていないため、独立ページとして登録。

UIエンジニア・デザインエンジニア向けのClaude Codeスキル専門カタログサイト（ui-skills.com）。アクセシビリティ・アニメーション・コンポーネント設計等のデザインエンジニアリングに特化したスキルを複数の著者が公開・検索できる。[[concepts/claude-skills]]のエコシステムが専門ドメインごとのカタログサイトに分化しつつある事例。

## 掲載スキル一覧（2026-06-10時点）

| スキル名 | 著者 | 概要 |
|---------|------|------|
| `baseline-ui` | Ibelick | アニメーション時間・タイポグラフィ・アクセシビリティ・Tailwind CSSのアンチパターン検出 |
| `fixing-accessibility` | Ibelick | ARIA・キーボード操作・フォーカス管理・コントラスト・WCAG準拠の監査と修正 |
| `fixing-motion-performance` | Ibelick | レイアウトスラッシング・コンポジタープロパティ・スクロールモーション・ブラーのパフォーマンス監査 |
| `frontend-design` | anthropics | 高品質・プロダクショングレードのUIを生成するAnthropics公式スキル |
| `wcag-audit-patterns` | wshobson | WCAG 2.2監査・自動テスト・手動検証・修正ガイダンス |
| `emil-design-eng` | emilkowalski | Emil KowalskiのUIポリッシュ・コンポーネント・アニメーション哲学 |
| `react-doctor` | millionco | セキュリティ・パフォーマンス・正確性・アーキテクチャの品質スコアチェック |
| `shadcn` | shadcn-ui | shadcn/uiのプロジェクト対応ワークフロー（検索・追加・修正） |
| `make-interfaces-feel-better` | jakubkrehel | マイクロインタラクション・タイポグラフィ・視覚的細部のポリッシュ原則 |
| `design-lab` | 0xdesign | インタビュー→バリアント生成→UI改善のインタラクティブ探索ワークフロー |
| `ui-ux-pro-max` | nextlevelbuilder | 50+スタイル・97パレット・9技術スタック対応の総合UI/UX設計スキル |
| `12-principles-of-animation` | raphaelsalaja | Disneyの12アニメーション原則をWebインターフェースに適用 |
| `impeccable` | pbakaus | プロダクショングレード・反AI-generic UIのフラッグシップスキル（→ [[tools/impeccable]]） |
| `frontend-slides` | zarazhangrui | HTMLプレゼンテーション作成・PPT/PPTX変換スキル |
| `swiftui-ui-patterns` | dimillian | SwiftUIビュー・コンポーネントのベストプラクティス |

## 問い

- agentskills.io や[[tools/claude-code-plugins]]との棲み分けは？ui-skills は「デザインエンジニア特化」がコンセプトか？
- `baseline-ui` のTailwind検証ルールはプロジェクト固有のデザインシステムにカスタマイズ可能か？

## 関連

- [[tools/claude-code-plugins]]
- [[concepts/skill-building-best-practices]]
- [[concepts/claude-skills]]
- [[tools/emil-kowalski-skills]] — 掲載スキル `emil-design-eng` の作者Emil Kowalski本人のスキルリポジトリ（/apple-design等4スキル）
- [[tools/taste-skill]] — anti-slop特化のフロントエンドスキル集（本カタログ掲載の ui-ux-pro-max / impeccable と同ジャンル・Leonxlnx製）
- [[tools/impeccable]] — 本カタログ掲載の `impeccable` の独立ページ。24 コマンド・62 ルールの決定論検出器・design hook・live mode の README 詳細（Paul Bakaus）
- [[tools/ui-design-repos]] — X の「AI っぽくない UI」15 リンク一覧（seeco）。本カタログ掲載の frontend-design・ui-ux-pro-max と、`shadcn` スキルの対象である shadcn/ui 本体を含む
- [[tools/gemini-demolab]] — Gemini チームのスキル集。Gemini 4 モデル向けに書かれた `gemini-frontend-design` を収録
- [[tools/extract-taste]] — 本カタログに 3 本が載る Ibelick の新しいスキル（2026-12-04 公開）。作者の README は本カタログの Ibelick のページへリンクする。サイト・画像・動画の見た目を測り、配色・フォント・UI 要素を実際のコードで作り直して 1 枚の canvas に並べる
