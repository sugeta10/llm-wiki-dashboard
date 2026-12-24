# Google の「2026 年に役立った使い方とプロンプト 70 選」

> **TL;DR**: Google の公式アカウント @NewsFromGoogle が 2026-12-23 に出した X 記事で、Gemini アプリ・Workspace・Chrome・検索の AI Mode・Maps・Photos・Pixel・開発者向け製品にまたがる 70 個の使い方を、1 項目 2〜4 文と一部のプロンプト例つきで並べたもの。書かれているのは Google 自身による機能紹介で、効果の測定があるのは 2 項目だけ。提供地域が書かれているのは 1 項目だけである。

> 📌 X bookmark: 110,127（2026-12-24 時点）

投稿したのは @NewsFromGoogle で、プロフィールは「Google と Alphabet 全体の最新ニュースと更新情報の公式の情報源」と名乗る認証済みの企業アカウントである（2026-12-25 に X API で確認）。記事の前書きで Google は、2026 年を通じて最新の Gemini モデル・検索の AI Mode・Ask Maps・Gemini in Chrome などの使い方を発信してきたとし、そのうち最も役立つ 70 個を 1 か所にまとめたと述べる。用途の例として Google が挙げるのは、動く Web アプリの試作・予算内の旅行計画・密度の高い調査資料の整理である。

このページは 70 項目を番号つきで全部転記する。記事は空行で 9 つのまとまりに分かれているが、まとまりの見出しと、記事に添えられていたはずの画像・動画はこの wiki のソースに収録されていない。以下の節の題は wiki 側で付けたもので、Google の見出しではない。また、各項目の手順は記事の説明をそのまま訳したもので、この wiki では 1 つも実機で試していない。

## 仕事と Workspace（1〜9）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 1 | Gemini アプリ | 生のままの実績メモと応募先の求人票を渡し、動詞を引き締め、成果を数値にし、経験を職務に合わせた履歴書の箇条へ直す |
| 2 | Workspace の音声機能 | Gmail・Google Docs・Google Keep で、話しかけて下書きを口述し、受信トレイから要点を取り出し、思いつきを書き留める |
| 3 | Google Meet の音声翻訳 | Gemini 4 Live Translate により、1 対 1 でもチームの会議でも 63 言語の任意の組み合わせでリアルタイムの音声翻訳が使える。参加者は各自、数クリックで翻訳音声と字幕を自分の言語で有効にでき、他の参加者の進行を止めない |
| 4 | Google Sheets の Fill with Gemini と `=AI` 関数 | 1 回の依頼で最大 3,000 セルを埋める・分類する・調べる。セルごとに Web の出典が付き、事実を確かめられる |
| 5 | Google Docs・Drive の Markdown | Markdown（.md）ファイルを変換なしでプレビュー・編集・共同編集できる。リアルタイムのコメント・版の履歴・レンダリング済みプレビューが付く |
| 6 | Chrome の Skills（デスクトップ） | Gemini in Chrome の会話履歴から気に入ったプロンプトを保存するか、内蔵の Skills ライブラリから選び、スラッシュ（/）の入力かプラス（+）のクリックでいつでも再実行する。例はレシピのページでのたんぱく質量の計算と、開いている買い物タブをまたぐ仕様の横並び比較 |
| 7 | Gmail の Gemini | 検索バーにキーワードでなく自然文の質問を入れると、メールから AI Overview が返る。長いスレッドは AI 生成の要約で追える。個人の Gmail アカウントで使える |
| 8 | Google Meet の Quick notes | 「Take notes for me」の既定が、主な決定と次の行動を 1 ページにまとめる Quick notes になった（全文の文字起こしは文書のタブに保存される）。通話後の画面から、Workspace Studio を介して 1 クリックでフォローアップのメールを下書きし、行動項目を Google Tasks に同期する |
| 9 | Google Vids | Gemini Omni 1.2 Flash により、より長く高品質な AI 動画クリップ・精密な編集・1080p へのアップスケールに対応。2027-01-31 までは Google アカウントがあれば誰でも、月あたりの AI 動画生成が 4 本から 25 本に増える |

9 番について記事は「6 倍」と書く。4 本から 25 本は wiki 側の割り算では 6.25 倍である。

