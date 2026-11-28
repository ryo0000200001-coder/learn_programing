---
title: リポジトリの構成とテンプレート
level: 3
minutes: 18
concepts: [version_control, tooling, ai_coding]
summary: README・docs・src・.github の役割と、Issue・PR のテンプレートの作り方。新しいアプリを始めるときのひな形。
---
## このレッスンのゴール

- おすすめのリポジトリ構成を読んで、各フォルダの役割を説明できる
- 「要件（requirements）」と「設計（design）」を分ける理由が分かる
- Issue テンプレート・PR テンプレートを読める・作れる

## おすすめの構成

```text
my-app/
├── README.md                    ← 入口の看板：何のアプリか・どう動かすか
├── CLAUDE.md                    ← Claude への約束ごと（レッスン 9）
├── docs/
│   ├── requirements.md          ← 要件定義書：何を作るか
│   └── design.md                ← 設計書：どう作るか
├── src/                         ← ソースコード本体
├── tests/                       ← テスト
├── .github/
│   ├── ISSUE_TEMPLATE/          ← Issue のひな形
│   │   ├── feature.yml
│   │   ├── bug.md
│   │   └── config.yml
│   ├── pull_request_template.md ← PR のひな形
│   └── workflows/               ← GitHub Actions（レッスン 10）
├── .gitignore                   ← Git に入れないもの
└── .env.example                 ← 必要な環境変数の一覧（値は空）
```

最低限なら `README.md`・`docs/`・`src/`・`.github/` の 4 つから始めて、必要になったら足していけば十分です。

## 各部分の役割

| 場所 | 役割 | 書く人・読む人 |
|---|---|---|
| `README.md` | GitHub でリポジトリを開くと最初に表示される。概要・起動方法・使い方 | 初めて見る人（未来の自分も） |
| `CLAUDE.md` | 「要件は docs/requirements.md にある」「テストは pytest で」などの約束ごと | Claude（会話の始めに読む） |
| `docs/` | 文書置き場。コードと混ぜない | 人と Claude |
| `src/` | プログラム本体（source の略） | ― |
| `tests/` | テストコード | 自動テスト（Actions） |
| `.github/` | **GitHub が読む特別なフォルダ**。名前を変えると働かない | GitHub |
| `.gitignore` | `.env`・`node_modules/`・`__pycache__/` など、Git に入れないものの一覧 | Git |
| `.env.example` | `API_KEY=` のように **名前だけ** 書いた見本。本物の `.env` は Git に入れない | 新しく使い始める人 |

名前が `.` で始まるファイル・フォルダは「設定用」という目印です。Mac や Windows では普段は隠れていることがあります（Mac の Finder なら `⌘` + `Shift` + `.` で表示）。

## 要件（requirements）と設計（design）を分ける

| | requirements.md（要件定義書） | design.md（設計書） |
|---|---|---|
| 問い | **何を** 作るか | **どう** 作るか |
| 目線 | 使う人 | 作る人 |
| 中身 | 目的・機能・やらないこと・完成の条件（レッスン 7） | 画面の構成・データの形（テーブル）・API の一覧・ファイルの分け方・使う技術と理由 |
| 変わりやすさ | 比較的変わりにくい | 作りながら変わる |

分けておくと、AI への頼み方も段階に分けられます。

```text
① 「アイデアを聞いて、docs/requirements.md を一緒に作って」
② 「requirements.md を読んで、docs/design.md の案を書いて。まだ実装しないで」
③ （design.md を読んで、気になる点を直してもらう）
④ 「design.md に沿って、MVP の最初の機能を実装して」
```

② と ③ で方向を確かめてから ④ に進むので、作り直しが減ります。fashion_news の `REQUIREMENTS.md` は、要件と設計（「4. 構成案」）を 1 つにまとめた形でした。小さなアプリならそれでも十分です。

### design.md の見出しの例

```markdown
# 設計書

## 1. 全体の構成
（フロントエンド・バックエンド・データベースの関係を図で）

## 2. 画面
（画面の一覧と、それぞれで何ができるか）

## 3. データ
（テーブル・項目・つながり）

## 4. API
（メソッド・パス・何をするか の表）

## 5. 使う技術と、選んだ理由

## 6. 未決定のこと
```

バックエンドコースの「API と REST」「データベースの基本」「設計とスケール」で学んだことが、この中身になります。

## Issue テンプレート

`.github/ISSUE_TEMPLATE/` にひな形を置くと、GitHub で「New issue」を押したときに **種類を選ぶ画面** が出て、選んだひな形の見出しが最初から入った状態になります。書き忘れが減り、Claude にも伝わりやすい Issue になります（レッスン 6）。

書き方は 2 種類あります。

### ① フォーム形式（.yml）：入力欄つき

`.github/ISSUE_TEMPLATE/feature.yml`

