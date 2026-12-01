# S.T.A.L.K.E.R.: New Project Demo 日本語化Mod

**S.T.A.L.K.E.R.: New Project** 公開デモ版（Demo）の非公式日本語化Modです。

## 対応バージョン

- [S.T.A.L.K.E.R.: New Project Demo（ModDB公開版）](https://www.moddb.com/mods/stalker-new-project/downloads/new-project-demo)

## 導入方法

1. ゲーム本体のインストールフォルダ（`bin/` や `appdata/` などがある階層）を開きます。
2. 本Modの `gamedata` フォルダを、ゲーム本体があるフォルダへそのままコピーしてください。
3. ゲームを起動すると、自動的に日本語設定で立ち上がります。

### アンインストール方法

- ゲーム本体フォルダ直下に配置した本Modの `gamedata` フォルダを削除してください。

## 収録内容

- ロシア語原文を基にした日本語テキスト（翻訳作業にはAIを使用し、人間による確認・修正および実機での動作確認を行っています）
- 日本語表示用のビットマップフォント一式
- タイトル画面の日本語メニューボタン画像
- 日本語環境向けの起動時言語切り替えおよび表示補正スクリプト（`gamedata/scripts/new_project_jpn.script`）

## 既知の仕様・表示上の制約

ゲームエンジンのマルチバイト文字（UTF-8）描画仕様により、以下の表示上の制約があります。

- **対象物に追従する操作ヒントの折り返し**: ストーカーやアイテムなど対象物に追従して表示される操作ヒント（「所持品を調べる」「引きずる」など）が、縦に1文字ずつ折り返されて表示される
- **句読点・記号の後ろのスペース**: 「、」「。」「…」「！」「？」などの記号の後ろに広めの空白が入る

## ライセンスと権利表記

### フォントの出典・ライセンス

同梱している日本語フォントファイル（`gamedata/textures/ui/fonts/`）は、以下のフリーフォントをBMFontで変換したものです。各フォントファイルには、それぞれの元フォントのライセンスが適用されます（本Mod独自のライセンスによって上書きされません）。詳細は [licenses/FONT-NOTICES.txt](licenses/FONT-NOTICES.txt) を参照してください。

- **見出し用フォント（**`graffiti19`**〜**`graffiti50`**、22組）**: **鉄瓶ゴシック（07TetsubinGothic）** — [Apache License 2.0](licenses/TetsubinGothic-Apache-2.0.txt)（配布元ReadMe: [TetsubinGothic-ReadMe.txt](licenses/TetsubinGothic-ReadMe.txt)）
- **本文用フォント（**`arial14`**・**`arial21`**・**`letterica16`**〜**`letterica25`**、18組）**: **IBM Plex Sans JP Text** — [SIL Open Font License 1.1](licenses/IBM-Plex-Sans-JP-OFL.txt)
  - タイトル画面のボタン画像（`gamedata/textures/ui/main_menu/*_a_jpn.dds`）の制作にも IBM Plex Sans JP を使用しています。

### 権利表記・免責

- 本Modは個人による非公式日本語化Modです。
- **S.T.A.L.K.E.R.: New Project** の権利はその開発チームに、**S.T.A.L.K.E.R.** シリーズの権利は **GSC Game World** に帰属します。
