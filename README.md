# wos-rally-sync-test

`wos-rally-sync` の**スマホ実機テスト用**リポジトリ。公開用リポジトリのコミット履歴を汚さないために、テストビルドだけをここに置く。

- 公開用リポジトリ: https://github.com/raisyusan/wos-rally-sync
- テスト用 URL: https://raisyusan.github.io/wos-rally-sync-test/

## 中身

- `index.html`: 本体リポジトリの `index.html` をそのままコピーしたもの。アプリ本体のロジックは持たない。

## 更新手順（新しいセッション向け）

本体リポジトリの `index.html` を修正したら、このリポジトリの `index.html` へコピーして push する。それだけで GitHub Pages に反映される。

```bash
# 本体リポジトリの index.html をテスト用リポジトリへコピー
cp <本体リポジトリ>/index.html <テスト用リポジトリ>/index.html

# テスト用リポジトリでコミット・push
cd <テスト用リポジトリ>
git add index.html
git commit -m "test: update index.html"
git push
```

- ブランチ: `main`
- Pages: `main` ブランチのルートから配信（HTTPS 強制）
- スマホのブラウザで https://raisyusan.github.io/wos-rally-sync-test/ を開いて確認する

## 注意

- このリポジトリはテスト専用。公開用リポジトリの履歴・既定ブランチには影響しない。
- 固有名詞（サーバー番号・同盟名・プレイヤー名）は本体同様コードに含めない。