```yaml
name: 機能の追加
description: 新しい機能や改善の依頼
title: "[機能] "
labels: ["enhancement"]
body:
  - type: textarea
    id: goal
    attributes:
      label: 目的
      description: なぜこの機能が必要か
    validations:
      required: true
  - type: textarea
    id: todo
    attributes:
      label: やってほしいこと
      placeholder: "- 在庫 0 の商品に「在庫切れ」のラベルを付ける"
    validations:
      required: true
  - type: textarea
    id: not-todo
    attributes:
      label: やらないこと
  - type: textarea
    id: done
    attributes:
      label: 完成の条件
      description: どうなったら完成か（確かめ方）
    validations:
      required: true
```

| 項目 | 意味 |
|---|---|
| `name` / `description` | 種類を選ぶ画面に出る名前と説明 |
| `title` | Issue のタイトルの最初に入る文字 |
| `labels` | 自動で付くラベル |
| `body` | 入力欄の一覧。`type: textarea` は複数行の入力欄 |
| `required: true` | 空のままでは作れない（必須） |

### ② Markdown 形式（.md）：見出しだけのひな形

`.github/ISSUE_TEMPLATE/bug.md`

```markdown
---
name: バグ報告
about: うまく動かないところの報告
title: "[バグ] "
labels: bug
---

## 何をしたら

## どうなった（エラーメッセージがあれば全文）

## 本当はどうなってほしい

## 環境（パソコン・ブラウザなど）
```

最初の `---` で囲まれた部分が設定、その下が本文のひな形です。フォーム形式より手軽に作れます。

### config.yml：白紙の Issue を許すか

`.github/ISSUE_TEMPLATE/config.yml`

```yaml
blank_issues_enabled: false
```

`false` にすると、ひな形を使わない白紙の Issue を作れなくなります。個人のアプリなら `true`（許す）のままでも構いません。

## PR テンプレート

`.github/pull_request_template.md` を置くと、PR を作るときに本文の欄にこのひな形が入ります。

```markdown
## 何を変えたか

## なぜ変えたか
Closes #

## 確かめたこと
- [ ] 動かして確認した
- [ ] テストが通った

## 気になっていること
```

`Closes #` の後ろに Issue の番号を書くと、マージしたときにその Issue が自動で閉じます（レッスン 6）。Claude に PR を作ってもらうときも、このひな形があれば、その見出しに沿って書いてくれます。

## Claude にまとめて作ってもらう

この構成は、自分で 1 つずつ作らなくても頼めば一度に作ってもらえます。

> 新しいアプリ用に、次の構成でリポジトリのひな形を作って。
> README.md・CLAUDE.md・docs/requirements.md・docs/design.md（見出しだけ）・src/・tests/、
> .github/ISSUE_TEMPLATE/ に機能追加（フォーム形式）とバグ報告（Markdown 形式）、
> .github/pull_request_template.md、.gitignore、.env.example。
> CLAUDE.md には「作業の前に docs/requirements.md と docs/design.md を読む」と書いて。

GitHub には **テンプレートリポジトリ** という機能もあります。ひな形のリポジトリを作って Settings で「Template repository」にチェックを入れておくと、次からは「Use this template」ボタンで、同じ構成の新しいリポジトリをすぐに作れます。

## このサイト（Readable）と比べると

| おすすめ構成 | Readable では |
|---|---|
| `src/` | `site/`（サイト本体）と `tools/`（build.py） |
| `docs/` | なし。代わりに `CLAUDE.md` に手順とテンプレートを書いている |
| `.github/workflows/` | `auto-merge-claude.yml` と `pages.yml` |
| `.github/ISSUE_TEMPLATE/` | なし（チャットで頼んでいるため） |
| 教材の中身 | `content/`（コースと解説の Markdown） |

フォルダの名前はアプリによって違いますが、**文書・コード・GitHub の設定を分けておく** という考え方は同じです。初めて見るリポジトリでも、この役割を思い出せば迷子になりにくくなります。

```quiz
? 「どんな画面があり、どんなテーブルと API で作るか」を書くのに合う文書は？
- README.md
- requirements.md
+ design.md
> 「どう作るか」は設計書（design.md）、「何を作るか」は要件定義書（requirements.md）です。

? `.github/ISSUE_TEMPLATE/` に bug.md を置くと何が起きる？
+ 新しい Issue を作るときにひな形を選べ、見出しが最初から入った状態になる
- バグが自動で直される
- GitHub Actions が動く
> 書き忘れが減り、伝わりやすい Issue になります。

? フォルダの名前を `.github` から `github` に変えると？
- 何も変わらない
+ GitHub が特別なフォルダとして読まなくなり、テンプレートや Actions が働かなくなる
- リポジトリが公開される
> `.github` という名前は GitHub が決めた約束ごとです。
```
