# Gemini Notebook API（旧 NotebookLM の公式 API と MCP サーバー）

> **TL;DR**: Google が Public Preview で公開している Gemini Notebook（旧 NotebookLM）の公式 REST API とリモート MCP サーバー。個人の Google アカウントで、ノートブックの作成と資料の追加（Web・YouTube・テキスト・PDF・音声・画像など）をプログラムや Claude Code から実行できる。ノートブックの中身を取り出す操作と生成物の作成はロードマップ段階で、現時点の API でできるのは資料を入れる操作までである。

```mermaid
flowchart LR
  A["コーディングエージェント / スクリプト"] --> B["REST API または MCP サーバー"]
  B --> C["create_notebook: ノートブック作成"]
  B --> D["create_source: Web / YouTube / テキスト"]
  B --> E["upload_source: PDF / 音声 / 画像"]
  D --> F["処理状態 PROCESSING → ACTIVE"]
  E --> F
  F --> G["Gemini Notebook の画面で読む・質問する"]
```

これまで NotebookLM に資料を入れるには、ブラウザで URL や PDF を 1 件ずつ登録するか、[[tools/notebooklm-py]] のような非公式ライブラリで Google の非公開 API を呼ぶかの二択だった。公式ドキュメントは Gemini Notebook API を「ノートブックと資料をプログラムから作成・管理する REST インターフェース」と説明しており、資料を集めて登録する工程を公式の経路で自動化できるようになった。かぶまる（@kabumaru555、AI Creator & Indie Developer と自己紹介する個人）は 2026-11-29 の X ポストでこの公開を紹介し、手で登録する作業を「AI の下請け作業」と呼んで、Claude Code や Codex と組み合わせれば寝ている間に資料が集まり自分専用の知識データベースが育つ仕組みを個人でも組めると述べた。

## 公式ドキュメントが定める範囲

以下は Google の公式ドキュメント（developers.google.com/notebook/docs、2026-12-10 取得）の記載による。

- **提供段階と料金**: Public Preview で開発が続いている。Public Preview の期間中は無料で、下のレート制限と容量の上限が掛かる
- **使えるアカウント**: Public Preview の間は個人の Google アカウントに限られる。Google Workspace アカウントからの要求は `403 PERMISSION_DENIED` で失敗する。使うアカウントで Gemini Notebook（notebook.google.com）に 1 回サインインしておく必要があり、未サインインだとノートブック作成が `404 NOT_FOUND` になる
- **認証**: OAuth 2.0。Google Cloud プロジェクトで API（notebook.googleapis.com）を有効にし、`notebook` スコープ付きのアクセストークンを発行する。標準の `gcloud auth print-access-token` はこのスコープを含まないとクイックスタートが注意している
- **入れられる資料**: 公開の Web ページ（ログインや課金の壁が無い https の URL）、字幕のある公開または限定公開の YouTube 動画、プレーンテキストと Markdown の直接入力、ファイルのアップロード
- **アップロードできる形式**: PDF・Word（DOCX）・PowerPoint（PPTX）・ODT・EPUB・RTF・HWP・CSV・プレーンテキスト・Markdown・音声（`audio/*`）・動画（3GPP）・画像（`image/*`）。1 ファイル 200 MiB まで
- **資料の処理状態**: 追加した資料は `PROCESSING` から始まり、`ACTIVE` か `FAILED` に移る。クイックスタートは 2 秒おきに状態を取得して `ACTIVE` を待つ手順を示している

### MCP サーバーの 8 ツール

リモート MCP サーバーは `https://notebook.googleapis.com/mcp` にあり、Streamable HTTP で接続する。Claude Code では `claude mcp add gemini-notebook-api --transport http …` にアクセストークンとプロジェクト ID のヘッダーを付けて登録する。公開されているツールは次の 8 本（公式の表からの転記、日本語訳は wiki 側による）。

| ツール | 説明 |
|---|---|
| `create_notebook` | 新しいノートブックを作る |
| `get_notebook` | ノートブックのメタデータを取得する |
| `list_notebooks` | 呼び出し元がアクセスできるノートブックを一覧する |
| `update_notebook` | ノートブックの表示名を更新する |
| `create_source` | Web URL・YouTube 動画・プレーンテキスト・Markdown をノートブックに取り込む |
| `upload_source` | 小さいローカルファイル（4 MiB まで、base64 エンコード）を資料としてアップロードする |
| `get_source` | 資料のメタデータと処理状態を取得する |
| `list_sources` | ノートブック内の資料を一覧する |

MCP 経由のアップロードは 4 MiB まで、REST の `UploadSource` は 200 MiB までと上限が違う。大きい PDF や音声を入れるときは REST を直接呼ぶことになる。

### レート制限と容量の上限

| 対象 | 上限 |
|---|---|
| 読み取り要求（プロジェクト単位） | 毎分 100 回 |
| 書き込み要求（プロジェクト単位） | 毎分 100 回 |
| `CreateSource`（ユーザー単位） | 毎分 20 回 |
| `UploadSource`（ユーザー単位） | 毎分 20 件 |
| 1 資料の長さ | 50 万語 |
| 直接入力するテキスト | 1 MB |

