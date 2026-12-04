# x-post-fetch

X（Twitter）の投稿・スレッド・記事の全文を、ブラウザを開かずに通常のHTTPSで読み取るためのスキルです。

## 概要

- URLを指定した投稿について、投稿の全文、投稿者本人のスレッド、返信、引用、X Articlesの本文を取得します。
- 読み取りには `custom.x_thread` ヘルパー（コネクター）を使います。ログイン、APIキー、ブラウザは不要です。
- 読み取り専用です。ポーリングや一括収集には使いません。

## ファイル

- `SKILL.md` — スキル本体（経路の選び方、結果の読み方、失敗時の扱い）
- `skill.yaml` — スキルの登録情報

## 出典とライセンス

このスキルは、nyanshiba さんの公開リポジトリ [muse-tan](https://github.com/nyanshiba/muse-tan) から採用したものです。原典のライセンスは MIT License で、このリポジトリにも MIT の表示（`LICENSE`）を付けています。

- 採用日：2026年12月4日（統括プラチナの環境へ組み込み）
- このリポジトリは、星野和寿（Kazuhisa Hoshino / kzsanpei-a11y）のGitHub蓄積の一部として公開しています。
