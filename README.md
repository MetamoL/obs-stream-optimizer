[日本語](README.md) | [English](README.en.md)

# obs-stream-optimizer

OBS Studio を使う配信者向けに、**画質・エンコード・マイク＆ゲーム音声バランス・カクつき原因の切り分け・配信事故防止**までを、**AI が実測と対話で安全に診断・最適化**するためのエージェント用スキルです。

配信先（Twitch / YouTube / 同時配信）・GPU・回線・機材に合わせて設定を整えるだけでなく、**15〜30 秒のテスト録画の音声を実測（LUFS / ピーク / ノイズフロア）**して、あなたの声量や部屋に合う音量バランスまで追い込めます。

> **おすすめ実行環境**：**Google Antigravity（Gemini 4 Neon 対応プラン）**  
> Claude Code / Codex CLI / T3 Code など、ローカル PC 上でコマンド実行できる AI エージェントでも使えます。  
> ※ ブラウザの通常チャット（Web 版 Gemini / ChatGPT 等）では PC 内の OBS 設定やテスト録画を見られないため利用できません。

---

## 一番かんたんな使い方（URL を貼って一言だけ）

スキルのインストールすら不要です。ローカル PC を操作できる AI（Google Antigravity 等）を開いて、**下の 2 行をそのまま送るだけ**で始まります。

```text
https://github.com/MetamoL/obs-stream-optimizer
このリポジトリのスキルを読み込んで、私のOBS配信環境を診断・最適化してください。
```

気になる悩みだけ一言で伝えても動きます。

- `https://github.com/MetamoL/obs-stream-optimizer を読んで、Twitch配信向けに画質と録画・リプレイ設定を整えて`
- `https://github.com/MetamoL/obs-stream-optimizer を読んで、マイク音量とゲーム音量のバランスを直して`
- `https://github.com/MetamoL/obs-stream-optimizer を読んで、配信がカクつく・コマ落ちする原因を見て`
- `https://github.com/MetamoL/obs-stream-optimizer を読んで、Twitch VODトラック（BGM除外）とパニック時の無音シーンを作りたい`

※ お使いの AI エージェントが GitHub の公開ページを取得できる状態かつ、OBS が入っている PC 上で動いている必要があります。URL を直接読めない場合は、下の「常設スキルとして導入したい場合」の手順でローカルへ落としてから依頼してください。

> **安全に使うための設計（ストリームキー保護・復元データ）**  
> - **秘密情報は一切読まない・出力しない**：ストリームキー（`service.json`）、`basic.ini` 内の OAuth トークン、コメント／アラート用ブラウザソースの URL 等には触れず、許可した非機密項目だけをローカル抽出します。  
> - **Phase 1 は読み取り診断のみ**：勝手に OBS 設定を書き換えません。あなたが承認した番号だけ、**OBS 終了を確認し、クラウド同期外へ復元データを作成したうえで**適用します。  
> - AI ツール側の「コマンド自動実行（自動承認）」は OFF にして、内容を確認しながら進めるのがおすすめです。

---

## 何を診てくれるのか（3 領域）

| 領域 | 主なチェック・最適化内容 |
| :--- | :--- |
| **1. 映像・エンコード・録画分離** | 配信先（Twitch / YouTube / 同時配信）× GPU（NVENC / AV1 / AMD AMF / QSV）× 回線に合わせた解像度・ビットレート設計（936p60 / 1440p60 等）、Look-ahead やゲームキャプチャ FPS 制限の最適化、Hybrid MP4＋CQP/ICQ 録画＆リプレイバッファ分離 |
| **2. 音声チェーン・実測ミックス・VOD** | 使用機器の 48 kHz 整合、マイクフィルタ設計（EQ/HPF・必要時ノイズ抑制・エキスパンダー・コンプ・リミッター）、**15〜30 秒テスト録画の音声実測（統合 LUFS / トゥルーピーク dBTP / 無音ノイズフロア）による個別音量＆ゲーム音バランス調整**、サイドチェイン・ダッキング、マルチトラック＆Twitch VOD トラック（BGM 除外＋モニター回り込み防止）、カメラ内蔵マイク混入防止、アプリ別音声キャプチャ |
| **3. 遅延切り分け・回線・カメラ・安全設計** | OBS ログ・統計からの **描画遅延 vs エンコード遅延 vs ネットワーク欠落** の 3 層切り分け、OBS ネットワーク最適化・TCP ペーシング・動的ビットレート（適用条件確認含む）、カメラ解像度・露出・フリッカー対策（50Hz/60Hz）、ネスト音声シーン＋カットによるパニック時無音化設計（スタジオモード配慮） |

---

## 関連スキル

PC 本体（ディスプレイ・GPU ドライバ・Windows 設定・回線 Ping 切り分け・ゲーム内競技設定）までまとめて整えたい場合は、兄弟スキルと併用できます。

- **[MetamoL/windows-pc-optimizer](https://github.com/MetamoL/windows-pc-optimizer)** — Windows PC の総合診断・最適化スキル（普段使い＆競技ゲーム・回線切り分け対応）

---

## 常設スキルとして導入したい場合

繰り返し使いたい場合は、`npx skills` または手動コピーでエージェントのスキル置き場へ入れられます。

**CLI で導入（Antigravity / Claude Code / Codex 等・Node.js 22.20 以上）**
```bash
npx skills add MetamoL/obs-stream-optimizer
```
対話画面で対象エージェントとスキルを選択します（どのプロジェクトでも使う場合は `-g` を付与）。

**手動で置く場合**  
このリポジトリをクローンして、`skills/obs-stream-optimizer/` フォルダをお使いのエージェントのスキルディレクトリ（例：Antigravity なら `~/.gemini/config/skills/`、Claude Code なら `~/.claude/skills/`、Codex 等なら `~/.agents/skills/`）へコピーしてください。

---

## 構成

```text
obs-stream-optimizer/
├── README.md                                  # 日本語ガイド（本ファイル）
├── README.en.md                               # English Guide
├── LICENSE                                    # 利用許諾 / License Terms
├── .gitignore
├── .claude-plugin/plugin.json                 # Claude Code プラグイン定義
└── skills/obs-stream-optimizer/
    ├── SKILL.md                               # スキル本体（対話主導の進め方＋OBS 専用安全ガード）
    └── references/
        ├── video-encode.md                    # 配信先 × GPU × 回線・録画/リプレイ分離・ゲームキャプチャ
        ├── audio-mix.md                       # 48kHz・マイクチェーン・テスト録画実測ミックス・VOD
        ├── troubleshoot-safety.md             # 遅延3層切り分け・ネット最適化・カメラ・パニック無音化
        └── share-summary.md                   # 改善結果の匿名SNS共有メモ作成（希望時のみ）
```

> **AI エージェント向け案内（For AI Agents）**  
> このリポジトリの URL を渡されたら、まず [`skills/obs-stream-optimizer/SKILL.md`](skills/obs-stream-optimizer/SKILL.md) を読み、ユーザーの依頼内容に該当する [`skills/obs-stream-optimizer/references/`](skills/obs-stream-optimizer/references/) 配下の参照ファイルだけを開いて進めてください。

---

## 免責・ライセンス

- 本スキルの利用および設定変更は自己責任で行ってください。Phase 2 で変更を行う前に作成されるバックアップと復元手順を必ず確認してください。
- ライセンスの詳細は [`LICENSE`](LICENSE) をご覧ください（個人・業務利用およびリンク共有は無償で自由、本コンテンツの再配布・転載・販売は禁止）。
