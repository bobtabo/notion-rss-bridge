<p align="center">
<a href="https://workers.cloudflare.com/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/cloudflareworkers/cloudflareworkers-original.svg" height="72" alt="Cloudflare Workers"></a>
&nbsp;&nbsp;
<a href="https://www.typescriptlang.org/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" height="72" alt="TypeScript"></a>
&nbsp;&nbsp;
<a href="https://developers.notion.com/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/notion/notion-original.svg" height="72" alt="Notion"></a>
</p>

<p align="center">
<a href="https://developers.cloudflare.com/workers/wrangler/"><img src="https://img.shields.io/badge/Wrangler-4.173.1-F38020?logo=cloudflareworkers&logoColor=white" alt="Wrangler 4.173.1"></a>
<a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-7.0.2-3178C6?logo=typescript&logoColor=white" alt="TypeScript 7.0.2"></a>
<a href="https://github.com/makenotion/notion-sdk-js"><img src="https://img.shields.io/badge/Notion%20SDK-2.3.0-000000?logo=notion&logoColor=white" alt="Notion SDK 2.3.0"></a>
</p>

# Notion RSS Bridge 🚀

Notionの特定ページ（開発ログなど）のブロック構造をパースし、Cloudflare Workers経由でRSS 2.0フィード（XML）として自動配信するためのブリッジスクリプトです。<br/>
LAPRASなどの外部プロフィールへの自動連携に最適です ✨

## 🛠 概要

* **Runtime**: Cloudflare Workers ⚡
* **Library**: `@notionhq/client` 📦
* **Output**: RSS 2.0 (XML) 📡

## ⚙️ セットアップ手順

1. **Notionインテグレーションの作成** 🔑
   1. Notionのインテグレーション設定からアクセストークン（シークレット）を取得する。
   2. 対象のNotionページの右上「…」メニュー ＞「接続」から、作成したインテグレーションを許可する。
   3. 対象のNotionページの右上「共有」＞「Webで公開」から、ページを公開する。<br/>
      ⚠️ **ページの公開が前提です。** RSSのリンクには公開ページのURL（`https://xxx.notion.site/...`）が使われます。公開していない場合はNotion内のページURLになり、権限のないユーザー（LAPRASの閲覧者など）はリンク先を開けません。

2. **Cloudflare Workersの設定** 🔐
   1. Cloudflareの **Account Home** の左メニューから **Build > Compute > Workers & Pages > notion-rss-bridge** を開く
   2. **Settings** タブを開く
   3. **Runtime variables and secrets** の **Add variable** ボタンから、以下のシークレット・環境変数を登録する

| Type | Name | Value |
| :--- | :--- | :--- |
| Secret | `NOTION_API_KEY` | Notionのアクセストークン |
| Secret | `NOTION_PAGE_ID` | 読み込みたいNotionページのID<br/>（※ `AI-XXXX` のようなプレフィックスが含まれる場合は、`XXXX` の32桁のUUID部分のみ） |
| Secret | `FEED_TITLE_FALLBACK` | （任意）ページタイトルが取得できなかったときのフィード名<br/>（※ 未設定の場合は `Notion RSS Feed`） |

> ⚠️ **すべて Secret で登録してください。** Text で登録した変数は、デプロイのたびに `wrangler.toml` の内容で上書きされて消えます。<br/>
> 登録時は **Secret** のチェックを ON にし、最後に **Deploy** を押して確定してください。

3. **デプロイ** 🚀<br/>
   GitHubリポジトリにプッシュすることで、Cloudflare Workers側で自動的にビルド・デプロイされます。
