# Go Code Fragments

Go言語のコード片を管理・テストするためのリポジトリです。

## ディレクトリ構成

```
.
├── src/              # ソースコード
│   ├── stringutils.go  # 文字列ユーティリティ関数
│   └── mathutils.go    # 数学ユーティリティ関数
├── tests/            # テストコード
│   ├── stringutils_test.go
│   └── mathutils_test.go
├── go.mod            # Go modules設定
└── README.md
```

## 環境要件

- Go 1.24.4 以上

## セットアップ

```bash
# リポジトリのクローン
git clone <repository-url>
cd golang-code-fragments

# 依存関係のダウンロード
go mod download
```

## テストの実行

```bash
# すべてのテストを実行
go test ./tests/... -v

# 特定のテストのみ実行
go test ./tests/stringutils_test.go -v
go test ./tests/mathutils_test.go -v

# カバレッジを確認
go test ./tests/... -cover
```

## 利用可能な関数

### 文字列ユーティリティ (src/stringutils.go)

- `Reverse(s string) string` - 文字列を反転
- `IsPalindrome(s string) bool` - 回文判定
- `Capitalize(s string) string` - 各単語の先頭を大文字化

### 数学ユーティリティ (src/mathutils.go)

- `Add(a, b int) int` - 加算
- `Multiply(a, b int) int` - 乗算
- `Max(a, b int) int` - 最大値を返す
- `Min(a, b int) int` - 最小値を返す
- `Abs(n int) int` - 絶対値を返す

## 新しいコード片の追加方法

1. `src/` ディレクトリに新しい `.go` ファイルを作成
2. `tests/` ディレクトリに対応するテストファイルを作成
3. テストを実行して動作を確認

```bash
go test ./tests/... -v
```
