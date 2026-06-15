# Codex × Claude Code で回す Threads & Instagram 健全AI運用ガイド 2026

> AIコーディングエージェント（OpenAI Codex / Claude Code）を「司令塔」に、Threads と Instagram の投稿・返信・分析・広告までを **公式API＋AIツール** で半自動化する実践ガイド。手順・必要なリンク・そのまま使える設定ファイル雛形までを1本にまとめています。専門用語が分からない初心者の方も読める構成です（重い開発の話は後半に退避）。

## ⚠️ この資料の読み方（確度について）

- **作成日**: 2026-06-15 時点の情報。各サービスの仕様・価格・規約は頻繁に変わります。**最終確認は必ず公式ページで**行ってください。
- **確度マーク**:
  - ✅ 公式ドキュメントで確認済み
  - 🔶 一次情報はあるが流動的（価格・レート上限・製品名は改定されやすい）
  - ⚠️ 未確認・推測・伝聞（断定しない）
- 本資料は **非公式まとめ** です。Meta / OpenAI / Anthropic / 各ツール提供元とは無関係です。
- 「The Harness（IGハーネス / LINEハーネス）」に関する記述は、提供者・野田修一氏の公開YouTube動画2本を一次情報としています（末尾「出典」参照）。第三者検証ではない点にご留意ください。

## TL;DR（3行）

- **構図はシンプル**: Codex / Claude Code が「頭脳」、MCPと各社公式APIが「手足」、HeyGen・Runway等のAIツールが「素材工場」。これを組み合わせると Threads / Instagram 運用の大半を半自動化できる。
- **Threads は公式APIで自動投稿・返信管理まで正規サポート**（✅）。Instagram もリール/ストーリーのAPI公開・コメント→DM自動化が可能（✅）だが、**プロアカウント必須・アプリ審査・レート上限・規約**という4つの壁がある。
- **「全自動」より「半自動＋人の最終確認」が健全で安全**。自動フォロー・偽エンゲージメント・スクレイピングはMeta規約で禁止（⚠️）。生成と下書きまでAI、公開判断は人、が基本形。

## 目次

