# 宮田 征門（Masato Miyata）の履歴書

[公開サイト](https://masatomiyata.github.io/CurriculumVitae/)

履歴書の本文は `docs/index.md` にあります。ビルドには Python 3.14 と [uv](https://docs.astral.sh/uv/) を使います。Zensical は既存形式の `mkdocs.yml` を読み込みます。

## ローカルプレビュー

```powershell
uv run --locked zensical serve
```

ターミナルに表示された URL をブラウザーで開きます。

## GitHub Pages への公開

ソースのブランチ上で `site/` を再生成し、公開専用の `gh-pages` ブランチに反映します。

```powershell
uv run --locked zensical build --clean
if ($LASTEXITCODE -ne 0) { throw 'サイトのビルドに失敗しました。' }

git fetch origin
if ($LASTEXITCODE -ne 0) { throw '公開ブランチの取得に失敗しました。' }

uvx ghp-import@2.1.0 --no-jekyll --push site
```
