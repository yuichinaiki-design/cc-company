# 出典と注記

このスキルは、依頼元の Notion 記事と、そのテーマに関係する公開ドキュメント・事例から組み立てている。
UI の文言、モデル ID、接続手順は変わるので、合わないときはここから当たり直す。

## いつ、何を読んだか

| 日付 | 何をしたか |
|---|---|
| **2026-09-16** | スキル初版。作成環境から Notion 本文は取得できず、Higgsfield 公式 skills / CLI と公開事例集を一次情報にした |
| **2026-12-30** | Notion 本文を取得して突き合わせた。あわせて ChatGPT / Higgsfield の現行公開ドキュメントを読み直し、古くなった手順を直した |

## 元になった Notion ページ

- Igor Kosovskiy（ikosovskiy）「How to Build Interactive 3D Websites with ChatGPT + Higgsfield」
  `https://app.notion.com/p/ikosovskiy/How-to-Build-Interactive-3D-Websites-with-ChatGPT-Higgsfield-3d7ea5a9abdd8142b3aec45c8f38c50e`
  （同じ本文は `https://www.notion.so/ikosovskiy/How-to-Build-Interactive-3D-Websites-with-ChatGPT-Higgsfield-3d7ea5a9abdd8142b3aec45c8f38c50e` からも辿れる）

**2026-12-30 に本文を読んだ。** 著者が書いている手順は次のとおり。

1. Higgsfield アカウントを作る
2. プラグインリンクから Higgsfield を ChatGPT に接続する（アカウント作成またはログイン、ChatGPT へのログイン、接続の許可）
3. ChatGPT の **Work** を開き、Plugins から Higgsfield を選び、サイトの詳細プロンプトを貼る
4. 製品写真、パックショット、ブランド素材、ムードボード、または文章のアイデアから始める。参照が強いほど、場面が変わっても同じ製品に見えやすい
5. いきなり生成せず、先に ChatGPT とコンセプト・セクション・操作・映像のつなぎを決め、**1 本の制作プロンプト**にする
6. マスタープロンプトで、Higgsfield にシネマティックな素材と動画を作らせ、その素材の上に動くサイトを組む。製品の見た目は全編で揃える
7. 例: ランプ（スクロールで昼→夕→夜、カーソルで少し回転、夜に点灯）
8. 例: スニーカー（1 足・3 つの世界。色を切り替えると映像で環境が変わる。ドラッグまたはカーソルで回して見る）
9. 同じ Work の会話で、見た目のフィードバックを重ねる

著者が最後に置いている式は次のとおり。

> Product / reference → develop the concept with ChatGPT → create the final detailed prompt → ChatGPT Work → Higgsfield plugin → generate visuals → build the site → iterate.

記事が扱っているのは、製品を主役にしたシネマティックなサイト（スクロール、映像のつなぎ、3D 風の回転）である。
GLB の作り方、Three.js の実装、分解ビュー、CLI、公開先の細かい手順は記事に書かれていない。そこは下の公式ドキュメントと公開事例で補っている。
記事のマスタープロンプトと 2 つの作例は `prompts.md` に原文で置いた。

記事中の「PLUGIN LINK」「SIGN UP」はリンク用の見出しで、取得した本文には URL 文字列が残っていなかった。接続手順は Higgsfield の現行ヘルプに合わせている。

## 一次情報（本文を直接読んだもの）

2026-12-30 に読み直したものには、その日付を付けた。日付が無い行は 2026-09-16 時点の記録で、今回は再読していない。