## Gemini アプリ・端末・検索の日常利用（10〜19）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 10 | Gemini アプリのノートブック | サイドパネルの「new notebook」で、授業・就職活動・旅行ごとの専用の場所を作る。過去の会話を移し、PDF や学習ノートを加え、カスタム指示を設定すると、Web 検索と並べてプロジェクトの文脈が 1 か所に保たれる |
| 11 | Gemini への乗り換え時の取り込み | Gemini の取り込み設定を開き、内蔵の「好みを書き出すプロンプト」を前の AI アシスタントに貼り、書き出した ZIP をアップロードすると、会話履歴と好みを引き継げる |
| 12 | Gemini Live（カメラ・画面共有） | Live のアイコンからカメラを選び、複雑な説明書や点滅するエラーコードに向けて手順を尋ねる。画面共有でわかりにくいアプリの操作も聞ける。見せたものに対して作業もでき、店の商品をほしい物リストに読み込む、オンラインで比べている商品を Google Doc や Sheet にする、といった例が挙がる。通話を切ったあとも作業を続け、文書ができたら通知する |
| 13 | Gemini Live（1 日の要約と受信トレイ） | 「What emails and events do I need to know about today?」と言うと、Gmail と Calendar の重要な更新を音声で聞ける。メールの検索・要約・スター付け・アーカイブ・削除も声でできる |
| 14 | Pixel のホーム画面 | ホーム画面を長押しして「Widgets」→「Create」と進み、作りたいウィジェットを説明する。例は月の支出の記録・旅行までの日数・節目を知らせて週ごとの進み具合を記録する 2027 年の目標の記録 |
| 15 | Gemini in Chrome の auto browse | イベントの駐車場の予約・定期注文の更新・休暇の手配の整理のような複数手順のブラウザ作業を任せる。慎重さが要る手順は完了前に確認を求める |
| 16 | Gemini アプリの「Agent」タブ | 左メニューの新しい「Agent」タブで、短い質問・進行中の計画・裏で進める用事を 1 つの続いた会話にまとめる。締め切りを Google Calendar に入れる、Gmail に返信の下書きを置く、朝に受信トレイと予定の要点を受け取る、といった使い方が挙がる。進み具合は Activity で見られ、重要な操作は音声かワンタップの承認で確定する |
| 17 | Pixel の Rambler | Pixel 10・Pixel 11 と新しい motorola signature 27 の Gemini Intelligence の一部。話した返信から「um」のようなつなぎ言葉を除き、送れる形の文に整える |
| 18 | Search Live | Android・iOS の Google アプリで検索バーの下の Live アイコンを押し、音声で会話する。カメラで見ているものを見せられる。話すあいだ、手順や近くの店の一覧が Web リンクと一緒に画面に出る |
| 19 | AI Mode の継続チェック | 入手しにくいチケットの発売・週末の新しい催し・値下げなど、探す対象を AI Mode に伝えると、検索がサイト・フォーラム・小売店を継続して確認し、新しい情報が出たら Google アプリに Web リンクつきで知らせる |

10 番の「Gemini アプリのノートブック」と、21・22 番の「Gemini Notebook」が同じ製品の別の画面なのか別の機能なのかは、記事に説明が無く、この wiki では判断できていない。

