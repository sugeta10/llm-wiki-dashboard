# AI コーディングエージェントを並列で動かす Mac の設定 9 項目（Luciano の記事と StudioYebisu の解説）

> **TL;DR**: Luciano（@antislopthesis）の X 記事は、初期設定の macOS は人が 1 つずつアプリを開く前提で調整されており、複数のエージェントが大量のファイルを書き換える使い方では CPU・GPU・メモリ・SSD の空きを奪い合うとして、9 つの設定と習慣を挙げる。紹介した StudioYebisu（@studio_yebisu）は 9 項目を 3 つにまとめ直したうえで、記事のコマンドには実行すると困るものがあると注意し、何も変更しない読み取り専用の点検プロンプトを先に使うことを勧める。

Luciano の説明では、Claude Code・Codex・Cursor・Gemini などのエージェントは一時ディレクトリを作り、毎分数千のファイルを書き、ヘッドレスブラウザを動かし、裏でコンパイルをする。macOS の検索インデックス（Spotlight）と iCloud の同期はファイルの変更を逐一追うので、エージェントがビルドしている最中に CPU を使う。Luciano は、設定にかかる時間は約 5 分で、Mac の掃除アプリは要らないと書く。

StudioYebisu の投稿は「SSD の寿命をかなり削っているかも」という書き出しだが、Luciano の記事が扱うのは SSD の空き容量とスワップによる速度低下で、寿命（書き込みによる劣化）への言及は記事の全文に無い。寿命の話は StudioYebisu の言い方である。記事に挙がる数字はすべて Luciano の申告で、測定の条件は書かれていない。

ブックマークの取得結果は投稿の冒頭 2 行だけだったので、投稿の全文、本人のリプライ、引用元の記事の全文を X API で取得して読んだ。

## 9 項目（Luciano の記事からの転記）

Luciano は前半 6 つを「誰もが気づかずにいる macOS の設定」、後半 3 つを「Apple Silicon でエージェントを毎日並列に動かして得た習慣」と呼ぶ。

| 番号 | 項目 | Luciano が挙げる理由 | すること |
|---|---|---|---|
| 1 | コードと AI のフォルダを Spotlight から外す | エージェントが作る数万の一時ファイル（node_modules・ビルドキャッシュ・会話記録など）を Spotlight が逐一インデックスし、ファンの音と熱による性能低下の原因になる | システム設定 > Spotlight > 検索のプライバシーで、コードのフォルダと `~/Library/Developer/Xcode/DerivedData` を追加。フォルダ選択の画面で Cmd + Shift + . を押して隠しフォルダを出し、`~/.claude`・`~/.cursor`・`~/.codex`・`~/.gemini` も外す。自作のキャッシュ置き場は名前の末尾を `.noindex` にする |
| 2 | Apple Intelligence を切る | Claude・GPT・Gemini を日常的に使うなら、内蔵のローカルモデルが SSD を 8〜14 GB（キャッシュが増えると 20 GB 超）使い、裏でインデックスを動かす | システム設定 > Apple Intelligence と Siri でオフ |
| 3 | Liquid Glass の効果を弱める | 半透明の反射を全ウインドウで描画し続け、GPU と熱を使う | アクセシビリティ > ディスプレイで「透明度を下げる」、動作で「視差効果を減らす」をオン。macOS 26.1 以降なら外観 > Liquid Glass を Tinted にする方法もある |
| 4 | 作業中のリポジトリを iCloud のデスクトップと書類に置かない | エージェントがパッケージを入れたりファイルを編集したりするたび、iCloud が数千のファイルのアップロードと競合確認を続ける。熱と、git リポジトリの破損の原因になる | コードとエージェントの作業場所をホーム直下（`~/Code` や `~/Projects`）へ移す。デスクトップの同期が不要なら「デスクトップと書類フォルダ」をオフ |
| 5 | 「システムデータ」の肥大を調べる | 消した容量が戻らない原因は 3 つ。Time Machine のローカルスナップショット、`~/.claude` にたまる Claude Code のセッションログ、中断したエージェントが残した `/tmp` のフォルダと古い DerivedData | Time Machine の対象からコードとビルドのフォルダを外す。`~/.claude/settings.json` に `"cleanupPeriodDays": 7` を書く。3 時間以上前の DerivedData を削除する（この 2 つには次節の注意がある） |
| 6 | ログイン項目・Chrome・Docker Desktop | 以前入れたアプリがログイン時に起動し、メモリを持ち続ける | ログイン項目を減らす。`chrome://settings/performance` でメモリセーバーをオン。Docker Desktop を OrbStack に替える |
| 7 | 残ったヘッドレスブラウザと起動中のシミュレータを止める | Playwright・Puppeteer・Xcode の UI テストを走らせたエージェントが、Chrome のヘルパーと iOS シミュレータを残す。シミュレータ 2 台と Chrome ヘルパー 30 個で 15〜25 GB のメモリを使うことがある | `xcrun simctl list devices booted` で確認し、テストが動いていなければ `xcrun simctl shutdown all` |
| 8 | SSD の空きを 60〜80 GB 保つ | Apple Silicon は CPU と GPU でメモリを共有し、あふれた分を SSD のスワップに出す。空きが約 35〜40 GB を切るとスワップが詰まり、TypeScript・Xcode・Gradle が 5〜10 倍遅くなる | `sysctl vm.swapusage` と `memory_pressure` で確認する |
| 9 | 実行中にスリープさせない | 長いリファクタやテストの途中で macOS がスリープし、エージェントが止まる | エネルギー（MacBook はバッテリー > オプション）で、電源接続時の自動スリープを防ぐ設定と「ネットワークアクセスによるスリープ解除」をオン。単発なら `caffeinate -i -s <コマンド>` で包む |

