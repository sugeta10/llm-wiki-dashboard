# Google AI Pro の同梱特典と割安感

> **TL;DR**: @studio_yebisu（StudioYebisu）が、月額 2,900 円の Google AI Pro に同梱される特典を単体価格に置き直すと合計で月 24,410 円分（本人の概算）になると試算した投稿。ストレージ 5TB・YouTube Premium Lite・Colab 200CU・Google Cloud クレジット $10 などは Google 公式ページでも確認でき、金額の大半を占める Antigravity と Gemini アプリの評価額は本人が「わからん」と断った推定である。

[[companies/google]] は AI 製品を単一のサブスクリプションに束ねて売っており、Google AI Pro はその中位プランにあたる。@studio_yebisu（自己紹介は「エンジニア上がりの元ゲーム会社ディレクター」）は 2026-11-13 の長文投稿で、このプランを「現在地球上に存在するサブスクの中で最もコスパの良いサブスク」と呼び、同梱物を1つずつ単体の値段に換算して並べた。投稿の末尾で本人は「Google からは1銭もらってない」と書いている。API クレジットをサブスクに積む [[business/claude-plan-api-credits]]（Anthropic の施策）や [[business/chatgpt-plan-api-credits]]（OpenAI の施策）と比べると、Google は API 枠だけでなく動画配信・ストレージ・健康管理・計算資源まで同じ月額に入れている点が違うと考えられる（wiki 側の読み）。

## @studio_yebisu の換算表

月額は 2,900 円（税込）と投稿に書かれている。換算額はすべて本人の概算で、合計 24,410 円は下の9行の和と一致する。

| 同梱物 | 本人の換算額（月） |
| --- | --- |
| YouTube Premium Lite | 780円 |
| Google Home Premium Standard | 1,000円 |
| Google Health Premium | 1,580円 |
| ストレージ | 約1,450円 |
| Colab 200CU | 約2,400円 |
| Google Cloud クレジット $10 | 約1,600円 |
| Flow 1,000クレジット | 約1,600円 |
| Antigravity Usage | 「わかんねぇケド8000円～ぐらいか…？」 |
| Gemini APP | 「6000円～ぐらい？」 |

下の2行で 14,000 円を占め、合計の半分以上が本人も確信を持っていない推定になる。本人は Antigravity（Google のエージェント型開発環境）と Gemini アプリの利用枠が別なのか共通なのか「わからん」と書き、Gemini 側は時間制限の表示しか出ないと補足している。残り7行の和は 10,410 円で、推定の2行を除いても月額の約3.6倍になる（和と倍率は wiki 側の計算）。

## 投稿が挙げる中身

- **ストレージ**: Gmail・ドライブ・フォトで共有する 5TB
- **生活系**: YouTube Premium Lite（単体なら月 780 円、日本では 2026-05-21 から提供と本人が記載）、Google Home Premium の Standard、Google Health Premium（Pixel Watch か Fitbit で使える）
- **AI の利用枠**: Gemini の利用枠が無料版の4倍、Gemini 4 Hydrogen が「わりと使える（Carbon はまだ）」、動画生成の Veo を Gemini アプリから使える、Gemini Notebook の上限引き上げ、Gmail・ドキュメント・スプレッドシート・Vids への Gemini 組み込み、Gemini in Chrome の自動ブラウジング
- **制作向け**: Google Flow が毎月 1,000 クレジット、作曲の Google Flow Music が毎月 10,000 クレジット（本人は「約2,000曲分」と換算）、Google フォトの「写真から動画」「リミックス」の上限引き上げ
- **開発者向け**: Google Developer Program Premium と毎月 $10 の Google Cloud クレジット、Gemini Code Assist、Firebase Studio のワークスペース 30 個、Jules と Google Antigravity の上限引き上げ、Google AI Studio と Android Studio の強化

### Colab 200CU の使い道

本人が「開発者が泣いて喜ぶマイナーな神要素」として最も紙幅を割くのが [[tools/google-colab]] の毎月 200CU（コンピュートユニット）である。本人は、G4 ランタイムは「実質 Blackwell 6000」で、200 万円以上する GPU を 20 時間強借りられる計算になると述べる。オープンウェイトのモデルを Drive に置いて Colab で動かせば動画・画像・音楽を生成でき、学習や LoRA 作成にも使えるが、長時間の処理は途中で切れることがあるとも書いている。本人がローカル AI の初心者会で作った Colab ノート（`colab.research.google.com/drive/1ns7YPDsgw20FV8HJBrS-GPTnevssS2ni`）を AI に渡せば画像と動画の生成環境を組めるとして共有している（ノートの中身は未収集）。

