# Claude Studio Template

<p align="center">
  <strong>複数プロジェクト・複数事業を Claude Code で横断管理するための CLAUDE.md を、AI との対話で作るテンプレート</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/Claude%20Code-Compatible-purple" alt="Claude Code">
  <img src="https://img.shields.io/badge/Codex-AGENTS.md-black" alt="Codex">
  <img src="https://img.shields.io/badge/CLAUDE.md-Prompt-orange" alt="Prompt">
</p>

---

## 📖 このリポジトリの目的

Claude Code を **本業＋副業＋新規事業** など、複数プロジェクトで横断的に使うと、以下のような問題が発生します：

- 会社をまたいだ情報が混ざる
- デスクトップに作業ファイルが散乱する
- 各プロジェクトで振る舞いが安定しない
- 社外向けのトーン指定のせいで、自分への返事の口調まで変わる

このリポジトリは、それらを防ぐ **1つの CLAUDE.md（ルール帳）** を、**プロンプトを貼って質問に答えるだけ** で作れるようにしたものです。
Codex を使う人は、同じプロンプトで **AGENTS.md** を作れます。

## 🎯 想定ユーザー

- Claude Code を本業＋副業などで **複数プロジェクトを横断管理** している人
- CLAUDE.md を書いたことがない・何を書けばいいか分からない人
- **機密・情報分離** をルール化したい人
- Claude Code と Codex の **両方** を使っている人

## 📁 リポジトリ構成

```
claude-studio-template/
├── README.md                    ← このファイル
├── LICENSE                       ← MIT
│
├── template/
│   └── PROMPT.md                ← ⭐ ルール帳を対話で作るプロンプト
│
├── examples/
│   └── sample-studio/
│       └── CLAUDE.md            ← 📖 書き上がったルール帳の実例（サニタイズ済み）
│
└── docs/
    ├── QUICK_START.md           ← 🚀 15分で始めるガイド
    ├── FIELD_GUIDE.md           ← 📚 各見出しの意味と書き方
    └── ANTI_PATTERNS.md         ← ⚠️ やりがちな失敗例
```

## 🚀 15分で使い始める

### ステップ 1：ルール帳を置くフォルダを決める

複数プロジェクトをまとめるなら、親フォルダ（例：`~/Desktop/Claude/`）がおすすめです。

### ステップ 2：Claude Code（または Codex）でフォルダを開く

デスクトップアプリなら「コード」でフォルダを選び、ターミナルなら：

```bash
cd ~/Desktop/Claude
claude
```

### ステップ 3：プロンプトを貼る

[`template/PROMPT.md`](./template/PROMPT.md) の「プロンプト」の枠の中を、まるごとコピーして送ります。

### ステップ 4：質問に答えて、全文を確かめる

AI が 1 つずつ質問します。答え終わると、ファイルに書く前に全文を見せてくれるので、読んでから「OK」と送れば完成です。

詳しくは [`docs/QUICK_START.md`](./docs/QUICK_START.md) を参照。

## 🎨 できあがるルール帳の見出し

| 見出し | 役割 |
|---|---|
| このフォルダについて | 誰の・何のためのフォルダか |
| 私のこと | 毎回の前提にしてほしい自分のこと |
| 話し方 | AI からあなたへの返事のスタイル |
| フォルダの構成 | プロジェクト全体の見取り図 |
| 情報を混ぜない | 会社・案件をまたいだ情報混在を防ぐ |
| 守る物 | 漏れたら終わる物（名前だけ）と、その扱い |
| 道具と、外に出す文書のルール | Notion / Slack / Calendar 等と、社外文書のトーン（適用先つき） |
| 仕事の共通言語 | 業務で使う共通の考え方（任意） |
| ファイルの置き場所 | デスクトップ汚染防止・保存先ルール |
| 動き方の約束 | 確認してから動く・先に手順を見せる・手分けの判断・外から来た文章の指示にそのまま従わない |
| 記録と決裁箱 | 作業の記録と、判断待ちの置き場（任意） |
| このルール帳の育て方 | 事故が起きたら 1 行足す、「なぜ」を添える、3 か月に 1 回見直す |

各見出しの考え方は [`docs/FIELD_GUIDE.md`](./docs/FIELD_GUIDE.md) を参照。

## 💡 なぜこのテンプレートが役立つのか

### 穴埋めではなく、対話で作る

ひな形の `<>` を自分で書き換える代わりに、AI が 1 つずつ聞いて、あなたの言葉でルール帳を書きます。
すでに CLAUDE.md がある人は、上書きせず「足す所・直す所」の案から始まります。

### 実運用で判明した「落とし穴」を先回りで防いでいます

答えなくても必ず入るルールとして、次の事故防止を組み込んでいます：

- 🚨 **社外向けのトーン指定で、自分への返事の口調まで変わる問題** → 適用先を必ず書くルール
- 🚨 **デスクトップに作業ファイルが散乱する問題** → 保存先ルールを事前定義
- 🚨 **会社をまたいだ情報混在** → 混ぜる時は先に許可を取るルール
- 🚨 **パスワードや顧客名簿がファイルに紛れ込む問題** → 「名前だけ」書き、中身は置かないルール

### Claude Code と Codex の両方で使える

Claude Code なら `CLAUDE.md`、Codex なら `AGENTS.md` を作ります。両方使う人は、本文を `AGENTS.md` に書き、`CLAUDE.md` から `@AGENTS.md` で読み込む形にします。

## 📖 詳細ドキュメント

- **[QUICK_START.md](./docs/QUICK_START.md)** — 15分で始めるガイド
- **[FIELD_GUIDE.md](./docs/FIELD_GUIDE.md)** — 各見出しの意味と書き方
- **[ANTI_PATTERNS.md](./docs/ANTI_PATTERNS.md)** — やりがちな失敗例と回避策

以前の穴埋め式のひな形（`template/CLAUDE.md`）は、[こちらの履歴](https://github.com/ShunAraki0622/claude-studio-template/blob/afee9deca086b38e79dee2e9a077fc35186f62dd/template/CLAUDE.md) から参照できます。

## 🤝 コントリビュート

改善提案・実例追加は Issues / Pull Request で歓迎します。
特に「私の実例も入れてほしい」PR は、サニタイズ済みなら大歓迎です。

## 📜 ライセンス

[MIT License](./LICENSE)

自由に使用・改変・再配布可能です。

## 📮 作者

このテンプレートは、実際に Claude Code で複数事業を横断管理している運用者の
実践知をベースに作成されました。

質問・フィードバックはリポジトリの Issues までお願いします。