設定画面の項目名は記事の英語表記を日本語版の名前に置き換えたもので、実機の画面とは照合していない。Luciano は末尾で、AI のコーディングツールを常用するなら、ディスクとスワップの確認を週に 1 回するよう勧める。

## StudioYebisu の 3 分類

StudioYebisu は 9 項目を「やることは大きく 3 つだけ」とまとめ直している。

| 分類 | 対策の対象 | 含まれる項目 |
|---|---|---|
| OS の追跡を止める | CPU・発熱 | Spotlight からの除外、iCloud 同期からの移動、画面効果とスリープの調整 |
| 見えないメモリの消費を止める | RAM | 残ったブラウザとシミュレータの終了、常駐の整理、Apple Intelligence のオフ |
| システムデータの肥大とスワップの詰まりを防ぐ | SSD | 容量が戻らない原因の解消、空き 60〜80 GB の維持 |

## そのまま実行すると困る 2 点（StudioYebisu の注意と公式ドキュメント）

StudioYebisu は、記事のコマンドをそのまま実行するのは危ない箇所があると書き、2 つを挙げる。

1 つ目は `cleanupPeriodDays` である。StudioYebisu によると、既定の 30 日から 7 日に縮めると、`/rewind`（コードや会話の巻き戻し）用のファイルの控えも連動して 7 日で消え、1 週間前の作業を戻そうとすると「No files were restored」で失敗する。

この点は Claude Code の公式ドキュメントで確かめた。チェックポイントの説明のページは、セッションのファイル控えが保持期間の掃除で削除され、その時期は設定を変えていなければセッションが最後に控えを保存してから約 30 日後であること、控えが消えたチェックポイントへの巻き戻しは `No files were restored` で失敗しうること、長く残すには `cleanupPeriodDays` を設定することを書いている。`~/.claude` ディレクトリの説明のページは、`cleanupPeriodDays` より古くなると削除されるパスの表に、会話記録の `projects/<project>/<session>.jsonl` と、編集前のファイル控えの `file-history/<session>/` を並べている。会話記録とファイル控えが同じ設定値で消えるという StudioYebisu の説明は、公式の記載と合う。

2 つ目は一時フォルダの一括削除である。StudioYebisu は、`/tmp` を「3 時間以上前だから」と機械的に `rm -rf` で消すのは、長時間のジョブが動いていると事故になりやすいと書く。Luciano の記事が削除コマンドとして載せているのは DerivedData 配下を対象にした `find ... -mmin +180 -exec rm -rf` で、`/tmp` については容量を調べる `du` のコマンドと「古い /tmp のフォルダと DerivedData から 98 GB を回収した」という記述がある。`/tmp` を消すコマンドそのものは記事に載っていない。

以下は wiki 側の読みである。3 時間という基準は更新時刻で判定するので、3 時間を超えて動くジョブが早い段階で書いたきり触っていないフォルダは、動作中でも対象に入りうる。Luciano は「動いているジョブに触れないため」と書くが、3 時間より長いジョブには当てはまらないと考えられる。

## 読み取り専用の点検プロンプト（StudioYebisu のリプライ）

StudioYebisu は、削除コマンドを打つ前に、変更も削除もしない形で Mac のどこが詰まっているかだけを AI に点検させるのが安全だとして、Claude Code・Codex・Gemini CLI などに貼るプロンプトをリプライに置いた。全文を転記する。