## 学習と開発エージェント（20〜27）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 20 | Gemini Canvas | 会話の横の作業場所として、授業の PDF を単語カードに、表計算を料金計算機や記録表に変える。文章を選択してその場で調子を引き締めることもできる。Gemini アプリで会話を開き、Canvas を選んで、講義ノートを選択式のクイズにするよう頼む |
| 21 | Gemini Notebook の録音 | 手書きのノートや教材の写真を取り込む従来の使い方に加え、モバイルアプリの録音で講義や自分の考えを記録できる。記録は資料と同じ場所に置かれ、会話・引用・加筆に使える |
| 22 | Gemini Notebook のスライドと動画 | アップロードした資料からスライドかナレーションつきの動画概要を作らせる。レンダリングの前に、構成と見た目の様式を確認して直せる |
| 23 | Gemini の対話型 3D モデル | 回転する分子や物理のシミュレーションのように、難しい考えを会話の中で動かせるモデルとして見せるよう頼む。例は月の満ち欠けを回して見られるアニメーション |
| 24 | 検索の練習クイズ | 検索が、各解答に説明の付く対話型の練習クイズを作る。SAT のような標準テスト向けも作れる。例は「create a quiz with the most commonly tested vocab words to help me prep for the SAT.」 |
| 25 | Circle to Search | Android の画面で複数の対象を丸で囲み、全部について 1 つの質問をする。例は「what are all these fish, and how do they coexist?」 |
| 26 | Google Translate の練習 | 「practice」を押して水準と目標を設定すると、聞く・話すの練習が自分向けに作られる。Android の発音練習は AI が発話を分析してすぐ講評を返す。発音練習は米国とインドで、英語・スペイン語・ヒンディー語が対象 |
| 27 | Google Antigravity | デスクトップアプリとコマンドライン（CLI）で新しい Gemini モデルを使って開発する。対象プランでは Remote Agents がクラウドの仮想マシンで独立して動き、リファクタや機能の実装を始めたあと、モバイルやデスクトップのブラウザから進み具合を非同期に確認し、通ったテストとレビュー待ちのプルリクエストを受け取る。1 セッションに収まらない作業は `/swarm` が、分離した作業場所で並列のエージェントを調整し、編集の衝突を防ぐ |

## 作ることと開発者向け（28〜33）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 28 | Gemini の Canvas（手描きからアプリ） | 紙に描いた習慣の記録・家計の計算・ゲーム盤などの下絵を撮影して Gemini アプリに上げ、Canvas を選ぶと、動く Web アプリのプレビューになる。プロンプト例は「Can you code this app?」。色や機能は Canvas でその場で直せる |
| 29 | Google AI Studio | 最新の Gemini モデルで、プロンプトから本番に出せるアプリを作る。内蔵の Firebase 連携でデータベースと認証を足せる。Web アプリでは複数人で同時に使う体験や Google Workspace への直接接続が作れる。Kotlin と Jetpack Compose によるネイティブの Android アプリも作れ、ブラウザ内の Android Emulator でプレビューできるので手元の開発環境が要らない。対象となる新規の開発者は Web アプリを Google Cloud へ無料でデプロイできる |
| 30 | Project Genie | 感覚的な短い説明か自分の写真から世界を作り、Nano Banana 3 で世界とキャラクターを下見して調整し、一人称か三人称の視点でリアルタイムに歩き回る。例は「an underwater scene with lots of coral」に金魚のキャラクター |
| 31 | Gemini Docs MCP と Agent Skills | コーディングエージェントは学習データに時点の区切りがあるため、古い Gemini API のコードを生成することがある。Gemini Docs MCP サーバーはエージェントを最新の Gemini API ドキュメント（現行の SDK とモデル情報を含む）につなぎ、Gemini Agent Skills は現行の SDK の書き方へ導く指示を足す。設定は Gemini API のドキュメントにある |
| 32 | Gemini API の file slicing controls | Google AI Studio と Google Cloud の Gemini プラットフォームで、PDF・Office と OpenDocument のファイル（文書・スライド・表計算）・音声・動画を Gemini API にそのまま渡し、必要なページ・表計算のタブとセル・メディアの区間・コンテンツの層だけを要求できる。文脈がファイルの関係する部分に絞られ、トークンの課金は Gemini が調べた部分だけになる。最新の Gemini モデルで使える |
| 33 | Gemma 4 | Apache 2.0 ライセンスのオープンモデルで、オフラインでのコード・複雑な論理・エージェント型の作業に対応する。E2B と E4B はスマートフォンや Raspberry Pi のような端末でオフラインで動き、12B は 16 GB の VRAM かユニファイドメモリを持つノート PC で動き、量子化した 26B MoE と 31B は一般向けの GPU で動いてコードエディタやコーディング支援に使える。入手先は Hugging Face・Kaggle・Ollama。学習と適応は Google Colab・Google Cloud の Gemini プラットフォーム・ゲーム用 GPU でできる |

31 番について Google は、2026 年 4 月の自社の評価で、MCP と Skills を組み合わせると合格率が 96.3% になり、正答 1 件あたりのトークンは素のプロンプトに比べて 63% 少なかったと書く。評価の課題数・対象のエージェント・比較条件の詳細は記事に無い。

