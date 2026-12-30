# 環境別セットアップ

3 つの環境のどれでも、SKILL.md の Step 1〜6 は同じ。違うのは「誰が Higgsfield を呼ぶか」と「サイトをどこで組んで公開するか」だけ。
手順の根拠と確認日は `sources.md`。画面の文言は変わるので、迷ったら公式ヘルプを開き直す。

| 環境 | Higgsfield の呼び方 | サイトを組むのは | 公開先 | 向く人 |
|---|---|---|---|---|
| (a) ChatGPT + Higgsfield プラグイン | 会話中に Astra がプラグインを呼ぶ | ChatGPT の Astra（2026-12-30 時点の案内では GPT-6.3 Astra。見当たらなければ GPT-6.2 Astra や GPT-6 Astra） | ChatGPT Sites。Higgsfield 側でサイトを組むことも、2026-12-26 更新のヘルプでは ChatGPT からできるとされている | コードを書かずに URL を出したい |
| (b) Higgsfield Supercomputer | 標準搭載（プラグイン不要） | Supercomputer のエージェント | Higgsfield のライブ URL（`higgsfield.app`。2026-09-16 時点の記載） | Higgsfield 側で完結させたい |
| (c) Claude Code / Cursor + Higgsfield CLI・skills | `higgsfield` CLI | Claude / Cursor が Three.js を書く | `higgsfield website deploy` または自前ホスティング | 既存リポジトリに組み込む、CI で回す、細かく制御したい |

---

## (a) ChatGPT + Higgsfield プラグイン

Notion 記事（2026-12-30 に本文を確認）の流れは、Higgsfield を ChatGPT に接続し、Work で Higgsfield を選び、詳細プロンプトを貼る、というもの。接続の細部は 2026-12-26 更新の Higgsfield ヘルプに合わせる。

1. ChatGPT にサインインする。Sites の公式ヘルプは、Web とデスクトップアプリの両方でサイトを作れる、と書いている。
2. `https://chatgpt.com/plugins` を開き、**Higgsfield** を検索して **Add**。Higgsfield アカウントでサインインし、求められた権限を許可する。
   `https://higgsfield.ai/mcp` から「Add Higgsfield to ChatGPT」でも同じ。API キーは要らない。有効な Higgsfield の契約が要る。
3. 新しいチャットを開く。Chat と Work のタブが分かれていれば **Work** を開く。統合済みなら、メッセージ欄のモデル名から Astra を選び、推論を **Medium 以上**にする。サイト作成などの Work の道具は、そのときに使える、と OpenAI のヘルプにある。
   2026-12-30 時点のモデル案内では、既定のスライダーに GPT-6.3 Astra が出る。見当たらなければ GPT-6.2 Astra または GPT-6 Astra を探す。
4. 会話で **@Higgsfield** と書くか、プラグインがオンになっているかを確かめる。権限を拒否していたら、ChatGPT の設定でプラグインを入れ直す。
5. 疎通確認。次の 1 行を送って画像が返ればつながっている。

   > @Higgsfield で、白背景に置いたワイヤレスイヤホンの正面図を 1 枚作って。

**公開の分担**: このスキルの既定は、素材を Higgsfield で作り、サイトの組み立てと公開を ChatGPT Sites で行うこと。
2026-12-26 更新の Higgsfield ヘルプは、ChatGPT からもウェブサイト・Web アプリ・ブラウザゲームを作って公開できる、と書いている。Sites を使わない場合は、その経路をユーザーに選んでもらう。2026-08 の Higgsfield ブログには「Website Building は ChatGPT では使えない」とあったが、12 月のヘルプの方が新しい。

---

## (b) Higgsfield Supercomputer

- `higgsfield.ai` の **Supercomputer** を開く。別アプリもプラグインも不要で、画像・動画・3D の生成と、サイトの構築・公開が同じ場所でできる、というのが 2026-09-16 時点の案内。
- 「build a landing page for a fitness studio」のように説明すると、エージェントが計画・構築し、ライブ URL が返る。
- 3D モデルもここで頼める。結果は GLB。
- 「素材もサイトも Higgsfield で」進めたいときの経路。

---

## (c) Claude Code / Cursor + Higgsfield CLI・skills

### CLI

2026-12-26 更新のヘルプは、コーディングエージェント向けに次の入れ方を案内している。

```bash
npm i -g @higgsfield/cli
higgsfield auth login        # ブラウザでサインイン（対話式）
npx skills add higgsfield-ai/skills
higgsfield account status    # Session expired / Not authenticated なら login からやり直す
```

CLI リポジトリの README には、macOS / Linux 向けの次の入れ方もある。

```bash
curl -fsSL https://raw.githubusercontent.com/higgsfield-ai/cli/main/install.sh | sh
# または
brew install higgsfield-ai/tap/higgsfield
```

### 公式 skills（Higgsfield が配布している Markdown スキル）

```bash
npx skills add higgsfield-ai/skills
```

Claude Code の中からなら:

```
/plugin marketplace add higgsfield-ai/skills
/plugin install higgsfield@higgsfield
```

このワークフローで使うのは主に 2 つ（skills v0.14.0、2026-12-30）。

| スキル | 呼び出し | 使う場面 |
|---|---|---|
| `higgsfield-generate` | `/higgsfield:higgsfield-generate` | 画像・動画・3D（GLB）・音声の生成。`multi_image_to_3d` などを叩く |
| `higgsfield-websites` | `/higgsfield:higgsfield-websites` | サイトの作成・編集・デプロイ（`higgsfield website …`）。React 19 + TanStack Start、Cloudflare Worker。ゲームもこのスキルの `--type game` |

`higgsfield-game-generation` というスキルは、2026-12-30 時点の skills リポジトリには無い。

### MCP で直接つなぐ

Claude や ChatGPT に Higgsfield をつなぐ手順は、Higgsfield ヘルプ
「How do I connect Higgsfield to Claude, ChatGPT, or another AI agent?」
（`https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent`）にある。
CLI を入れたくない環境ではこちら。

---

## つながらないときの確認順

1. サインインは有効か（`higgsfield account status` / プラグインの認可をやり直す）
2. ChatGPT なら、Astra を選び、サイトを組める推論レベル（Medium 以上）になっているか。タブが分かれていれば Work を開いているか
3. 会話で Higgsfield が呼べるか（`@Higgsfield`、またはプラグインがオンか）
4. Higgsfield のクレジット残があるか（3D と動画は消費が大きい）
5. それでもだめなら、環境を (b) Supercomputer に切り替えて素材だけ先に作る。素材は環境をまたいで使える（GLB は単なるファイル）。
