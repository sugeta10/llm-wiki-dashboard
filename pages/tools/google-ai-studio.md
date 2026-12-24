# Google AI Studio

Google の Gemini を使ったプロトタイピングとアプリ構築・デプロイの Web プラットフォーム。自然言語の指示からアプリを作り、そのまま Google のインフラにデプロイして共有できる。

2026-07-10、Google AI Studio のプロダクトリード Logan Kilpatrick（@OfficialLoganK）が、デプロイ済みアプリへの **pretty URL** の無料提供開始を発表した。各アプリが `https://your-own-url.ai.studio/` 形式の読みやすい独自 URL を持てる。本人は「Free apps, free deploys, and now free pretty URLs!」と、アプリ構築・デプロイ・URL のすべてが無料である点を強調している。

作る→配る→URL で広める、という個人開発の全行程を無料に倒す動きで、[[concepts/vibe-coding]] 型のアプリ制作を配布インフラごと囲い込む戦略と考えられる。[[companies/google]] の消費者向け AI バンドル（利用上限の倍率で段階化）が「使う側」への無料枠戦略だとすれば、こちらは「作る側」への無料枠戦略にあたる。

## 問い

- 無料 pretty URL の提供条件（数量制限・商用利用可否・独自ドメイン接続）はどこまでか
- Claude Artifacts や Vercel などのアプリ共有・デプロイ手段と比べたとき、AI Studio デプロイの強みはどこか

## 関連

- [[companies/google]] — 消費者向け AI バンドル戦略。本ページはその開発者/作り手側の無料化戦略
- [[concepts/vibe-coding]] — 自然言語でのアプリ制作。AI Studio はその構築〜配布の受け皿
- [[concepts/gemini-live-english-speaking-practice]] — AI Studio の Live 画面の System Instructions に練習の規則を書く、睿奇Re7 の英語スピーキング練習法
- [[tools/google-70-tips-2026]] — Google 公式の「使い方 70 選」。29 番が AI Studio で、Firebase 連携・Workspace 接続・ブラウザ内エミュレータで確かめるネイティブ Android アプリが書かれている