## 暮らしと買い物（34〜41）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 34 | Personal Intelligence | 本人が同意して Google Wallet・Drive・Photos を Gemini アプリか AI Mode の Personal Intelligence に接続すると、家計の相談や、確定申告に向けて散らばった Drive の文書をまとめるといった、本人に合った回答が得られる |
| 35 | Gemini in Chrome のサイドパネル | ツールバーの Ask Gemini アイコンでサイドパネルを開き、読んでいるページの横で、密度の高いページの要約・商品の比較・専門語の説明を頼む。例は長い手順ページの主な手順の要約と、返品規定にかかわる手数料と期限の書き出し |
| 36 | Gmail の Gemini（サブスクリプション探し） | Gmail のサイドパネルの Gemini に、自動で請求されるサービスを洗い出させる |
| 37 | Google Lens（古着） | Google アプリの Lens で古着を撮影し、「What decade is this sweater from?」「Can you tell me more about this designer?」のように尋ねる。品物の説明・相場・着こなしの案をその場で得られる |
| 38 | Gemini（予算内の贈り物） | 相手の短い説明・趣味を 2〜3 個・金額の上限を伝えると、一般的な一覧でなく具体的な案が返る |
| 39 | Universal Cart | 複数の小売店で気になる商品を Google の Universal Cart に保存すると、値下げと再入荷の通知が届き、店のプロモコードが見える。Google Wallet で特典の最も良い支払いカードを選んでから、Google Pay か小売店のサイトで決済できる |
| 40 | Price Insights | Google 上の商品を押すと、小売店をまたぐ価格の比較と、今日の価格が低い・標準・高いのどれかが見える。「Track price」を選ぶと、値下げ時に Google から通知を受けられる |
| 41 | Gemini for Home の Continued Conversation | Google Home アプリで有効にすると、「Hey Google」を繰り返さずに続きの質問ができ、会話の流れを覚える。背景の話し声を除き、対応言語では家の全員に働く。例は「Hey Google, what's the news today?」のあとに「Tell me more about the second story.」 |

## 住まい・服・料理・健康・娯楽（42〜47）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 42 | AI Mode（部屋の写真） | 部屋の写真を上げ、空間と好みに合う家具・壁の色・配置の案を尋ねる。例は「Based on my living room, what kind of couch would you recommend? The wall is 84 inches wide.」 |
| 43 | Gemini（服の下見） | 自分の写真と、気になる服のスクリーンショットを Gemini アプリに上げ、買う前に全身の組み合わせを見る。上着を別の色にするなど一部だけ変えられる |
| 44 | Google Photos のデジタルワードローブ | 過去の写真から服を自動で整理し、ワードローブのコレクションにする。種類（トップス・ボトムス・アクセサリー）で絞り込み、場面ごとのムードボードに組み合わせ、「Try it on」で着る前に仮想で試せる |
| 45 | Gemini（料理の代用と残り物） | 調理中に、手元にある材料での代用（だし・卵・バターミルク）や、残り物を手早い夕食にする方法を尋ねる |
| 46 | Google Health Coach | Google Health アプリで、目標・日課・器具・けがに合わせ、予定が変われば調整する。Google Health Premium の契約で、運動・睡眠・栄養・周期の記録にまたがる先回りの気づき、柔軟な週間の運動計画、「Ask Coach」での相談が使える。Pixel Watch と Fitbit で使え、他社の機器も接続できる |
| 47 | Ask YouTube と Ask Music | 気分に合わせたカスタムフィード、Ask YouTube のおすすめ、Ask Music の新しい曲で YouTube のホームを自分向けにする。Ask YouTube は Podcast Lineup として、選んだポッドキャストの週ごとの要約も作る |

