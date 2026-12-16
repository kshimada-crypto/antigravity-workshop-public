# Antigravity ワークショップ 作業用フォルダ

Google Antigravity のワークショップ（ハンズオン）で使う作業用フォルダです。

> ここにあるデータは、すべて研修用に作成した**架空のもの**です。実在の会社・人物・出来事とは関係ありません。

## 入っているもの

架空の会社の「社内ポータル刷新プロジェクト」の資料です。

| ファイル | 中身 |
|---|---|
| 議事録A.md | 第 1 回定例会議（2026-11-05）の議事録 |
| 議事録B.md | 第 2 回定例会議（2026-11-19）の議事録 |
| 議事録C.md | 第 3 回定例会議（2026-12-03）の議事録 |
| アンケート.csv | 新しいポータルについての社員アンケート（28 件） |

## 使い方

ワークショップでは、ホームフォルダの下の作業用フォルダ `agy2-projects` を Antigravity のプロジェクトにします。このリポジトリは、その**中**に clone します。

1. PowerShell で `agy2-projects` フォルダに移動します

   ```powershell
   cd $env:USERPROFILE\agy2-projects
   ```

2. 次のコマンドで clone します。`agy2-projects` の中に `antigravity-workshop-public` フォルダができます

   ```powershell
   git clone https://github.com/kshimada-crypto/antigravity-workshop-public.git
   ```

3. あとは、ワークショップの参加者ガイドに沿って進めてください

```
agy2-projects/                     ← Antigravity のプロジェクト
└── antigravity-workshop-public/   ← このリポジトリ
    ├── 議事録A.md
    ├── 議事録B.md
    ├── 議事録C.md
    └── アンケート.csv
```

Git を使わない場合は、このページの「Code」→「Download ZIP」でダウンロードし、`agy2-projects` の中に `antigravity-workshop-public` という名前で展開してください。

## 注意

- ワークショップの中で Antigravity が作ったファイル（まとめた表や報告書など）は、`agy2-projects` の中にできます。手元で自由に使ってかまいません
- このリポジトリへの push はできません。変更を共有する必要はありません
