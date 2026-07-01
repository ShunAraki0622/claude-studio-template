# Claude Studio Template

<p align="center">
  <strong>複数プロジェクト・複数事業を Claude Code で横断管理するための CLAUDE.md テンプレート集</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/Claude%20Code-Compatible-purple" alt="Claude Code">
  <img src="https://img.shields.io/badge/CLAUDE.md-Template-orange" alt="Template">
</p>

---

## 📖 このリポジトリの目的

Claude Code を **本業＋副業＋新規事業** など、複数プロジェクトで横断的に使うと、以下のような問題が発生します：

- 会社をまたいだ情報が混ざる
- デスクトップに作業ファイルが散乱する
- 各プロジェクトで振る舞いが安定しない
- 環境情報（Desktop vs Code vs プラグイン）が混乱する

このリポジトリは、それらを **1つの CLAUDE.md（スタジオ運用ルール）** で解決する **実践済みテンプレート** です。

## 🎯 想定ユーザー

- Claude Code を本業＋副業などで **複数プロジェクトを横断管理** している人
- **機密・情報分離** をルール化したい人
- **チームエージェント** を活用して業務を分業したい人
- Claude Code の **運用ノウハウ** を体系化したい人

## 📁 リポジトリ構成

```
claude-studio-template/
├── README.md                    ← このファイル
├── LICENSE                       ← MIT
│
├── template/
│   └── CLAUDE.md                ← ⭐ 汎用テンプレート（プレースホルダ入り）
│
├── examples/
│   └── sample-studio/
│       └── CLAUDE.md            ← 📖 実例（サニタイズ済み実運用者の設定）
│
└── docs/
    ├── QUICK_START.md           ← 🚀 5分で始めるガイド
    ├── FIELD_GUIDE.md           ← 📚 各セクションの意味と書き方
    └── ANTI_PATTERNS.md         ← ⚠️ やりがちな失敗例
```

## 🚀 5分で使い始める

### ステップ 1：テンプレートをダウンロード

```bash
git clone https://github.com/ShunAraki0622/claude-studio-template.git
```

または `Code → Download ZIP` でダウンロード。

### ステップ 2：あなたのスタジオディレクトリに配置

Claude Code で使うスタジオディレクトリ（例：`~/Desktop/Claude/`）に、
`template/CLAUDE.md` をコピーして配置：

```bash
cp claude-studio-template/template/CLAUDE.md ~/Desktop/Claude/CLAUDE.md
```

### ステップ 3：プレースホルダを埋める

`<会社A>` `<副業C>` `<あなたの名前>` などのプレースホルダを、
あなたの環境に合わせて置き換えます。

迷ったら **`examples/sample-studio/CLAUDE.md`** を参考にしてください。

### ステップ 4：Claude Code を起動

```bash
cd ~/Desktop/Claude
claude
```

CLAUDE.md が自動的に読み込まれ、Claude がスタジオルールに従って動作します。

## 🎨 このテンプレートの構造（10セクション）

| セクション | 役割 |
|---|---|
| ディレクトリ構造 | プロジェクト全体の見取り図 |
| 起動原則 | 各プロジェクトで `claude` 起動する原則 |
| 機密・情報分離 | 会社をまたいだ情報混在を防ぐ |
| 専門知識フレームワーク | 業務で使う共通言語（任意） |
| 共通ツール運用 | Notion / Slack / Calendar 等のルール |
| チームエージェント運用 | サブエージェント並列化の判断軸 |
| 出力スタイル | Claude の返答スタイル指定 |
| ファイル出力ルール | デスクトップ汚染防止・保存先ルール |
| CLAUDE.md 作成ルール | 子 CLAUDE.md を作るときの事故防止 |
| 環境スタック | 「Claude Code を更新」の混乱回避 |

詳細な使い方は `docs/FIELD_GUIDE.md` を参照。

## 💡 なぜこのテンプレートが役立つのか

### 実運用で判明した「落とし穴」を先回りで防いでいます

- 🚨 **子 CLAUDE.md のトーン指定でユーザー返答が意図せず変わる問題** → 適用対象を明記するルール
- 🚨 **デスクトップに作業ファイルが散乱する問題** → 保存先ルールを事前定義
- 🚨 **「Claude Code を更新」の意味が3層で違う問題** → 環境スタックを明文化
- 🚨 **会社をまたいだ情報混在** → 機密・情報分離ルール

### 実例で理解を深めやすい

`examples/sample-studio/` に、実運用者のリアルな設定を**サニタイズ**した実例があります。
「テンプレのプレースホルダ、こう埋めればいいのか」がすぐわかります。

## 📖 詳細ドキュメント

- **[QUICK_START.md](./docs/QUICK_START.md)** — 5分で始めるガイド
- **[FIELD_GUIDE.md](./docs/FIELD_GUIDE.md)** — 各セクションの意味と書き方
- **[ANTI_PATTERNS.md](./docs/ANTI_PATTERNS.md)** — やりがちな失敗例と回避策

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