## 旅行と移動（48〜56）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 48 | AI Mode の Canvas（旅程） | AI Mode でプラス（+）メニューから Canvas を選び、同行者・予算・ペース・ペット可の立ち寄り先など理想の旅を説明すると、航空便・ホテル・日ごとの立ち寄り先を含む計画の下書きが Canvas のサイドパネルに出て、追加の依頼で直せる。細部を多く伝えるほど旅程は具体的になり、細部が少なくても計画を作る |
| 49 | Intelligent Eyewear | フレームのタッチパッドを長押しして「start live translation」と言うと、Google Translate による 70 を超える言語の翻訳音声が耳に届く。声で目的地を設定し、Google Maps の徒歩・自転車・車の道案内を耳で聞ける |
| 50 | Google Flights の Flight Deals | 日程か行き先に融通が利くとき、左上のメニューから Flight Deals を開いて理想の旅を説明する。例は「week-long trip this winter to a city with great food, nonstop only.」。数百の航空会社と予約サイトにまたがるリアルタイムの Google Flights のデータから、考えていなかった行き先も含めて合う便を探す |
| 51 | Ask Maps | Gemini モデルと 3 億か所の新しい情報を使い、外出先の込み入った質問に答える。例は「Is there a public tennis court with lights on that I can play at tonight?」。出かけるときには、「Know Before You Go」の助言・天気・駐車場の情報が出る |
| 52 | Ask Maps（保存したリストの検索） | 保存した数百のピンをたどる代わりに Ask Maps に尋ねる。例は「Which spots saved in my lists have availability for five people in the next 30 minutes?」。リストをまたいで調べ、現在の空きを確認する |
| 53 | Google Maps ナビ中の Gemini | 車・徒歩・自転車のナビ中に、途中の立ち寄り先・近くにあるもの・到着予定時刻の共有を声で頼む。例は「OK Google, what neighborhood am I in?」「What are top-rated restaurants nearby?」 |
| 54 | Gemini（旅の予算と比較） | 1 日あたりか総額の上限を Gemini アプリに伝え、旅程を横並びで比べさせる |
| 55 | AI Mode（航空券の価格追跡） | 行き先と時期を説明し、「track these flight prices for me.」のように価格の監視を頼む。その行き先と日程の価格が変わるとメールが届く |
| 56 | Google Photos の Video Remix | Create タブの Video Remix（Gemini Omni による）で、映画風の光の当て直し・無地の背景の差し替え・水彩・スケッチブック・油絵の効果を数タップでかける |

56 番は動画の加工で、内容は次のまとまりに近い。記事の空行は 56 番のあとにあり、ここでは記事の区切りに従った。

## 写真と画像（57〜61）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 57 | Google Photos の video maker | Create タブの「video maker」で、作りたいハイライト動画を説明する。写真とクリップを選び、用意されたテンプレートを当て、選んだ曲のテンポにカットを合わせる |
| 58 | Ask Photos（編集） | 簡単な手直しから複数手順の込み入った編集まで、言葉で説明して頼む。例は「make it better」「remove the reflections and open my eyes.」 |
| 59 | Google Photos Recap | Photos アプリの上部から 2026 年の Recap を開く。Photos の Gemini 機能を有効にすると、選ばれたストーリー・遊びのあるテーマ（知らないうちに資格を得ていた職業、など）・本人向けのキャプションが加わる。共有の前に写真の入れ替えや非表示、曲の選択ができる |
| 60 | Gemini アプリの Nano Banana（自分の生活を反映した画像） | Personal Intelligence と Google アプリを接続していると、短いプロンプトが本人の好みと Google Photos のライブラリを使い、手動のアップロードが要らない。例は「Create a picture of my desert island essentials.」 |
| 61 | Nano Banana 3（部分の変更） | 上着・看板・商品のように画像の 1 か所だけを選び、ほかを保ったまま変える。特定の 16 進カラーコードで物の色を変えることや、透明な背景のステッカー作りもできる |

## 安全・家族・アカウント（62〜70）