1. [全体像 — 何を作るのか](#1-全体像--何を作るのか)
2. [登場ツール早見表（役割マップ）](#2-登場ツール早見表役割マップ)
3. [土台 — Codex / Claude Code / MCP とは（初心者基準）](#3-土台--codex--claude-code--mcp-とは初心者基準)
4. [Threads編 — API取得 → 自動投稿 → 自動リプ → リサーチ](#4-threads編--api取得--自動投稿--自動リプ--リサーチ)
5. [Instagram編I — AIで素材を作る（リール・ストーリー）](#5-instagram編i--aiで素材を作るリールストーリー)
6. [Instagram編II — IGハーネスでコメント→DM自動化](#6-instagram編ii--igハーネスでコメントdm自動化)
7. [Instagram編III — LINEハーネスで自社商品へ導線](#7-instagram編iii--lineハーネスで自社商品へ導線)
8. [分析・広告編 — Manus と Meta Marketing API](#8-分析広告編--manus-と-meta-marketing-api)
9. [健全運用とToS — やっていいこと / ダメなこと](#9-健全運用とtos--やっていいこと--ダメなこと)
10. [使い方（初心者基準）— こんな悩み→こう頼むだけ](#10-使い方初心者基準--こんな悩みこう頼むだけ)
11. [もう一歩進んだ使い方（開発者向け）](#11-もう一歩進んだ使い方開発者向け)
12. [必要なリンク・ファイル集](#12-必要なリンクファイル集)
13. [出典](#13-出典)
14. [未確認・注意事項](#14-未確認注意事項)

---

## 1. 全体像 — 何を作るのか

まず難しい言葉を使わずに言うと、これは **「24時間働く SNS運用チームを、人を雇わずにソフトだけで組む」** という話です。

そのチームには3つの役割があります。

1. **頭脳（司令塔）** = Codex / Claude Code。あなたが日本語で「今日のThreadsを3本書いて、予約投稿して」と頼むと、手順に分解して実行してくれるAIエージェントです。
2. **手足（実行係）** = 各SNSの **公式API** と、それをAIから操作可能にする **MCP**（後述）。「実際に投稿する」「コメントを取ってくる」といった操作を担います。
3. **素材工場** = HeyGen・Pika・Runway・Higgsfield・Remotion・GPT画像生成 などのAIツール。アバター動画・AI動画・サムネ画像といった「中身」を作ります。

この3層を1つの流れにつなぐと、たとえば次のような運用ができます。

```
[頭脳] Claude Code が台本を生成
   → [素材工場] HeyGen がアバター動画化 / GPT画像でストーリー画像
   → [手足] Instagram Graph API でリール・ストーリーに公開
   → [手足] コメントが付いたら IGハーネス が自動でDM（特典/予約リンク）
   → [手足] LINEハーネス が見込み客をLINEに集約し、自社商品へ案内
   → [頭脳] Manus / Marketing API が数値を分析して翌日の改善案を出す
```

ポイントは、**全部をAIに丸投げして放置する**のではなく、**「危ない操作（公開・課金・DM一斉送信）の手前に人の確認を1枚挟む」** こと。これが「健全運用」の肝で、第9章で詳しく扱います。

---

## 2. 登場ツール早見表（役割マップ）

| ツール | 役割 | 立ち位置 | 確度 |
|---|---|---|---|
| **Claude Code**（Anthropic） | 司令塔。MCPで外部ツールを操作・定期実行・権限制御 | 頭脳 | ✅ |
| **OpenAI Codex** | 司令塔。MCPクライアント＋cron的な定期自動化 | 頭脳 | ✅ |
| **MCP**（Model Context Protocol） | AIと外部サービスをつなぐ共通規格（"AIのUSB-C"） | 接続規格 | ✅ |
| **Threads API**（Meta） | Threadsの投稿・返信・インサイト取得 | 手足 | ✅ |
| **Instagram Graph API**（Meta） | リール/ストーリー公開・コメント・DM | 手足 | ✅ |
| **Meta Marketing API** | Facebook/Instagram広告の作成・最適化・分析 | 手足 | ✅ |
| **IGハーネス**（The Harness） | コメント→自動DM、フォロー条件付き特典配布 | 手足（自前API運用を簡単化） | 🔶 |
| **LINEハーネス**（The Harness） | LINE公式の自動化（ステップ配信・フォーム・タグ） | 手足（自社商品への導線） | 🔶 |
| **HeyGen** | 台本→AIアバターが喋る動画 | 素材工場 | ✅ |
| **Pika** | 写真/テキスト→短尺AI動画・バズりエフェクト | 素材工場 | ✅ |
| **Runway** | シネマティックなAI動画（Image/Text to Video） | 素材工場 | ✅ |
| **Higgsfield** | カメラモーション/バズりプリセット主導のAI動画 | 素材工場 | 🔶 |
| **Remotion** | Reactコードで動画を量産（データ駆動） | 素材工場 | ✅ |
| **HyperFrames** | HTMLで動画を作るOSSレンダラー（AIエージェント向け） | 素材工場 | 🔶 |
| **GPT画像生成**（gpt-image-1） | テキスト→画像（サムネ・ストーリー画像） | 素材工場 | ✅ |
| **Manus** | 自律型AIエージェント。調査・レポート作成・ブラウザ操作 | 分析補助 | 🔶 |

> ⚠️ 元の依頼にあった「GPT Image 2.0」「Hyperframe」「Runway Gen-4」は、それぞれ正式名称・最新版が異なります。詳細は各章と第14章で正します。

---

## 3. 土台 — Codex / Claude Code / MCP とは（初心者基準）

### 3-1. Claude Code / Codex はどんな道具か

ひとことで言うと **「ターミナル（黒い画面）で動く、コードも書けるAIアシスタント」** です。チャットAIとの一番の違いは、**実際にあなたのパソコンやクラウド上でファイルを作り、コマンドを実行し、外部サービスを操作できる**こと。だから「文章を書く」だけでなく「投稿する」「データを取ってくる」まで一気にやれます。

- **Claude Code**（Anthropic）: MCP経由で数百の外部ツール・データソースに接続できるエージェント型CLI（✅ [docs](https://code.claude.com/docs/)）。
- **OpenAI Codex**: App / IDE拡張 / CLI / Web の4形態で提供されるコーディングエージェント。MCPクライアントとして外部ツールに接続できる（✅ [docs](https://developers.openai.com/codex/)）。

どちらでも本ガイドの内容は実現できます。「すでにChatGPT課金中ならCodex」「Anthropic課金中ならClaude Code」くらいの感覚で選んで構いません。

### 3-2. MCP とは（"AIのUSB-C"）

**MCP（Model Context Protocol）** は、AIアプリと外部システムをつなぐためのオープン標準です。公式は **「AIアプリにとってのUSB-Cポートのようなもの。一度作れば、どこでも統合できる」** と説明しています（✅ [modelcontextprotocol.io](https://modelcontextprotocol.io/introduction)）。

仕組みは「クライアント–サーバー型」。あるサービス（例: SNS投稿ツール）が **MCPサーバー** を用意して「投稿する」「下書き保存」などを **ツール（Tools）** として公開すると、Claude Code / Codex はそのツール一覧を読み取り、あなたの日本語指示に応じて呼び出します（✅ [architecture](https://modelcontextprotocol.io/docs/learn/architecture)）。

つまり、**SNS運用ツールがMCPに対応していれば、コードを書かずに「自然言語で操作」できる**ようになります。実際、後述の LINEハーネスは導入時に「MCP設定」を有効化でき、Claude Code から操作できる構成になっています（🔶 動画で確認）。

> 💡 たとえ話: MCPは「変換プラグ」。Claude Code という1つの本体に、LINEハーネス・Notion・GitHub…といった機器を、同じ規格のプラグで次々に挿していくイメージです。

### 3-3. 「定期実行」ができる＝放置運用の土台

SNS運用で効くのが **スケジュール実行**です。

- **Claude Code**: `/loop`（セッション内で間隔実行）、**Routines**（クラウドで実行・最小1時間間隔・マシン起動不要）、**Desktop scheduled tasks**（自マシン・最小1分間隔）の3系統。内部的に標準5フィールドのcron式（例 `0 9 * * 1-5` ＝平日9時）を受け付けます（✅ [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)）。
- **OpenAI Codex**: App の **Automations** で「Codexタスクを定期スケジュール実行」。日次・週次のほか **cron構文のカスタムケイデンス**も指定可能（✅ [automations](https://developers.openai.com/codex/app/automations)）。

これで「毎朝9時にThreadsのネタを3案出す」「夜にコメントをまとめて分析する」といった定期ジョブが組めます。

---

## 4. Threads編 — API取得 → 自動投稿 → 自動リプ → リサーチ

Threads は **公式APIが整っており、自動投稿・返信管理・インサイト取得が正規にサポート**されています（✅）。ここがThreadsの強みです。

### 4-1. APIキー（アクセストークン）を取得する手順

大枠の流れ（✅ [Threads get-started](https://developers.facebook.com/docs/threads/get-started)）:

1. **Meta開発者アカウント**を作成（[developers.facebook.com](https://developers.facebook.com/)）。
2. **アプリを作成**し、ユースケースで **「Threads」** を選択。アプリ作成時に Threads API 用の **アプリID / アプリシークレット** が発行されます。
3. メディア公開用に **公開HTTPSサーバー（ホスティング）** と、ダッシュボードから招待する **「Threadsテスター」** を用意。
4. **OAuth 2.0** でアクセストークンを取得。
   - 短期トークン: **1時間**有効
   - 長期トークン: **60日**有効（`GET /refresh_access_token` で期限前に更新でき、更新するたびにさらに60日延長）
5. 必要な権限（スコープ）:
   - 全エンドポイントに `threads_basic`
   - 投稿公開には `threads_basic` + `threads_content_publish`
   - 返信管理に `threads_manage_replies`、インサイトに `threads_manage_insights`

> ⚠️ 実運用の声（X伝聞・未確認）: Threads API の利用開始にあたり、Meta Business 認証や本人確認書類の提出が必要で「書類提出がかなり面倒」という報告があります。本番運用には審査・認証の時間を見込んでおくと安全です（出典: 個人のX投稿。一次確認は未取得＝⚠️）。

### 4-2. 自動投稿（テキスト/画像/動画/カルーセル）

投稿は **2ステップ方式**です（✅ [Threads posts](https://developers.facebook.com/docs/threads/posts)）。

1. `POST /{threads-user-id}/threads` … メディアコンテナを作成
2. `POST /{threads-user-id}/threads_publish` … 公開

対応する投稿タイプと主な上限（🔶 数値は改定されやすい）:

| 種類 | 上限・条件 |
|---|---|
| テキスト | 最大500文字 |
| 画像 | JPEG/PNG・最大8MB・幅320〜1440px |
| 動画 | MOV/MP4・最大300秒（5分）・最大1GB・23〜60FPS |
| カルーセル | 子要素2〜20個（1投稿としてカウント） |

**自動投稿のレート上限**（🔶）: 24時間の移動枠あたり **投稿250件 / 返信1,000件 / 削除100件**。投稿250件は複数の公式ページで一致。返信・削除の数値はoverviewページ由来で流動的（出典: [overview](https://developers.facebook.com/docs/threads/overview)）。

### 4-3. 自動リプ（返信管理）

返信まわりは「作成」よりも **モデレーション（管理）** に重きを置いた設計です（✅ [reply-management](https://developers.facebook.com/docs/threads/reply-management)）。

- `reply_control` で「誰が返信できるか」を制御（everyone / フォロー中のみ / メンションした人のみ）
- 返信の **非表示・表示切替**（`/manage_reply`）
- **返信承認制**: 投稿時に `enable_reply_approvals=true` → `GET /{threads-media-id}/pending_replies` で承認待ちを取得 → `/manage_pending_reply` で承認・無視

つまり「メンションを検知 → AIが文脈を理解した返信文を生成 → APIで返信」という自動リプ自体は技術的に可能です（🔶 コミュニティでも実装例あり・X伝聞）。ただし返信1,000件/日のレート上限が事実上のスパム防止ガードになっており、**大量無差別の自動返信は規約・体感の両面で非推奨**です（詳細は第9章）。

### 4-4. リサーチ自動化

「投稿ネタを探す」工程もAIエージェントの得意分野です。Claude Code / Codex に **Web検索系MCP** やブラウザ操作ツールを与えれば、

- 競合アカウントの伸びた投稿の傾向をまとめる
- 自分の過去投稿のインサイト（views/likes/replies）を取得して「伸びた型」を抽出
- トレンドワードから明日の投稿案を10本出す

といった定型リサーチを定期ジョブ化できます。インサイトは `threads_insights`（アカウント単位: views/likes/replies/reposts/quotes/clicks/followers_count/フォロワー属性）で取得できます（✅ [insights](https://developers.facebook.com/docs/threads/insights)）。

> 💡 運用の型（コミュニティ事例・⚠️ X伝聞、数値は鵜呑みにしない）: 「リサーチ→執筆→投稿→返信→監視」を役割分担した複数エージェント構成で1ヶ月継続できた、という報告や、複数アカウントを運用しAIが品質を項目別に採点して基準未満は投稿却下する「品質ゲート」を入れている例が見られます。**自動化に必ず人/AIの品質チェックを挟む**のは健全運用の良い習慣です。

---

## 5. Instagram編I — AIで素材を作る（リール・ストーリー）

Instagram は「素材（動画・画像）をAIで作り → 公式APIで公開」の半自動運用が現実的です。まず素材工場の各ツールを役割で整理します。

### 5-1. アバター動画 — HeyGen

**HeyGen**（[heygen.com](https://www.heygen.com/)）は、台本・写真・スライドを入れると **AIアバターが喋る動画**を自動生成するツールです（✅）。

- リアルなリップシンク（最新エンジン「Avatar IV」）、ボイスクローン、175以上の言語・自動吹き替え・字幕
- **API あり**（Avatar IV API。上位プランでセルフサーブ利用・🔶）
- 価格（✅ [pricing](https://www.heygen.com/pricing)）: Free $0（月3本・各1分・透かし）/ Creator $29 / Pro $49 / Business $149。API従量は1080pで約$4/分という第三者ガイド記載（🔶）

**SNSでの使い所**: 顔出ししたくない人の「中の人」アバターを量産、台本だけで毎日投稿、1本を多言語へ横展開。縦型ショート（〜1分）向き。

### 5-2. AI動画 — Pika / Runway / Higgsfield

3つは似て非なるものです。混同しないよう整理します。

- **Pika**（[pika.art](https://pika.art/)・✅）: 写真/テキストから短尺AI動画＋「Pikaffects」というバズりエフェクトが看板。**アバター特化ではなく動画生成＋エフェクト**。価格 Free / Standard $8 / Pro $28 / Fancy $76（✅）。冒頭3秒のフック作りに強い。
- **Runway**（[runwayml.com](https://runwayml.com/)・✅）: シネマティックなImage/Text to Video。**現行フラッグシップは Gen-4.5**（🔶 2026年6月時点。依頼にあった「Gen-4」は前世代）。価格 Free / Standard $12 / Pro $28 / Max $76（✅）。実写トーンの本格映像向き。
- **Higgsfield**（[higgsfield.ai](https://higgsfield.ai/)・🔶）: **カメラモーション制御＋40以上のバズりプリセット**が特徴。Sora 2・Kling・Veo 3 等を束ねるアグリゲーター型。価格は公式ページが取得できず二次情報間で食い違うため**未確認**（⚠️）。

> 「アバターが喋る動画」= HeyGen、「景色・演出の動くカット」= Runway/Pika/Higgsfield、と覚えると選びやすいです。

### 5-3. コードで量産 — Remotion / HyperFrames

決まったテンプレに数値や文章だけ差し替えて**動画を大量生成**したいなら、コード型が効きます。

- **Remotion**（[remotion.dev](https://www.remotion.dev/)・✅）: Reactで動画を組み、データ駆動でMP4を量産。**ライセンス注意**: 個人・3人以下の企業は無料で商用可、**4人以上のチームは有料**（Creators＝$25/月・席。ほかに従量課金の Automators プランあり・🔶）。テロップ/グラフ/ダッシュボードの自動量産に最適。
- **HyperFrames**（HeyGen製・🔶）: **HTML/CSS/JSで書くと動画になるOSSレンダラー**。LLM（AIエージェント）がHTMLを生成しやすい点を活かした「エージェント向け動画生成」が狙い。役割はRemotionに近く、入力がReactではなく素のHTMLな点が違い。
  - ⚠️ 元依頼の「Hyperframe（単数）」は、正しくは **HyperFrames**（HeyGen製）を指すと思われます。公式トップの直接確認は未達（複数の二次情報で一致）。同名の無関係製品が存在し得るため文脈に注意。

### 5-4. ストーリー用の画像 — GPT画像生成（gpt-image-1）

- OpenAIの画像生成モデルの**公式名は `gpt-image-1`**（および `gpt-image-1-mini`）です（✅ [image-generation-api](https://openai.com/index/image-generation-api/)）。テキスト＋画像入力→画像出力で、APIからサムネ・ストーリー画像・バナーをバッチ生成できます。
- ⚠️ 元依頼の「**GPT Image 2.0**」という名称は公式名として確認できませんでした。`gpt-image-2`（ChatGPT Images 2.0）に言及する二次情報は複数ありますが、**OpenAI公式の一次告知を確認できていない**ため、本ガイドでは確実な `gpt-image-1` を基準に記載します（第14章参照）。

### 5-5. リール・ストーリーをAPIで公開する

作った素材は **Instagram Graph API** で公開します（✅ [content-publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing)）。

- **前提**: Instagram **プロフェッショナルアカウント（ビジネス or クリエイター）が必須**。個人アカウントは不可。
- **リール**: 動画コンテナ作成時に `media_type=REELS` → publish の2ステップ。
- **ストーリーズ**: コンテナ作成時に `media_type=STORIES`。
- **公開レート上限**: 24時間の移動枠で **APIからの公開100件まで**（🔶 過去は25件だった経緯あり・数値は要再確認）。

> アクセス方式は2つ。**Instagram API with Instagram Login**（メディア公開・コメント・DMまで）と **Instagram API with Facebook Login**（＋ハッシュタグ検索・他ビジネスのメタデータ取得＝分析向き）。用途で選びます（✅ [instagram-platform](https://developers.facebook.com/docs/instagram-platform)）。

---

## 6. Instagram編II — IGハーネスでコメント→DM自動化

ここからは、上記の公式APIを**自分でゼロから実装せずに使えるようにした無料ツール**「**IGハーネス**」（提供: 野田修一氏「The Harness / ハーネス0円」）の話です。以下は同氏の公開YouTube動画を一次情報としています（🔶 第三者検証ではありません）。

### 6-1. IGハーネスができること

**「投稿に決めたキーワードがコメントされたら、自動でDMを送る」** を中心に、

- コメント→自動DM（特典・予約リンク・商品ページ・資料など）
- **フォロー条件付き配布（フォローループ）**: フォローした人にだけ特典を渡し、フォロワーと見込み客リストを同時に増やす
- 特定のリールへの反応・ストーリーメンションをトリガーに発動
- 配布後のフォローアップ（※Instagramの**24時間メッセージングウィンドウ**内）

業種別の使い所として、店舗/サロン（「予約」コメント→予約リンクDM）、物販/EC（在庫・商品ページDM）、教室/コーチ/士業（体験・資料DM）などが挙げられています。

### 6-2. 必要なもの（3つ）と料金の実態

動画で案内されている準備は3つ:

1. **Cloudflare アカウント**（無料）… ハーネスが動く場所
2. **R2（Cloudflareのストレージ）を有効化**… クレジットカード登録が必要だが**無料枠で運用＝請求0円**（画像/動画の配信元。10GB無料）
3. **Node.js**（自分のPCに導入）… セットアップコマンドを打つため

> 「0円」の内訳は **Cloudflareの無料枠 + R2無料枠（カード登録のみ）+ ツール自体が無償** という意味です（🔶）。カード登録が必要な点、無料枠を超えれば課金され得る点は理解しておきましょう。

### 6-3. 導入手順の流れ（要約）

1. ターミナルでセットアップコマンドを実行（`npx create-...`系。具体名は動画/配布元の最新案内に従う）。Cloudflareの認証画面が自動で立ち上がるので画面どおり許可。
2. **Facebookアカウント** → **Meta開発者アカウント**（電話番号が必要）を作成。
3. **アプリを作成**。⚠️ **アプリ名に「Instagram」「IG」を入れると弾かれる**ため、無関係な名前（例: `test001`）にする。**ユースケースは全て選択**すると Instagram API が出てくる。
4. アプリ設定（ベーシック）で **App ID / App Secret / ページアクセストークン** を取得。
5. **Instagramアカウントをプロアカウント（クリエイター/ビジネス）に切替** → **Instagramテスター役割を割り当て** → Instagram側の「アプリとウェブサイト」から招待を**承認**。
6. **Verifyトークン / コールバックURL / Instagramビジネスアカウント ID** を設定（空白混入に注意）。
7. **アプリを「公開」** に切替。公開には **プライバシーポリシー / データ削除手順 / 利用規約のURL3点** とアプリアイコン、カテゴリ（例: Utility/Productivity）が必要。**未公開だとテスター以外からの受信が動かない**。
8. 管理画面で最初のキャンペーン（例: 「DMキーワード自動返信」）を作成 → 実際にコメントしてDMが届くかを検証。

> 動画では、コメント「テスト」→DM受信→フォローゲート→リンク配布→フォロワー+1 までを実機で確認しています（🔶）。

### 6-4. ⚠️ フォロー条件付き配布の注意

「フォローしたら特典」という**フォローゲート（エンゲージメント誘導）は、Metaのポリシー上グレーになり得る領域**です（⚠️）。Metaは偽エンゲージメントやエンゲージメント誘導（engagement bait）を問題視しています。**コメント→DM自体は一般的**ですが、「フォロー必須の報酬配布」は最新の規約・運用ポリシーを必ず確認のうえ、過度なインセンティブ設計を避けてください（第9章で詳述）。

---

## 7. Instagram編III — LINEハーネスで自社商品へ導線

Instagram/Threadsで集めた見込み客を**LINE公式アカウントに集約し、自社商品へつなぐ**のが LINEハーネスの役割です。本セッションのMCPツール群とも一致しており、機能は次のとおり（🔶 動画＋MCP仕様で確認）。

### 7-1. LINEハーネスでできること

- **ステップ配信（シナリオ）**: 友だち追加・タグ付与・手動をトリガーに、遅延付きで複数メッセージを順送り
- **セグメント配信 / 一斉配信**（タグ・条件で絞り込み、予約配信も）
- **フォーム**（回答を収集→自動タグ付け→シナリオ自動登録）
- **タグ管理 / リッチメニュー / クリック計測リンク**
- **広告コンバージョン連携**（Meta / X / Google / TikTok のピクセルに送客成果を連携）

つまり「Instagramで特典DM → LINE友だち追加 → ステップ配信で関係構築 → フォームで申込 → 自社商品へ」という導線を、ノーコードで組めます。

### 7-2. 導入手順の流れ（要約）

動画のチェックリスト（所要およそ20分・✅ 動画内で明言。実際はスキル・環境で変動）:

1. **Cloudflareアカウント作成**（無料）＋ **R2にカード登録**（請求0円・10GB無料）
2. **LINE公式アカウント作成**（無料・メール/電話認証）
3. 応答設定: **挨拶OFF・応答メッセージOFF・Webフック ON**（メッセージングAPI設定から）。**チャンネルID / チャンネルシークレット**を控える
4. **LINE開発者アカウント** → プロバイダー（大きい箱）の中に「メッセージングAPI（公式アカウント）」と「LINEログイン」を入れる入れ子構造を理解
5. **LINEログインチャンネルを追加** → **公開**（公開しないと後で動作不良）。**LIFF**アプリを追加（スコープ3つにチェック。**プロフィールのチェック漏れに注意**／友だち追加オプションは「アグレッシブ」）
6. **LIFF ID / チャネルアクセストークン（長期）** を取得し、**連携設定（リンクされた公式アカウント）**を必ず行う（忘れがち）
7. ターミナルでセットアップ（`npx create-...`系。**プロジェクト名は半角英数・同名は上書きに注意**）。集めた文字列（シークレット/長期トークン/チャネルID/LIFF ID）を貼り付け → テーブル・R2バケット作成 → **MCP設定は「はい」推奨**
8. 最後にWebフックURL・LIFFエンドポイントURLを自分のURLへ差し替え、友だち追加QR → 管理画面（APIキーでログイン）→ 友だち追加時の挨拶シナリオを作成 → 実機で確認

> 動画では「基本の導入と一般的な使い方ではClaude Codeは一度も使っていない」「フォーム作成や独自自動化など**さらに踏み込んだ時に Claude Code が活きる**」と整理されています（✅ 動画内発言）。

---

## 8. 分析・広告編 — Manus と Meta Marketing API

### 8-1. Manus でデータ分析・レポート（自動投稿は慎重に）

**Manus**（[manus.im](https://manus.im/)・🔶）は「タスクを丸投げするとブラウザ操作・調査・成果物作成までこなす」自律型AIエージェントです。スライド作成・サイト構築・Web自動操作（browser operator）・Wide Research などに対応し、**API も提供**（✅ open.manus.ai/docs）。

- **現実的な使い所**: SNSのインサイトを取り込んで「伸びた投稿の共通点レポート」「翌週の投稿カレンダー案」を半自動で作る、競合調査をまとめる、といった**分析・レポート系**。
- ⚠️ **Instagram専用の公式コネクタは確認できませんでした**。「自動でストーリー投稿」までManusに任せるのは、Instagram側の自動化規約・BANリスクがあり**未確認・非推奨**。投稿は前述の **公式Graph API**（第5章）で行い、Manusは**分析と素案づくり**に使うのが安全な切り分けです。
- ⚠️ 価格・「Meta傘下か」の帰属情報は流動的（公式トップに "part of Meta" 表示があるが、報道では当局審査で差し止め→解体交渉中との二次情報）。本ガイドでは判断材料にしません。

### 8-2. Meta Marketing API + Advantage+ でAI広告

広告も**APIでプログラム制御**できます（✅ [marketing-api](https://developers.facebook.com/docs/marketing-api/)）。

- キャンペーン/広告セット/広告の **作成・更新・削除・配信管理**、複数広告の一括運用
- **Ads Insights API** で成果データ（エンゲージメント・コンバージョン・ROAS等）を取得
- **ルールベース自動化**（しきい値で広告の開始/停止・入札調整・予算再配分）
- **Meta Advantage+**（✅ [advantage-plus](https://www.facebook.com/business/ads/meta-advantage-plus)）= AI自動最適化スイート。Advantage+ ショッピング（クリエイティブ・オーディエンス・予算・配信先をMLが自動化、最大150のクリエイティブ組合せ生成）、Advantage+ オーディエンス/クリエイティブなど。
  - ⚠️ Marketing APIから Advantage+ を**どこまで制御できるか**のAPI対応範囲は未確認。

**AI×広告の現実的な型**: HeyGen/Runway/GPT画像で**広告クリエイティブを量産** → Marketing APIで入稿 → Advantage+で配信最適化 → Ads Insights APIの数値をClaude Code/Manusが分析 → 翌週のクリエイティブ案に反映。**素材生成と分析をAI、配信最適化をMetaのML**、と分担します。

> 注意（🔶）: Marketing API の本番利用には **App Review（Standard Tier・ads_read・ads_management）** と、Advanced Access には **ビジネス認証**が必要です。

---

## 9. 健全運用とToS — やっていいこと / ダメなこと

ここが本ガイドで一番大事な章です。「健全なAI運用」を名乗る以上、**規約で禁止される行為を避け、公式APIの範囲内で自動化する**のが大前提です。

### 9-1. 線引き（早見表）

| 行為 | 公式APIで許容か | 備考 |
|---|---|---|
| 投稿の自動公開（Threads / IGリール・ストーリー） | ✅ 正規サポート | レート上限内（Threads 250/日・IG 100/日 ＝🔶） |
| 広告の自動作成・最適化 | ✅ Marketing API + Advantage+ | App Review・ビジネス認証が必要 |
| 24時間枠内のDM自動応答 | ✅ Messaging API | 枠外は Human Agent タグ（最大7日・🔶）で手動応答のみ |
| コメント受信→自動DM | 🔶 技術的に可能 | 大量無差別送信はスパム規約リスク |
| フォロー必須の特典配布（フォローゲート） | ⚠️ グレー | エンゲージメント誘導ポリシーに触れ得る。要規約確認 |
| 自動フォロー / 自動いいね（非公式手段） | ❌ 禁止 | 偽エンゲージメント・自動化行動として規制 |
| 公式API外のスクレイピング | ❌ 禁止 | Platform Terms / 自動データ収集ポリシー違反 |
| エンゲージメント水増し・bot大量配信 | ❌ 禁止 | Account Integrity 違反 |

（出典: 各API仕様＋ [Meta Platform Terms](https://developers.facebook.com/terms/)。⚠️ 規約原文の逐語は本調査で取得できず＝方向性は確実だが条項の逐語は未確認。第14章参照）

### 9-2. 健全運用の3原則

1. **公式APIを使う**。非公式の自動フォロー/いいねツールやスクレイパーは使わない。これがBAN回避の最短ルート。
2. **「全自動」より「半自動＋人の最終確認」**。生成・下書きまでAI、**公開・課金・DM一斉送信は人が承認**。Codexの承認モードや Claude Code の権限ルール/フックで「投稿の手前に確認を強制」できます（第11章）。
3. **量より質のゲートを置く**。AIに品質採点させ、基準未満は出さない。レート上限いっぱいまで投げない。スパム的挙動はアルゴリズム上もマイナス。

### 9-3. プロンプトインジェクションに注意（⚠️ 重要）

エージェントに「外部から取り込んだ文章（リプライ・コメント・DM）」を読ませる運用では、**その中に悪意ある指示が混ざる**リスク（プロンプトインジェクション）があります。Claude Code公式も「外部コンテンツを取得するサーバーはインジェクションのリスクにさらす」と明記（✅ [mcp](https://code.claude.com/docs/en/mcp)）。対策は **権限のdeny境界（ランタイム強制）＋確認ステップ＋最小権限**の多層防御です。

---

## 10. 使い方（初心者基準）— こんな悩み→こう頼むだけ

難しい設定は後回しにして、まずは「AIに何と頼めば動くか」から。下の対応表の右側を、Claude Code / Codex にそのまま打ち込む感覚で使えます（前提: 各MCP/APIの接続が済んでいる状態）。

### 10-1. 悩み→頼み方 対応表

| あなたの悩み | こう頼むだけ |
|---|---|
| 今日のThreadsのネタが浮かばない | 「過去30日で伸びた自分のThreads投稿の共通点を3つ出して、それに沿った投稿案を5本書いて」 |
| 投稿を毎朝決まった時間に出したい | 「平日朝9時に、用意した下書きフォルダから1本を予約投稿するジョブを作って。公開の前に私の確認を挟んで」 |
| コメントに返すのが追いつかない | 「新しいコメントを取得して、丁寧な日本語の返信案を作って。送信は私がOKしたものだけ」 |
| リール用の動画を作りたい | 「この台本でHeyGenのアバター動画を1本作って、縦型ショート用に書き出して」 |
| ストーリー用の画像が欲しい | 「この告知文に合う正方形のストーリー画像を3案、gpt-image-1で作って」 |
| 数字を見るのが苦手 | 「先週のインスタのインサイトを取って、良かった点・悪かった点・来週の改善案を箇条書きで」 |

### 10-2. そのまま試せる短いプロンプト例

```text
# Threads 投稿案づくり（リサーチ込み）
私のThreadsアカウントの直近インサイトを取得して、
views上位5投稿の「型（書き出し・長さ・話題）」を分析。
その型に沿った新規投稿案を5本、各500文字以内で書いて。
誇張表現（必ず/絶対/神/ヤバい等）は使わないで。
```

```text
# 半自動の安全運用（公開は人が承認）
明日ぶんのThreads投稿を3本作って、_drafts/ に保存するだけにして。
実際の公開はしないで。私がレビューしてOKを出したものだけ公開する運用にしたい。
```

```text
# Instagram 分析レポート
先週のInstagramビジネスアカウントのインサイト（リーチ/保存/プロフ遷移）を取得して、
「伸びた投稿の共通点」「翌週やること3つ」を日本語のレポートにまとめて。
```

> 💡 コツ: **最初は必ず「保存するだけ・公開しない」で頼む**。出力の質を確かめてから、徐々に自動化の範囲を広げると安全です。

---

## 11. もう一歩進んだ使い方（開発者向け）

ここからは設定ファイルやコマンドを触れる人向け。**「安全に自動化する」ための具体策**を中心にまとめます。

### 11-1. 「公開の手前で必ず止める」を仕組みで強制する

- **Claude Code**: `settings.json` の `permissions` は **deny → ask → allow** の順で評価され、**モデルではなくランタイムが強制**します（✅ [permissions](https://code.claude.com/docs/en/permissions)）。投稿系MCPツールを `ask`（毎回確認）にしたり、`mcp__*` で一括denyして必要なものだけ許可する設計が有効。**PreToolUseフック**で「投稿ツールの直前に人間確認を注入」する決定論的ガードも組めます（✅ [hooks](https://code.claude.com/docs/en/hooks)）。
- **Codex**: サンドボックス（read-only / workspace-write / danger-full-access）と承認モードで、**デフォルトはネットワークなし・ワークスペース書き込みのみ**。外部送信時に確認が入ります（✅ [sandboxing](https://developers.openai.com/codex/concepts/sandboxing)）。

### 11-2. 役割を分ける（Subagent / Skill）

- **Subagent**（Claude Code）: 「リサーチ用」「返信文ドラフト用」など、**ツール権限を絞った専門エージェント**を分離。投稿権限はドラフト担当に渡さない、といった設計ができます（✅ [sub-agents](https://code.claude.com/docs/en/sub-agents)）。
- **Skill**（Claude Code）: 投稿フォーマットや命名規則などの**定型手順を `.claude/skills/<名前>/SKILL.md` に封入**。使う時だけ読み込まれ、毎回同じ品質で再利用できます（✅ [skills](https://code.claude.com/docs/en/skills)）。

### 11-3. 定期実行（cron）

- Claude Code の `CronCreate` は標準5フィールドcron式（例: `0 9 * * 1-5` ＝平日9時）。Routines（クラウド・最小1時間）/ Desktop（最小1分）から選択（✅）。
- Codex の Automations は cron構文のカスタムケイデンスに対応（✅）。

### 11-4. AGENTS.md / CLAUDE.md で「運用憲法」を書く

- **AGENTS.md**（[agents.md](https://agents.md/)・✅）= 「エージェント向けのREADME」。ビルド手順・規約・**やってはいけないこと**を書く。Codex / Cursor 等が横断的に読む。ディレクトリツリーの**最も近いファイルが優先**。
- **CLAUDE.md** = Claude Code に向けた指示・事実の層。ただし**実際の許可/禁止を強制するのは settings.json 側**。CLAUDE.mdは「何を試みるか」を方向づけ、settings.jsonが「何を許すか」を決める、という役割分担を意識します（✅）。

---

## 12. 必要なリンク・ファイル集

### 12-1. リンク集（公式）

**司令塔・規格**
- Claude Code Docs: https://code.claude.com/docs/en/mcp ／ scheduled-tasks ／ skills ／ sub-agents ／ hooks ／ permissions
- OpenAI Codex Docs: https://developers.openai.com/codex/ ／ /codex/mcp/ ／ /codex/app/automations
- AGENTS.md: https://agents.md/
- MCP: https://modelcontextprotocol.io/

**Meta（Threads / Instagram / 広告）**
- Threads API: https://developers.facebook.com/docs/threads
- Threads 投稿: https://developers.facebook.com/docs/threads/posts ／ 返信管理: /threads/reply-management ／ インサイト: /threads/insights
- Instagram Platform: https://developers.facebook.com/docs/instagram-platform
- コンテンツ公開: https://developers.facebook.com/docs/instagram-platform/content-publishing
- Webhook: https://developers.facebook.com/docs/instagram-platform/webhooks
- Marketing API: https://developers.facebook.com/docs/marketing-api/
- Meta Advantage+: https://www.facebook.com/business/ads/meta-advantage-plus
- Platform Terms（規約）: https://developers.facebook.com/terms/

**素材工場（AIツール）**
- HeyGen: https://www.heygen.com/ ／ Pika: https://pika.art/ ／ Runway: https://runwayml.com/ ／ Higgsfield: https://higgsfield.ai/
- Remotion: https://www.remotion.dev/ ／ HyperFrames: https://hyperframes.heygen.com/（⚠️ 公式トップ未確認）
- GPT画像生成（gpt-image-1）: https://openai.com/index/image-generation-api/
- Manus: https://manus.im/

**The Harness（IGハーネス / LINEハーネス・参照動画）**
- インスタ集客をAIに丸投げ（IGハーネス）: https://youtu.be/xzEanXQtlO0
- LINE Harness 導入の全手順: https://youtu.be/DiRuGaeq1sM

### 12-2. ファイル雛形

> ⚠️ **APIキー・トークンは絶対にコードやリポジトリに直書きしない**。以下はすべてプレースホルダです。実値は `.env`（gitignore必須）か OSのキーチェーン/環境変数で渡してください。

**`.env.example`**（実際の値は入れず、コピーして `.env` を作る）

```bash
# === Threads / Instagram (Meta) ===
META_APP_ID=your_app_id_here
META_APP_SECRET=your_app_secret_here
THREADS_USER_ID=your_threads_user_id
THREADS_LONG_LIVED_TOKEN=replace_me           # 60日有効・refreshで更新
IG_BUSINESS_ACCOUNT_ID=your_ig_business_id
IG_GRAPH_API_TOKEN=replace_me
META_WEBHOOK_VERIFY_TOKEN=choose_a_random_string

# === AI 素材ツール ===
HEYGEN_API_KEY=replace_me
OPENAI_API_KEY=replace_me                      # gpt-image-1 等
RUNWAY_API_KEY=replace_me

# === Cloudflare (Harness 自前運用時) ===
CLOUDFLARE_ACCOUNT_ID=replace_me
```

**`.gitignore`**（最低限）

```gitignore
.env
.env.*
!.env.example
credentials.*
*.token
node_modules/
```

**`AGENTS.md`（運用憲法・雛形）**

```markdown
# SNS運用エージェント運用ルール

## 役割
Threads / Instagram の投稿・返信・分析を補助する。最終公開判断は人間。

## 絶対ルール（HITL）
- 公開・課金・DM一斉送信の前は必ず人間の承認を取る
- 生成・下書き保存まではAI、公開は人間
- APIキー/トークンはコードに直書きしない（.env / 環境変数のみ）

## 禁止
- 自動フォロー / 自動いいね / 非公式スクレイピング（規約違反）
- フォロー必須の過度なインセンティブ設計（規約グレー）
- レート上限いっぱいの大量投稿・大量返信

## 品質
- 誇張表現（必ず/絶対/確実/神/ヤバい/衝撃 等）を使わない
- 出典の取れない数値・固有名詞を断定しない
```

**Claude Code `settings.json`（権限の考え方・雛形）**

```jsonc
{
  "permissions": {
    // 評価順は deny → ask → allow。投稿系は ask で必ず確認
    "ask": [
      "mcp__line-harness__broadcast",
      "mcp__line-harness__send_message"
    ],
    "deny": [
      "Bash(rm -rf*)",
      "Bash(curl*| bash)"
    ]
  }
}
```

**運用チェックリスト（導入前）**

```text
[ ] Instagram をプロアカウント（ビジネス/クリエイター）に切替済み
[ ] Meta開発者アカウント作成・アプリ作成・ユースケース選択済み
[ ] 必要トークン取得（Threads長期トークン / IG Graphトークン）
[ ] プライバシーポリシー / データ削除手順 / 利用規約 のURL3点を用意
[ ] .env を作成し .gitignore で除外（キーは直書きしない）
[ ] 「公開の手前で止める」権限設定 or フックを入れた
[ ] レート上限を把握（Threads 250/日・IG 100/日 ※要再確認）
[ ] 規約（自動化・エンゲージメント誘導）を最新で確認
```

---

## 13. 出典

**Meta 公式（developers.facebook.com）**
- Threads: /docs/threads, /threads/get-started, /threads/posts, /threads/reply-management, /threads/insights, /threads/overview
- Instagram: /docs/instagram-platform, /content-publishing, /webhooks, /instagram-api-with-instagram-login/messaging-api/
- 広告: /docs/marketing-api/, /docs/marketing-api/insights/, facebook.com/business/ads/meta-advantage-plus
- 規約: developers.facebook.com/terms/

**OpenAI / Anthropic / MCP 公式**
- Codex: developers.openai.com/codex/（/cli/, /mcp/, /app/automations, /concepts/sandboxing, /agent-approvals-security）
- Claude Code: code.claude.com/docs/en/（mcp, scheduled-tasks, skills, sub-agents, hooks, permissions）
- AGENTS.md: agents.md ／ MCP: modelcontextprotocol.io（/introduction, /docs/learn/architecture）

**AIツール公式**
- heygen.com（/pricing, /blog Avatar IV API）, pika.art（/pricing）, remotion.dev, runwayml.com（/pricing, /research）, higgsfield.ai, manus.im, openai.com/index/image-generation-api/

**The Harness（一次: 公開YouTube動画・野田修一氏）**
- IGハーネス: https://youtu.be/xzEanXQtlO0 （2026-05-30）
- LINEハーネス: https://youtu.be/DiRuGaeq1sM （2026-05-05）

**X（一次情報の温度感・⚠️ 伝聞）**
- 個人の運用報告（複数アカウント運用・品質ゲート・複数エージェント構成・Threads API審査の書類提出）。数値・固有名詞は本文で断定せず参考扱い。

---

## 14. 未確認・注意事項

本資料で**確証が取れなかった点・正したい点**を正直に列挙します。実運用前に各自で最終確認してください。

- ⚠️ **「GPT Image 2.0」は公式名として未確認**。確実なのは `gpt-image-1` / `gpt-image-1-mini`。`gpt-image-2` に触れる二次情報はあるがOpenAI公式の一次告知は未取得。
- ⚠️ **「Hyperframe」→ 正しくは HyperFrames（HeyGen製OSS）** と思われる。公式トップの直接確認は未達（複数二次情報で一致）。同名別製品が存在し得る。
- 🔶 **「Runway Gen-4」は前世代**。現行フラッグシップは Gen-4.5（公式トップで表示確認、リリース時期は二次情報）。
- ⚠️ **Higgsfield / Manus の価格は未確認**（公式ページが取得できず二次情報間で食い違い）。
- ⚠️ **Manus の Instagram 自動投稿**は公式機能として確認できず。分析・レポートは現実的、自動投稿は規約・BANリスクで非推奨。
- ⚠️ **Manus の帰属（Meta傘下か）は流動的**。本ガイドの判断材料にしていない。
- 🔶 **各種レート上限は流動的**: Threads 投稿250/返信1,000/削除100（24h）、Instagram 公開100/24h（過去25件の経緯あり）。最新値は公式で要再確認。
- 🔶 **DMの Human Agent タグ「最大7日」** はメッセージング製品ページ由来で、Instagram Login方式の本文では数値未確認（24時間ウィンドウは✅）。
- ⚠️ **Meta規約（自動化・偽エンゲージメント・スクレイピング禁止）の逐語条文は未取得**。禁止の方向性は確実だが、原文条項は各自で確認のこと。
- ⚠️ **フォローゲート（フォロー必須の特典配布）はエンゲージメント誘導ポリシーに触れ得るグレー領域**。最新規約を確認し、過度なインセンティブを避ける。
- 🔶 **The Harness（IG/LINEハーネス）の記述は提供者の公開動画が一次情報**で、第三者検証ではない。「0円」は Cloudflare/R2 無料枠（カード登録要）＋ツール無償の意味。無料枠超過時は課金され得る。
- 🔶 **Marketing API から Advantage+ をどこまで制御できるか**は未確認。本番利用には App Review・ビジネス認証が必要。

---

> このリポジトリは、河村風真（AI収益化ラボ）が解説動画の撮影前に使う**手元リサーチノート**を公開用に整えたものです。仕様・価格・規約は変わります。実行前に必ず公式の最新情報をご確認ください。
