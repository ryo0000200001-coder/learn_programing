---
title: Cloudflare のサービスの全体像 ― Workers・D1・R2・KV
level: 4
minutes: 20
concepts: [backend, deploy, database, performance]
summary: AI がよく提案する Cloudflare の部品（Workers・D1・R2・KV など）が、それぞれ何の役で、どう組み合わせるか。R2 と KV のコードは実際に動かして確認。
---
## このレッスンのゴール

- Workers・D1・R2・KV が何をするものか、ひとことで説明できる
- 「このデータはどこに置くべきか」を選べる
- AI が書いた `wrangler.jsonc` を読んで、どの部品を使っているか分かる

次のレッスン「Cloudflare Workers と D1」で、Workers と D1 をくわしく動かします。このレッスンはその前の **地図** です。

## Cloudflare とは

Cloudflare（クラウドフレア）は、世界中にサーバーを置いて、Web サイトを速く・安全に届ける会社です。
もともとはサイトの前に立って「速く配る」「攻撃を防ぐ」役でしたが、今は **プログラムを動かす・データを保存する** サービスも出していて、それらを組み合わせるとバックエンドを丸ごと作れます。

AI に「安く・サーバーの管理なしでアプリを公開したい」と相談すると、よく提案される選択肢の 1 つです。

## 主な部品

| 名前 | 役割 | たとえ | 似ているもの |
|---|---|---|---|
| **Workers** | プログラム（API など）を動かす | 厨房 | AWS Lambda、Vercel Functions |
| **D1** | **SQL のデータベース**（中身は SQLite） | 帳簿 | PostgreSQL、Firestore |
| **R2** | **ファイル置き場**（画像・動画・PDF） | 倉庫 | AWS S3、Firebase Storage |
| **KV** | **名前と値** の組を、世界中から速く読める置き場 | 掲示板 | Redis（キャッシュ用途） |
| **Durable Objects** | 1 つの「部屋」ごとに状態を持つ小さなサーバー | 会議室 | チャットやリアルタイム同期の仕組み |
| **Queues** | 裏の仕事を順番に並べるキュー | 整理券 | ジョブキュー（レッスン 13） |
| **Cron Triggers** | Worker を決まった時刻に動かす | 目覚まし時計 | GitHub Actions の schedule |
| **Pages / 静的アセット** | HTML・CSS・JS をそのまま配信する | 掲示板に貼るポスター | GitHub Pages |

名前の由来：**R2** は Amazon の有名なファイル置き場 **S3** をもじったものです（R は S の 1 つ前、2 は 3 の 1 つ前）。

## どれに何を置く？

```text
利用者
  │
  ▼
Workers（API）
  ├─▶ D1：表の形のデータ（ユーザー・商品・注文）
  ├─▶ R2：大きなファイル（商品の写真・PDF）
  └─▶ KV：何度も読む・あまり変わらない値（設定・ランキングのキャッシュ）
```

| 置きたいもの | 置き場所 | 理由 |
|---|---|---|
| 注文・ユーザー・在庫（検索・集計・つながりがある） | **D1** | SQL で探したり、足し算したりできる |
| 写真・動画・PDF | **R2** | 大きなファイル向け。データベースには入れない |
| 「今日のランキング」のような、計算済みの結果 | **KV** | 読むのがとても速い。期限を付けて置いておける |
| チャットの部屋・共同編集の状態 | **Durable Objects** | 同じ部屋への書き込みを 1 か所でさばける |

popup2027 は、写真を **データベースの中に文字として** 入れていたので、1MB の上限に合わせて縮小する必要がありました（popup2027 シリーズ 8 ページ目）。Cloudflare で作り直すなら、**写真は R2、タスクなどは D1** に分けるのが自然です。

## 全部「バインディング」でつなぐ

どの部品も、`wrangler.jsonc` に書いておくと、Worker の中で `env.名前` として使えるようになります（次のレッスンで D1 をくわしく）。

```jsonc
{
  "name": "shop-api",
  "main": "src/index.js",
  "compatibility_date": "2026-11-01",
  "d1_databases": [
    { "binding": "DB", "database_name": "shop-db", "database_id": "..." }
  ],
  "r2_buckets": [
    { "binding": "PHOTOS", "bucket_name": "shop-photos" }
  ],
  "kv_namespaces": [
    { "binding": "CACHE", "id": "..." }
  ]
}
```

| 設定のキー | 部品 | コードでの名前 |
|---|---|---|
| `d1_databases` | D1 | `env.DB` |
| `r2_buckets` | R2 | `env.PHOTOS` |
| `kv_namespaces` | KV | `env.CACHE` |

**AI が書いた Cloudflare のプロジェクトを読むときは、まず `wrangler.jsonc`（または `wrangler.toml`）を見る** と、どの部品を使っているかが一目で分かります。

## R2 を使うコード

写真を置いて、取り出す Worker です（ローカルの練習環境で実際に動かして確認しました）。

```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const key = url.pathname.slice("/photos/".length);   // "/photos/item-1.jpg" → "item-1.jpg"

    // 写真を置く
    if (url.pathname.startsWith("/photos/") && request.method === "PUT") {
      await env.PHOTOS.put(key, request.body, {
        httpMetadata: { contentType: request.headers.get("content-type") ?? "application/octet-stream" },
      });
      return Response.json({ saved: key }, { status: 201 });
    }

    // 写真を取り出す
    if (url.pathname.startsWith("/photos/") && request.method === "GET") {
      const obj = await env.PHOTOS.get(key);
      if (obj === null) return new Response("見つかりません", { status: 404 });
      return new Response(obj.body, { headers: { "content-type": obj.httpMetadata.contentType } });
    }

    return new Response("Not Found", { status: 404 });
  },
};
```

