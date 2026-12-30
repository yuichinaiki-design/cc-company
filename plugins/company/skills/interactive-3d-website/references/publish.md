# 公開経路（ChatGPT Sites / Higgsfield website CLI / 自前ホスティング）

公開の前に必ず: **プレビューを見る → SKILL.md Step 4 の QA → OG（タイトル・説明・カバー）を入れる**。順番を守るのは、
公開 URL が一度 SNS に流れると、空のカードやエラー画面がキャッシュされて戻せないことがあるから。

| 経路 | 向く場面 | 得られる URL | 更新の仕方 |
|---|---|---|---|
| ChatGPT Sites | ChatGPT で作った流れのまま出す | デプロイ時に出る URL。公式ヘルプはアドレス例として `chatgpt.site` に触れている。個人アカウントの既定 URL はユーザー名ではなくランダムな識別子 | 会話で頼む。プロンプトに website を入れるか `@Sites` |
| Higgsfield website（CLI） | Claude Code / Cursor で作業。DB・ストレージ・独自サブドメインが要る | Higgsfield 側のサブドメイン（`--subdomain` で指定） | `git push` → `higgsfield website deploy` |
| 自前ホスティング | 既存サイトに組み込む、独自ドメイン、CI | 任意 | 通常のデプロイ |

---

## 1. ChatGPT Sites

Sites は、ChatGPT の中で **Web サイトや軽いアプリを作り、プレビューし、公開し、共有する**仕組み。Web とデスクトップアプリの両方で使える。Plus / Pro と、Business / Enterprise で使える。Enterprise では公開が既定でオフのことがある。

手順（OpenAI Help「Creating and using ChatGPT Sites」、2026-12-30）:

1. プロンプトに **website** を入れるか、**@Sites** と書く。ビルドできたらプレビューを見て Step 4 の QA をする
2. 直しを頼む（`prompts.md` §3）。デプロイすると URL が出る。**新しい Site は既定で非公開**。共有する相手は Share で選ぶ
3. 公開前に版を残したいときは、デプロイせずに版を保存するよう頼む。デプロイした URL は本番になる
4. 共有前に OG を確認: 「タイトル・説明・cover.jpg を OG に設定して、リンクプレビューの見え方を見せて」

注意:

- GLB や動画はサイトと一緒にホストされる。**重いファイルほど読み込みが遅い**ので、`3d-assets.md` §4 の軽量化を公開前に済ませる
- 個人アカウントの既定 URL は、ユーザー名ではなくランダムな識別子になる。プロフィールを公開したりユーザー名を変えたりすると、URL にユーザー名が入ることがある
- 2026-09 の公開事例には `moonlit-forge-studio.op7418.chatgpt.site` のような URL がある。今の既定が同じ形とは限らない
- slug に使える文字の公式な制約は、2026-12-30 のヘルプ本文では確認できなかった。短い英小文字・数字・ハイフンにしておく
- 独自ドメインや DB が要るなら、次の Higgsfield website か自前ホスティングへ

---

## 2. Higgsfield website（CLI）

Higgsfield の `higgsfield website …` は **React 19 + TanStack Start（SSR）を 1 つの Cloudflare Worker として**デプロイする。D1（DB）/ R2（ストレージ）/ KV / Durable Objects / Containers が使える。
公式 skills の `higgsfield-websites`（`/higgsfield:higgsfield-websites`）がこの流れを一式面倒を見る。

```bash
# 1. 作る（--type と --category は必須。3D ビューアのように訪問者が生成しないサイトは website）
#    --category は `higgsfield website categories` の一覧から近いものを選ぶ。迷えば other
#    --subdomain は必ず付ける（省略するとランダムな slug になる）
higgsfield website create --type website --category other --subdomain earbuds-showroom
#    → website_id が返る

# 2. リポジトリへのアクセスを得て、ローカルで編集（コードは app/ 配下。bun/ビルドは app/ で実行）
higgsfield website repo-access <website_id>
git clone <返ってきたリポジトリURL> && cd <repo>/app

# 3. 編集して push（Three.js はクライアント側だけで動かす。SSR 中に window を触らない）

# 4. デプロイ（変更のたびに実行。デプロイ＝即ライブ公開。プレビュー段階は無い）
higgsfield website deploy <website_id>

# 5. URL と状態
higgsfield website status <website_id>

# 6. （任意）Higgsfield のコミュニティフィードに掲載。deploy とは別で、最後に deploy した内容が載る
higgsfield website publish <website_id>
```

ルール（公式 skill から）:

- `--subdomain` は **4 文字より長く**、小文字・数字・単一ハイフンのみ。`api` / `www` / `app` などは予約済み
- `--type website` は「Higgsfield 連携なし・実行時の AI 生成なし」のサイト。**ビルド時に Higgsfield で素材を作って同梱するのは問題ない**（訪問者から見えない）。訪問者に画像・動画を生成させる機能を付けるなら `--type app`
- **カバーとメタデータはビルドの一部**。`app/src/app-meta.json` に `og_title` / `og_description` / `favicon_url` / `og_image_url` を入れる。空のまま publish すると空のカードになる
- `deploy` は **即ライブ**。壊れた状態を push しない。ローカルで動かしてから
- サブドメインの変更は `higgsfield website rename <website_id> --subdomain <new>`

この CLI 経路は Claude Code / Cursor 向け。2026-12-26 更新の Higgsfield ヘルプは、ChatGPT からもサイトを作って公開できると書いている。ChatGPT で作った Three.js のコードを、この CLI 経路へ移植して公開することもできる。

---

## 3. 自前ホスティング

3D ビューアの本体は **静的ファイル**（HTML / JS / GLB / 画像）。どこにでも置ける。

- **Cloudflare Pages / Workers**: 事例の Orbital Core Showcase は Blender → GLB → Three.js → Cloudflare Workers で公開
- **Vercel**: 事例の Model X Studio、Exploded Male Anatomy は Vercel
- **GitHub Pages**: リポジトリの `docs/` か `gh-pages` に置くだけ。無料で十分速い

置くときの注意:

- **GLB の MIME**: `model/gltf-binary`。多くのホストは自動で付くが、独自サーバーなら設定する
- **キャッシュ**: GLB はファイル名にハッシュを付けて長期キャッシュ（`model.a1b2c3.glb`）。差し替えたら名前も変える
- **別オリジンに置く GLB** は CORS ヘッダー（`Access-Control-Allow-Origin`）が要る。同じオリジンに置くのが簡単
- **サイズ上限**: ホストごとに 1 ファイルの上限がある（数十 MB のことが多い）。`3d-assets.md` §4 の軽量化を先に
- **Draco デコーダ**: CDN 参照でよいが、社内ネットワークなど CDN が塞がれる環境なら同梱する

Astra に頼むときの一言: 「`dist/` に静的ファイルとして書き出して。GLB は `public/models/` に。ハッシュ付きファイル名で」。

---

## 4. 公開後

- 公開 URL と日付を **ビルドシートの「公開 URL / 変更履歴」** に書く
- 修正は小さく、1 件ずつ。直したら QA の該当項目だけ再確認して再公開
- 3D モデルを差し替えるときは、**メッシュ名が変わっていないか**を先に見る（分解ビューの説明表が外れる）
