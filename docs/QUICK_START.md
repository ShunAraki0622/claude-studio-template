# 🚀 Quick Start — 5分で始めるガイド

## Step 1：Claude Code のスタジオディレクトリを決める（30秒）

複数プロジェクトを置く「親ディレクトリ」を1つ決めます。

推奨：`~/Desktop/Claude/`（macOS）または `C:\Users\<user>\Desktop\Claude\`（Windows）

```bash
mkdir -p ~/Desktop/Claude/Projects
```

## Step 2：CLAUDE.md を配置（1分）

このリポジトリから `template/CLAUDE.md` をスタジオ直下にコピー：

```bash
git clone https://github.com/ShunAraki0622/claude-studio-template.git
cp claude-studio-template/template/CLAUDE.md ~/Desktop/Claude/CLAUDE.md
```

## Step 3：プレースホルダを埋める（3分）

`~/Desktop/Claude/CLAUDE.md` を開き、`<>` で囲まれた箇所を書き換え：

| プレースホルダ | 何を書く |
|---|---|
| `<あなたの名前>` | あなたの氏名 |
| `<your-email@example.com>` | 連絡先メール |
| `<会社A>` `<副業C>` 等 | 実際のプロジェクト名 |
| `<業界フレームワーク>` | 業務で使う共通言語（不要なら削除） |
| `<あなたが好む話し方>` | 敬体／常体／方言／英語 等 |

**ヒント**：`examples/sample-studio/CLAUDE.md` を参考に、プレースホルダの埋め方をイメージ。

## Step 4：プロジェクトフォルダを作る（30秒）

```
Desktop\Claude\
└── Projects\
    ├── <あなたの会社A>\
    └── <あなたの副業B>\
```

各プロジェクトフォルダ配下にも、必要なら `<会社>\CLAUDE.md` を作成
（プロジェクト固有ルールを書く）。

## Step 5：Claude Code を起動（10秒）

```bash
cd ~/Desktop/Claude
claude
```

スタジオ親 CLAUDE.md が自動読み込みされ、Claude がルールに従って動作開始。

各プロジェクトで作業する時：

```bash
cd ~/Desktop/Claude/Projects/<あなたの会社A>
claude
```

親 CLAUDE.md（スタジオ全体）＋ 子 CLAUDE.md（会社固有）が **階層的に自動読込** されます。

## ✅ 動作確認

Claude に以下を聞いて、正しく設定が反映されているか確認：

```
「今の CLAUDE.md 読めてる？私の話し方指定は？」
「デスクトップにファイル書き出すルール、教えて」
```

期待する回答：
- あなたが指定した話し方（例：敬体／関西弁 等）で返答
- 「デスクトップ直下には書き出しません」等のルール認識

## 🔜 次のステップ

- **[FIELD_GUIDE.md](./FIELD_GUIDE.md)** — 各セクションの意味と書き方を深掘り
- **[ANTI_PATTERNS.md](./ANTI_PATTERNS.md)** — 失敗事例と回避策