| 番号 | 製品・機能 | 記事の説明 |
|---|---|---|
| 62 | Ask Family Link | Google Family Link アプリの会話の中で、子どもの利用状況の確認・助言の受け取り・子どもの端末設定の変更ができる。例は「Lock Alex's phone for dinner」「Adjust downtime to 8 p.m.」「Grant 30 minutes of bonus screen time.」 |
| 63 | SynthID Detector | 画像・動画・音声をアップロードすると、Google か提携先の AI 製品による SynthID の透かしが入っているかを調べられる |
| 64 | 広告の設定と広告主の確認 | 検索・YouTube・Discover の広告の 3 点メニューから、広告主の確認情報と「How this ad was made」を見られる。生成 AI が使われた場合の開示が含まれることがある。My Ad Center では広告の好みの設定と、慎重に扱いたい話題の制限ができる |
| 65 | Google Security Checkup とパスキー | 2 分の Security Checkup で、ログイン中の端末を確認し、使っていない外部アプリの接続を外す。パスキーを設定すると、見た目を似せたフィッシングサイトにパスワードを渡してしまう事故を防げる |
| 66 | 広告詐欺の見分けと報告 | 話がうますぎる申し出に注意し、Web アドレスを確かめ、3 点メニューから疑わしい広告を報告する |
| 67 | Pixel 11 の通話スクリーニング | 知らない番号からの着信でスクリーニングを押すと、Gemini が相手に用件を自然なやり取りで尋ね、その文字起こしが画面に出る。途中で出ることも切ることもできる |
| 68 | Circle to Search・Lens（詐欺メッセージの確認） | Android でホームボタンかナビゲーションバーを長押しして Circle to Search を開き、疑わしいメッセージを丸で囲むと、助言と次の行動の案を含む AI Overview が出る。Lens でも同じことができ、Android と iOS の Google アプリでメッセージのスクリーンショットを開いて使う |
| 69 | Android の保護者による使用制限 | Android 17 に更新される端末の設定に内蔵。PIN で保護され、1 日の利用時間・夜に端末をロックする休止時間・Google Play のダウンロードの年齢区分による絞り込み・特定アプリの制限や遮断を設定できる |
| 70 | Recovery Contacts | 端末を失くしたりアカウントに入れなくなったりしたとき、友人や家族が本人確認を手伝う。最大 10 人を登録でき、登録された人がアカウントや個人情報にアクセスすることはない |

66 番で Google は、前年に Gemini の助けでポリシー違反の広告の 99% 超を誰かの目に触れる前に止めたとし、人をだます広告となりすましの広告を厳しく禁じていると書く。

記事は、2027 年にも製品の発表・機能の更新・使い方の紹介を続けるという予告で終わる。

## 記事にある穴埋め式のプロンプト

記事が「次のようなプロンプトを試してほしい」として、空欄や置き換える語を含む形で載せているものを原文のまま転記する。短い発話の例は上の表に入れた。

履歴書の箇条を作る（1 番）:

```text
Act as a professional resume writer. Use my raw, unedited notes about my past work and turn it into four high-impact resume bullets for a _____ role. Start each bullet with a strong action verb. Keep the tone executive, clear, and ATS-friendly.
```

自動で請求されるサービスを洗い出す（36 番）:

```text
Find all recurring subscription receipts in my Gmail from the last 6 months. List the service, the monthly cost and the next renewal date.
```

予算内の贈り物を考える（38 番）:

```text
Give me 5 creative gift ideas under $100 for an outdoorsy dad who has everything, and 5 thoughtful gift ideas under $100 for a mom who loves gardening and cozy weekends.
```

残り物で作る（45 番）:

```text
I have leftover [ingredient 1], [ingredient 2], and [ingredient 3] in the fridge. Give me 3 easy, crowd-pleasing recipes I can make with that combination in under 30 minutes.
```

旅の型を比べる（54 番）:

```text
Create a 5-day camping and national park itinerary in the Southwest for around $350 a day — and give me variations for a solo wellness retreat and for budget backpacking.
```

5 本に共通するのは、役割か対象・数（4 個、5 案、3 品）・上限（金額、時間、期間）を 1 文の中で指定している点だと考えられる。これは wiki 側の読みで、Google が型として説明しているわけではない。

## 記事に書かれた利用条件

記事が機能ごとに書いている条件を集めると次のとおりである。ここに無い項目は、記事に条件の記載が無い。

- **地域と言語**: 26 番の発音練習だけが「米国とインド、英語・スペイン語・ヒンディー語」と書かれている。ほかの 69 項目に提供地域の記載は無く、日本で使えるかどうかは記事からは分からない
- **端末と OS**: 14 番は Pixel、17 番は Pixel 10・Pixel 11・motorola signature 27、67 番は Pixel 11、25 番と 26 番の発音練習は Android、69 番は Android 17 に更新される端末、6 番はデスクトップの Chrome
- **契約とプラン**: 27 番の Remote Agents は「対象プラン」、29 番の無料デプロイは「対象となる新規の開発者」、46 番の先回りの気づきなどは Google Health Premium、7 番のスレッド要約は個人の Gmail アカウント
- **期限と同意**: 9 番の月 25 本は 2027-01-31 まで。34 番と 60 番は本人が同意して Google のアプリを接続することが前提