```text
あなたはmacOSのAI開発環境を点検する監査アシスタントです。
【絶対ルール】ファイルやフォルダの削除・変更、プロセスの強制終了、設定の書き換え、sudoが必要なコマンドの実行は一切禁止です。完全な読み取り専用コマンドだけで以下5点を調査し、日本語でわかりやすく報告してください。

1. SSD空き容量とスワップ・メモリ圧迫度
- `df -h /` や `diskutil info /`、`sysctl vm.swapusage`、`memory_pressure` を確認し、Apple Siliconのスワップ安全ライン（空き60〜80GB以上、危険水域35〜40GB未満）に対して現在どの状態か判定する。

2. 開発キャッシュとAI関連フォルダの容量計測（削除は絶対しない）
- `~/Library/Developer/Xcode/DerivedData`、`~/Library/Developer/CoreSimulator/Devices`、`~/.claude`、`~/.codex`、`~/.cursor`、`~/.gemini`、`~/.npm`、`~/.gradle/caches`、`/tmp` の実測サイズを `du -sh` で確認し、大きい順に一覧化する（存在しないパスはスキップ）。

3. Time Machineローカルスナップショットの有無
- `tmutil listlocalsnapshots /` を実行できる場合は、削除済みデータを抱え込んでいるスナップショットが何件残っているか確認する。

4. 裏でメモリを食っているプロセスと放置シミュレータ
- `ps -eo rss,comm` をプロセス名ごとに合算してRAM消費量の上位12件を出す。あわせてヘッドレスChromeヘルパー等の大量残存がないか、Xcode環境があれば `xcrun simctl list devices booted` で起動しっぱなしのiOSシミュレータがないか確認する。

5. 設定上のリスク確認
- 現在の作業フォルダや主要なGitリポジトリが、iCloud同期されやすい `~/Desktop` や `~/Documents` 配下に置かれていないか確認する。
- `~/.claude/settings.json` が存在する場合、`cleanupPeriodDays` の値を確認する（既定30日より短くすると `/rewind` 用の巻き戻し履歴も早く消える点に注意）。

【出力形式】
- 上記1〜5の実測結果を簡潔にまとめたあと、「このMacで今すぐ安全に効く改善アクション上位3つ」（Spotlight検索除外、Apple Intelligence、スリープ設定などGUIで触るべき場所の案内を含む）と、「勝手に消すと危ない注意点」を提示してください。
- 実際に削除やプロセス終了を行うコマンドを実行したい場合は、勝手に実行せず必ず1項目ずつ私の許可を取ってください。
```

プロンプトの判定基準（空き 60〜80 GB、35〜40 GB 未満）は Luciano の記事の数字をそのまま使っている。

## 位置づけ（wiki 側の読み）

[[concepts/home-mac-mini-smartphone-delegation]] でまとが書いた、家の Mac mini を 24 時間つけたままにして外から指示する構成と、[[concepts/grok-bot-local-mac-codex-routing]] で kazuki hayakawa が書いた、常駐の MacBook にクラウドの Bot から仕事を渡す構成は、どちらも Mac が人の操作なしで長時間動くことを前提にしている。2 ページとも Mac 本体の設定には触れておらず、このページの 9 番（スリープ）と 5・8 番（残った一時ファイルと SSD の空き）は、その前提を保つための設定にあたると考えられる。

[[concepts/claude-code-orchestration]] が扱う worktree を使った並列運用は、リポジトリの複製を増やすので、1 番（Spotlight）と 4 番（iCloud）の影響を受けやすい使い方だと考えられる。

## 観察ログ（未検証）

- 2026-12-25: Luciano の申告では、古い `/tmp` のエージェント用フォルダと DerivedData の掃除 1 回で 98 GB を回収した。SSD の空きが約 35〜40 GB を切ると TypeScript・Xcode・Gradle が 5〜10 倍遅くなる、シミュレータ 2 台と Chrome ヘルパー 30 個で 15〜25 GB のメモリを使う、という数字も同じ記事のもので、機種・メモリ容量・測り方は書かれていない

## 問い

- この vault を動かしている Mac で点検プロンプトを走らせると、5 項目のどれが該当するか。launchd のジョブが止まった原因にスリープがあった経緯があり、9 番の設定がいまどうなっているかを先に見る
- vault のリポジトリと worktree の置き場所は iCloud の同期対象の外にあるか。Spotlight の除外に入っているか
- 「空き 35〜40 GB で 5〜10 倍遅くなる」は搭載メモリによって変わるはずで、自分の機種で `sysctl vm.swapusage` の値とビルド時間の関係を測れるか
- `cleanupPeriodDays` を短くせずに `~/.claude` の容量を抑える方法はあるか。公式ドキュメントの削除対象の表にある各パスのうち、容量が大きいのはどれか

## 関連

- [[concepts/home-mac-mini-smartphone-delegation]] — 家の Mac mini を 24 時間つけたままにし、スマホから指示するまとの構成
- [[concepts/grok-bot-local-mac-codex-routing]] — 常駐の MacBook にクラウドの Bot から仕事を渡す kazuki hayakawa の構成
- [[concepts/claude-code-orchestration]] — subagent・agent teams・worktree を使い分ける Claude Code の並列運用
- [[concepts/spare-quota-codebase-prompts-theo]] — 全マシンのエージェントの履歴を 6 か月以上残させる Theo の依頼文。保持期間を延ばす向きの使い方
- [[concepts/ipad-harness-mac-mini-remote]] — たつが家の Mac mini を iPad mini から動かす構成。Mac をスリープさせない、T3 Code を閉じない、という注意点を挙げる