### 学割

本人によれば、日本の大学生（18〜24歳）は Google AI Pro が最大 75% オフで月 720 円ほどになり、下位の Google AI Plus なら1年間無料になる。申し込みは 2026-12-31 までで、SheerID による学生認証が要り、学校が発行したアカウントでは申し込めないと注意している。

## Google 公式ページとの照合

2026-12-06 に取得した Google の日本向け AI プラン紹介ページ（`one.google.com/intl/ja_jp/about/google-ai-plans/`）と照らし合わせた結果は次のとおり。

- **一致した項目**: ストレージ 5TB、Gemini 使用量上限が「AI プランなしの場合と比較」して4倍、YouTube Premium Lite 個人プランが追加料金なし、Google Home Premium Standard、Google Health Premium、Colab の月 200 コンピュートユニット、Google Developer Program 経由の月 $10 の Google Cloud クレジット、Google Flow 1,000 クレジット／月、Google Flow Music 10,000 クレジット／月、Gemini Notebook の拡張、Chrome の自動ブラウジング、学生は Google AI Plus が1年間無料
- **食い違う項目**: 学割の割引率を公式ページは「最大 70% オフ」と書いており、投稿の「最大 75% オフ」と合わない。どちらが申込画面の実数かは未確認
- **公式ページに記載が見当たらなかった項目**: Jules、Firebase Studio のワークスペース 30 個、Gemini Code Assist、学割の締め切り日と SheerID の条件（学割の専用ページは未取得）、Colab の G4 ランタイムの GPU 種別、Flow Music の「約2,000曲分」という換算
- **価格**: 取得したページは月額の数字が空欄で描画されており、2,900 円は投稿だけが根拠になる

モデルの書き方にも差がある。公式ページは Pro プランの説明で Gemini アプリ・Antigravity・AI Studio の対象モデルとして Gemini 4 Neon を挙げ、Plus プランの説明で Gemini 4 Hydrogen を挙げる。Antigravity で Gemini 4 Carbon を使えると書かれているのは Ultra プランだけで、投稿の「Carbon はまだ」と整合する。なお公式ページは NotebookLM の名前を使わず「Gemini Notebook（notebook.google）」と表記している（[[tools/notebooklm]] と同じ製品の改称かどうかは本ページのソースでは確認していない）。

## 観察ログ（未検証）

- 2026-11-13: @studio_yebisu は引用元の自分の投稿で、Gemini 4 Hydrogen は Gemini 3.8 Flash の後継にあたる廉価モデル枠なのに Gemini 4 Argon を超え、Sonnet 5.5・GPT-6.1-sol に匹敵する知能だと判明したと書いた（Artificial Analysis の投稿を参照。参照先は未収集）
- 2026-11-13: G4 ランタイムが「実質 Blackwell 6000」で 200CU が 20 時間強にあたるという換算は投稿のみが根拠

## 問い

- 自分の使い方で実際に消費する同梱物はどれか。換算表のうち使う行だけを足すと月額を超えるか
- Colab 200CU は [[tools/google-colab]] の REST API／MCP 経由でエージェントから消費できるか。できるなら月額内で GPU 実験を回せる
- 学割の割引率（70% か 75% か）と締め切りは、学割の専用ページでどう書かれているか

## 関連

- [[companies/google]] — 提供元。Google One を AI 製品の統合バンドルに再定義した全体像（Plus / Pro / Ultra の段階）
- [[tools/google-colab]] — 同梱される 200CU の消費先。REST API と MCP エンドポイントでエージェントからランタイムを操作できる
- [[business/claude-plan-api-credits]] — Anthropic が Max/Team に API クレジットを積む施策。サブスクに何を同梱するかの対照
- [[business/chatgpt-plan-api-credits]] — OpenAI の同型施策。同梱物が API クレジットに限られる点が Google と違う
- [[tools/notebooklm]] — 同梱される Gemini Notebook と同じ系統と考えられるノートブック製品の活用ガイド