## 位置づけ（wiki 側の読み）

この記事は発表ではなく、1 年分の機能紹介の再掲である。そのため各項目は薄く、手順の全体・料金・制限は元の発表や公式ドキュメントを見ないと分からない。この wiki の既存ページと重なる項目は次のとおりである。

Gemini Docs MCP と Agent Skills（31 番）は、[[tools/gemini-api-cli]] が転記した公式の使い分け表に「エージェントが GenAI SDK を import するアプリコードを書くとき」の手段として載っている。今回の記事は、その効果について Google 自身の評価の数字（96.3% と 63% 減）を足した形になる。

Google AI Studio（29 番）は、[[tools/google-ai-studio]] が無料でのアプリ構築とデプロイを記録している。今回の記事には、Firebase 連携によるデータベースと認証、Workspace への接続、ブラウザ内のエミュレータで確かめるネイティブの Android アプリが書かれており、Web の試作から先へ対象が広がっていると読める。

Gemini Notebook（21・22 番）は、[[tools/gemini-notebook-api]] が公式の REST API と MCP サーバーを記録している製品である。今回の記事が書くのはアプリの画面での録音・スライド・動画概要で、API からこれらを呼べるかは記事に無い。

Gemini Live（12・13 番）は、[[concepts/gemini-live-english-speaking-practice]] が英語の練習相手として扱っている。今回の記事では、カメラで見せたものを文書にまとめる作業を通話のあとも続けるという、会話の外に成果物を残す使い方が前に出ている。

Project Genie（30 番）は、[[companies/google]] の 2026-06-09 時点の記録では Ultra 限定とされていた。今回の記事にプランの記載は無く、対象が変わったかどうかは分からない。同じ企業ページが列挙する同梱製品のうち、Antigravity・Nano Banana・Gemini Omni・AI Mode も今回の 70 項目に出てくる。

70 項目のうち、名前に Gemini・AI Mode・Ask の付く機能が大半を占め、検索・地図・写真・メールという既存の製品の中に会話の窓口を置く配り方が一貫していると考えられる。独立した AI アプリの使い方として書かれているのは Gemini アプリの項目に限られる。

## 観察ログ（未検証）

- 2026-12-23: Google は 2026 年 4 月の自社評価で、Gemini Docs MCP と Agent Skills の併用により合格率 96.3%・正答あたりのトークン 63% 減（素のプロンプト比）と書く。課題と条件は記事に無い
- 2026-12-23: Google は前年、Gemini の助けでポリシー違反の広告の 99% 超を表示前に止めたと書く。分母と判定基準は記事に無い

## 問い

- file slicing controls（32 番）は、この wiki の取り込みで PDF や長い音声を必要なページ・区間だけ渡す用途に使えるか。課金が「調べた部分だけ」になる条件を公式ドキュメントで確かめたい
- Gemini Docs MCP と Agent Skills の「96.3%」は、どのエージェント・何問の評価か。Claude Code から Gemini API を呼ぶコードを書かせるときに同じ効果が出るか
- 70 項目のうち、日本のアカウントと日本語で実際に使えるのはどれか。Docs の Markdown 対応（5 番）と Chrome の Skills（6 番）から試す

## 関連

- [[companies/google]] — 提供元。AI 製品を Google One のプランに束ねる構成の記録で、今回の 70 項目に出る Antigravity・Project Genie・AI Mode などが同梱製品として載る
- [[tools/gemini-api-cli]] — Google 公式の `gemini-api` CLI。使い分け表に Gemini Docs MCP とスキルが載り、今回の 31 番と対応する
- [[tools/google-ai-studio]] — 29 番の製品。無料でのアプリ構築とデプロイの記録
- [[tools/gemini-notebook-api]] — 21・22 番の Gemini Notebook の公式 API と MCP サーバー
- [[concepts/gemini-live-english-speaking-practice]] — 12・13 番の Gemini Live を英語の練習に使う睿奇Re7 の方法