ノートブック数と 1 ノートブックあたりの資料数は契約プランで決まる。

| プラン | ノートブック数の上限 | 1 ノートブックの資料数の上限 |
|---|---|---|
| Free | 100 | 50 |
| Plus | 200 | 100 |
| Pro | 500 | 300 |
| Ultra | 500 | 600 |

### ロードマップに載っている機能

公式のロードマップは、今後の対応として次の 5 項目を挙げている。現時点の API はこれらを提供していない。

- Google Workspace アカウントへの対応
- ノートブックと資料の削除
- Drive の URL を資料として追加
- ノートブックからの情報の取得
- 生成物（artifacts）の作成

## 紹介ポストの主張と公式記載の照合

かぶまるのポストの主張を公式ドキュメントと照らした結果を 4 区分で示す（照合は wiki 側による）。

- **一致**: Google 側の API 利用料が現在ゼロであること。Web と YouTube に加えて PDF・音声・画像を入れられること。MCP を設定すれば Claude Code から会話でノートブック作成と資料追加を頼めること。情報の取得と生成物の作成がロードマップに載っていること
- **公式に記載があり、ポストに無い制約**: Workspace アカウントは対象外であること。削除が API から実行できないこと。レート制限とプラン別の上限。MCP 経由のアップロードが 4 MiB までであること
- **公式ドキュメントで確認できなかった主張**: 「これまで法人向けだった公式 API が個人にも開放された」という経緯。取得した 6 ページに以前の法人向け API への言及は無い
- **かぶまる自身の構想**: Claude に調査と収集、Codex にノート作成と整理、DeepSeek に選別と登録を任せる分担や、スマホのメモから自動でノートが育つ環境。ポストに実装手順は書かれていない。公式のクイックスタートが例に挙げるコーディングエージェントは Claude Code と Cursor である

正式提供後の料金についてかぶまるは「未定」と書いており、公式ドキュメントにも Public Preview 後の料金の記載は無い。

## 位置づけ

この API で自動化できるのは資料を入れる工程で、ノートブックに質問して答えを得る工程と音声解説などの生成は、引き続き Gemini Notebook の画面か非公式の [[tools/notebooklm-py]] で行うことになると考えられる。[[concepts/notebooklm-claude-workflow]] が扱う「NotebookLM で知り、Claude で考える」分業のうち、公式 API で自動化できるのは NotebookLM へ資料を渡す前半までで、NotebookLM の出力を Claude へ渡す後半はコピー＆ペーストのまま残る。

削除が API に無い点は自動化の設計に影響する。エージェントが誤って作ったノートブックや重複した資料は画面から手で消すことになるため、自動登録を組むなら登録前の重複確認（`list_sources` で既存の資料を見る）を挟むのが安全だと考えられる。

この wiki は YouTube 動画の取り込みに `notebooklm` CLI を使っている。公式 API は要点の取得（情報の取得）を提供していないので、現時点でこの経路を置き換える材料にはならない。

## 観察ログ（未検証）

- 2026-12-10: Public Preview 中は無料という条件がいつまで続くか、正式提供後の料金がどうなるかは公式ドキュメントに記載が無い。ロードマップの「情報の取得」「生成物の作成」に時期の記載も無い

## 問い

- ロードマップの「情報の取得」が提供されたら、この wiki の YouTube 取り込みを非公式 CLI から公式 API へ移せるか？
- 資料の追加だけを自動化したノートブックは、読まれないまま資料が増える状態にならないか？（[[concepts/second-brain-hard-drive]] の「保存は思考でない」という批判が当たる範囲）
- Free プランの「1 ノートブック 50 資料」の上限で、自動収集は何日で埋まるか？

## 関連

- [[tools/notebooklm]] — Gemini Notebook（旧 NotebookLM）本体の活用ガイド
- [[tools/notebooklm-py]] — Google の非公開 API を使う非公式ライブラリ。質問・生成物のダウンロードなど、公式 API がまだ提供していない操作を持つ
- [[concepts/notebooklm-claude-workflow]] — NotebookLM と Claude をコピー＆ペーストでつなぐ分業。公式 API で自動化できるのは資料を渡す前半
- [[tools/gemini-api-cli]] — 同じ Google の、コーディングエージェントがシェルから呼ぶ公式 CLI。エージェントから Google の機能を呼ぶ公式経路のもう 1 本
- [[concepts/second-brain-hard-drive]] — 溜めること自体を批判する JA Westenberg の記事。自動収集の設計で読むべき反対意見
- [[companies/google]] — プラン（Free / Plus / Pro / Ultra）の構成
- [[tools/google-70-tips-2026]] — Google 公式の「使い方 70 選」。21・22 番が Gemini Notebook のアプリ側の機能（モバイルの録音・スライド・動画概要）