| 出典 | 使った箇所 |
|---|---|
| 上記 Notion 記事（2026-12-30） | 著者の手順、マスタープロンプト、ランプとスニーカーの作例、同じ会話での直し方 |
| Higgsfield 公式 skills `github.com/higgsfield-ai/skills` README（**v0.14.0**、2026-12-30） | インストール、`/higgsfield:higgsfield-generate` と `/higgsfield:higgsfield-websites`、画像の既定候補（skills 側は GPT Image 2.6）、`multi_image_to_3d`、website / app / game の 3 タイプ |
| 同リポジトリ `higgsfield-websites/SKILL.md` と `references/website-flow.md`（2026-12-30） | `--type`、`--subdomain` は 4 文字より長くする、deploy は即公開でプレビュー段階は無い、カバーと `app-meta.json`、scroll-scrub の約 15 秒 1 ショット。`higgsfield-game-generation` は無く、ゲームは websites 側 |
| Higgsfield 公式 CLI `github.com/higgsfield-ai/cli` README と `MODELS.md`（2026-12-30） | インストール（curl / Homebrew / npm）、`higgsfield website create` は `--type` と `--category` が必須、3D の 5 モデルとフラグ、`gpt_image_2_5`、Nano Banana 2 の ID は `nano_banana_flash`（`nano_banana_2` は Nano Banana Pro） |
| Higgsfield ヘルプ「How do I connect Higgsfield to Claude, ChatGPT, or another AI agent?」（更新 2026-12-26、2026-12-30 閲覧） | ChatGPT は `chatgpt.com/plugins` から追加し `@Higgsfield` で呼ぶ。API キー不要。**ChatGPT からもサイト・Web アプリ・ブラウザゲームを作って公開できる**。CLI の導入例は `npm i -g @higgsfield/cli` |
| Higgsfield ヘルプ「How do I access Higgsfield via CLI?」（更新 2026-12-26） | `npx skills add higgsfield-ai/skills` が CLI も入れる、という現行の案内。Claude Code での呼び出し例は `/higgsfield:higgsfield-generate` |
| OpenAI Help「Creating and using ChatGPT Sites」（2026-12-30） | Web とデスクトップの両方で作れる。プロンプトに website を入れるか `@Sites`。デプロイで URL が出る。新規は既定で非公開。個人アカウントの既定 URL はユーザー名ではなくランダムな識別子。公開アドレスの例として `chatgpt.site` が出てくる |
| OpenAI Help「Bringing Chat and Work together in ChatGPT」「Choosing a model in ChatGPT」（2026-12-30） | Chat と Work のタブ統合が進んでいる。サイト作成などの Work の道具は、推論を Medium 以上にしたときに使える。画面に残っていれば Work タブを開く |
| `github.com/magiccreator-ai/awesome-gpt-6-astra` README（2026-09-16、171 事例） | `case-studies.md` の各事例と公開先。2026-12-30 には再読していない |
| `github.com/BeatAPI/awesome-3d-prompts` README（2026-09-16） | Higgsfield 公式の 9 ステップ・プロンプト原文、Xen Studios の事例。2026-12-30 には再読していない |

## 2026-09-16 時点の二次情報（検索結果の要約。今回は本文を読み直していない）

初版で使ったもので、現行ヘルプと食い違う箇所は本文側を直した。

| 出典 | 当時使った箇所 |
|---|---|
| Higgsfield ブログ「How to Build a Website with AI in 2026」「Higgsfield Plugin for ChatGPT」など | デスクトップアプリからのプラグイン追加、Supercomputer、3D |
| Higgsfield ヘルプの旧記載「Website Builder Skill」 | **当時は Website Builder が ChatGPT では使えない、と読めた。** 2026-12-26 更新の接続ヘルプは、ChatGPT からもサイトを作って公開できる、と書いている |
| Aria「Build a Fully Interactive 3D Model Inside ChatGPT」 | Work で Astra を選び、ツールメニューで Higgsfield を ON にする、という当時の手順 |
| OpenAI / ChatGPT Learn「Sites」、DataCamp の GPT-6 Astra 解説 | Sites の概要。Plus では Astra が Work と Codex にだけ出る、という当時の記載 |
| scriptable.com「How Higgsfield Does 3D」 | 3D 生成が GLB を返すこと |
| atoms.dev「GPT-6 Astra Early Cases」ほか | 出力の形と置き場所を名指しし、公開前にプレビューを求める、というプロンプトの型 |

## 2026-12-30 時点で確認しきれなかったこと

- ChatGPT の画面を実際に操作してはいない。モデル名の見え方はアカウントとロールアウトで違う
- `MODELS.md`（2026-12-30）に `seedance_2_5` と `gpt_image_2_6` は載っていなかった。CLI README と skills README は Seedance 2.5 に触れている。実行前に `higgsfield model list` で確かめる
- Supercomputer の公開 URL が今も `higgsfield.app` かは、2026-12-30 には公式ページを開き直していない。2026-09-16 時点の二次情報のまま
- Notion 記事の画像（Work タブ、Plugins の画面）は読んでいない
- ChatGPT Sites の slug に使える文字の公式な制約は、ヘルプ本文では確認できなかった

## スキル内で「こちらの判断」として書いたもの

- ポリゴン数・GLB サイズ・テクスチャ解像度の目安（Web 制作の一般的な経験則。Higgsfield の規定ではない）
- Three.js のコード（`interactions.md`）と `<model-viewer>` / gltf-transform の使い方（各ライブラリの公開 API に基づく）
- QA チェックリストと「主役の操作は 1 つ」などの設計方針
- 体験パターン A〜E の分け方（Notion 記事の作例と、公開事例を整理したもの）