| 書き方 | 意味 |
|---|---|
| `env.PHOTOS.put(名前, 中身, ...)` | R2 にファイルを置く（同じ名前なら上書き） |
| `env.PHOTOS.get(名前)` | 取り出す。無ければ `null` |
| `httpMetadata.contentType` | 「これは JPEG 画像です」という種類の情報も一緒に保存する |
| `obj.body` | ファイルの中身。そのままレスポンスとして返せる |

試した結果：

```text
PUT /photos/item-1.jpg  → 201 {"saved":"item-1.jpg"}
GET /photos/item-1.jpg  → 200 Content-Type: image/jpeg（置いた中身がそのまま返る）
GET /photos/none.jpg    → 404
```

R2 の中では、ファイルは「**名前（キー）→ 中身**」の組で置かれます。フォルダのように見える `items/2026/photo.jpg` も、実は 1 つの長い名前です。

## KV を使うコード

重い計算の結果を、60 秒だけとっておく（キャッシュする）例です。

```javascript
if (url.pathname === "/ranking") {
  const cached = await env.CACHE.get("ranking", "json");
  if (cached) return Response.json({ ...cached, from: "cache" });

  const ranking = { top: ["スニーカー", "トートバッグ", "キャップ"] };   // 本当は D1 で集計する
  await env.CACHE.put("ranking", JSON.stringify(ranking), { expirationTtl: 60 });
  return Response.json({ ...ranking, from: "computed" });
}
```

1 回目は `"from": "computed"`（計算した）、2 回目は `"from": "cache"`（とっておいた値を使った）が返ることを確認しました。
`expirationTtl: 60` は「60 秒で消える」という期限です。レッスン 14「速さの基本」のキャッシュを、Cloudflare で書くとこうなります。

⚠️ KV は **世界中にコピーを配る** 仕組みなので、書き換えてから全部の場所に行き渡るまで **少し時間がかかる** ことがあります（最大で 1 分ほど）。在庫の数や残高のように、**書いた直後に正しい値が必要なもの** は D1 に置きます。

## Python と比べると

| Cloudflare（JavaScript） | Python の世界で言うと |
|---|---|
| Worker の `fetch(request, env)` | FastAPI の `@app.get(...)` の関数（レッスン 5） |
| `env.DB.prepare("SELECT ...").bind(x).all()` | `conn.execute("SELECT ...", (x,)).fetchall()`（レッスン 7） |
| `env.PHOTOS.put(name, data)` | `Path("photos/" + name).write_bytes(data)` をクラウドで |
| `env.CACHE.put(k, v, { expirationTtl: 60 })` | `redis.set(k, v, ex=60)`（レッスン 14） |
| Cron Triggers | GitHub Actions の `schedule`（fashion_news） |

## 良いところ・気をつけるところ

| 良いところ | 気をつけるところ |
|---|---|
| サーバーの用意・更新が要らない | 1 回の処理に使える時間・メモリに上限がある（重い計算や長い処理には向かない） |
| 世界中で速い | Python のライブラリをそのまま全部は使えない（主に JavaScript / TypeScript） |
| 無料枠があり、小さなアプリなら無料で収まることが多い | 使った分だけ料金がかかる部品もある。**最新の料金・無料枠は公式サイトで確認** |
| R2 は外に配信するときの通信料がかからない | 部品ごとに得意・不得意がある（KV の書き込みの遅れなど） |

## AI のコードでの確認ポイント

- `wrangler.jsonc` を見て、**どの部品を使っているか** を把握する
- コマンドに **`--remote`** が付いていたら、**本番のデータ** を触る操作（次のレッスン）
- API キーなどの秘密は `npx wrangler secret put` で登録し、`wrangler.jsonc` やコードに書いていないか
- R2 のバケットを「公開」にしていないか。公開すると、**名前が分かったファイルは誰でも見られる**
- 1 つの Worker に機能を詰め込みすぎていないか（バックエンドコース「設計とスケール」）

```quiz
? 商品の写真を保存するのに合う Cloudflare の部品は？
- D1
+ R2
- Cron Triggers
> 大きなファイルはファイル置き場（R2）に置き、データベースには入れません。

? 「在庫の残り数」を置く場所として合うのは？
+ D1
- KV
- R2
> 書いた直後に正しい値が必要なものは D1。KV は世界中に行き渡るまで少し時間がかかります。

? `wrangler.jsonc` に `"r2_buckets": [{ "binding": "PHOTOS", ... }]` とある。コードではどう使う？
- import PHOTOS from "r2"
+ env.PHOTOS.put(...) / env.PHOTOS.get(...)
- fetch("PHOTOS")
> バインディングで渡された部品は、env.名前 で使えます。

? R2 という名前の由来は？
- 2 番目に作られたデータベースだから
+ Amazon の S3 をもじって、1 つずつ前の文字と数字にしたから
- 「Record 2」の略
> R は S の 1 つ前、2 は 3 の 1 つ前です。
```
