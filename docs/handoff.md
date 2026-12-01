# セッション引き継ぎメモ（Handoff）

本書は開発を始めるにあたって必要な最小限の流動的情報（現在の進捗、作業ブランチ、直近の検証状態）を記録する。毎セッション終了時に更新する。
固定の開発環境構築手順・ドキュメント管理規則・ArenaAgent の仕様・技術的注意点は `REF:docs/developers.md`、今後の実装計画は `REF:docs/plans.md`、完了済みの履歴は `REF:docs/history.md` を参照すること。

---

## 1. 現在の進捗サマリ

<!-- SYNC:START stage1-status -->
| 区分 | 状態 | 対象範囲 | 参照 |
|---|---|---|---|
| 段階 ①（M0〜M11） | 完了 | コア仕様・全 9 ワークスペース・MCP・CLI・Web 版・ベンチマーク・サンプル一式 | `REF:docs/history.md` |
| 設計書セクション実装状況 | 実装完了 144 節 / 実装中 3 節 / 未実装・実装計画済み 0 節 / 未実装・未計画 0 節 / 実装待ち 0 節 | 全 13 設計書の `### ` 節（合計 147 節） | `REF:docs/designs/` |
| 仕様変更・修正（F-01〜F-44） | 実装完了（44 件） | UI・エディタ・パレット・辞書・ショートカット・性能等の修正 44 項目 | `REF:docs/plans.md#planned-fixes` |
| 機能追加（小規模：S-01〜S-18） | 実装完了（18 件） | エージェント例指定・PWA・Zip 導入・形態素波線等の小規模機能追加 18 項目 | `REF:docs/plans.md#planned-small-features` |
| 機能追加（比較的大規模：L-01） | 実装済み（CLI・デスクトップ） | 既存の本文テキストから `novnow` に移行するための手段の提供 | `REF:docs/plans.md#unplanned-large` |
| 段階 ②（追加仕様 1〜27） | 実装済み・検証完了（#1〜27） | 予約済みの追加機能 27 項目（10 個の縫い代で受け入れ準備済み） | `REF:docs/plans.md#stage-2` |
| 段階 ③（§19 外部インターフェース） | 実装済み・検証完了（H1〜H7。Python 拡張もサンドボックスでビルドし pytest まで通る。正式な wheel 検証は CI のホイール行列 `REF:.github/workflows/wheels.yml`。`REF:docs/plans.md` §5.5・§5.6） | Rust API・Python API・LSP・MCP 拡張・CLI 拡張による GUI 全機能のヘッドレス公開 | `REF:docs/plans.md#stage-3` |
| 配布（D-01〜D-20） | v0.1.0公開済み。既知の問題は公開版一覧で管理 | 5 形態・17 成果物とSHA256SUMS、公開・検査ワークフロー | `REF:docs/plans.md#distribution` |
| 第 2 の画面実装（仕様 §21） | API 判定は equivalent（PENDING 0、119/119 対象操作）。画面仕様の SPEC_GAPS 4 件が残り、§21.5.2 #1 未達。#2 は PR #84 で承認済み、#3 実機確認は未実施 | Svelte + TypeScript の第2画面を提供中。Tauri 基盤はあるが画面から未接続。残る制限は `REF:docs/specifications/external.md` §20.6.5 | `REF:docs/plans.md#webui` |
<!-- SYNC:END stage1-status -->

---

## 2. 現在のブランチ・PR・直近の作業状態

- 2026-11-16（仕様書・設計書への追記。所有者承認済み）: 第 2 の画面実装の GitHub Pages 公開（`webui/`・`nightly-webui/`）と CI の配線を、仕様書と設計書へ反映した。仕様は `REF:docs/specifications/external.md` §20.6.4（nightly の成果物 4 つ、公開の入口 4 つ、nightly は開発版の 2 入口だけ・stable は `app/` と `webui/` を置いたうえで開発版 2 入口を写しでリセット、4 入口の保存領域とキャッシュの分離）と `REF:docs/specifications/platform.md` §13.3.2・§13.3.7（第 2 の入口の DB 名の分離、Manifest と Service Worker の入口ごとの受け持ち範囲、更新時に既存キャッシュを残す）。設計は `REF:docs/designs/external.md` §20.6.4（payload の `novnow-nightly-webui.tar.gz`、`--incoming-webui` の受け渡し、`deploy.yml` の `website/dist/webui`・`nightly-webui`）、`REF:docs/designs/platform.md` §13.3（`REF:crates/novnow-wasm/src/storage.rs` の `DB_NAME`・`NIGHTLY_DB_NAME` と `db_name`、`REF:webui/public/` の 2 ファイルと第 1 の worker との違い）、`REF:docs/designs/webui.md` §21.3（Pages の 2 チャネル配置、PWA の配置とキャッシュ名、`crates/novnow-wasm/*` で `webui` ジョブを連動させる変更フィルタと `novnow-native-bridge` の `cargo test`）。コードは変更していない（PR #72 でマージ済みの実装を文書が追認する形）。検証は `REF:docs/script/duplicate.py`、`REF:docs/script/reference.py`、`REF:docs/script/easy-read.py`、`REF:scripts/docs-site.py --check` が緑。
- 2026-11-14（第 2 の画面実装の並列開発戦略）: 複数エージェントが同時に W2〜W7 を進めても衝突が小さくなるよう、レーン分割（L0 基盤・L1〜L5 の画面グループ・L6 Tauri・L7 配線）と共有ファイルの所有者表を `REF:docs/plans.md#webui-parallel` に追記した。要点は「1 ファイル 1 所有者」「生成物は生成器だけが書く」「共有ファイルは小さな PR で先に着地」。W2 は全レーンの前提なので 1 本で仕上げる。
- 2026-11-14（第 2 の画面実装の計画）: 所有者指示により、画面を Svelte + TypeScript で作り、Tauri でネイティブ化する第 2 の系統を、egui の第 1 と**並行**して作る方針を仕様・設計・計画に起こした。仕様 §21（`REF:docs/specifications/webui.md`）と設計 §21（`REF:docs/designs/webui.md`）を新設し、計画は `REF:docs/plans.md#webui`（W1〜W7）。既存の記述は削除せず追記のみ。文書だけの変更で、`src/` には触れていない（W1 の完了分）。反映先は `REF:docs/developers.md` §1.1（13 ファイル対）・§2.1（Node / wasm-pack / Tauri の前提）・§3（`crates/`・`webui/` の予定ツリー）、SYNC 表（13 設計書・147 節）、`REF:docs/script/reference.py` の章番号表と `REF:docs/script/test_reference.py`、`REF:scripts/docs-site.py` の並び順、README（日・英）・`REF:GUIDE.md`・サイトの「13 冊」表記。
- 2026-11-13（Issue #61 コメントの提案 A〜E を PR #62 へ追記）: 所有者が 5 件すべてを「対応可」と承認し、仕様書・設計書の変更も許可した（既知の問題への掲載は行わない）。**A（公開サイトの横断検索）**: ビルド時に静的索引 `dist/search-index/{ja,en}.json` を作り（`REF:website/integrations/search-index.mjs`、Astro の `astro:config:done`）、`REF:website/src/components/SiteSearch.astro` が全語一致で検索する（題 ×100 / h2 ×30 / 本文 ×4・1 節ごとに上限・合計 50 件まで）。ページは `REF:website/src/pages/{ja,en}/search.astro`、入口は `REF:website/src/components/Header.astro`。キーは ↑↓ / Enter / Esc / `/` / Ctrl+K。索引は公開物なので `REF:scripts/website-check.py` が形・重複 URL・検索ページの公開を見て、公開ページでの実地確認は `REF:scripts/pages-e2e.mjs`（検索 5 項目）。実測 ja 125 件 / 674,479 B、en 115 件 / 124,458 B（develop の §21 取り込み後）。手順は `REF:docs/developers.md` §4.6 と仕様・設計の workflows §18.5.1。**B（ブラウザ版の名付きスナップショットと復元）**: 仕様 `REF:docs/specifications/platform.md` に §13.3.8 を新設し（§13.3.2 のスキーマ・§13.3.3 のトランザクション境界も更新）、DB を**版 2** へ上げて `snapshots` ストア（keyPath `[project_id, name]`、索引 `by_project`）を足す。写すのは**保存済みの内容**（未保存の変更は入らない）、名前はプロジェクト内で 1 つ（40 文字まで、`/` `\` `:` `*` `?` `"` `<` `>` `|` と制御文字は不可）、上限は 8 件で**古いものを黙って捨てない**、復元は置き換え（スナップショットに無いファイルは消える。名前の入力で確かめる）、Zip には含めない、プロジェクトの削除で連動して消える、**版を上げても既存のレコードはそのまま**。判定の純粋部（名前規則・上限・復元計画）は `REF:src/adapters/storage_idb.rs` の上半分、読み書きは `web` の `Idb::{snapshots, save_snapshot, restore_snapshot, delete_snapshot}`。画面は `REF:src/ui/web.rs` の `WebPicker` に `F9`（一覧・↑↓ 選択・`S` 保存・`R` 復元・`Delete` 削除・`Esc` 閉じる。案内の項目はボタンにもなる）。**編集の画面には出さない**（プロジェクトを選ぶ画面だけ）。文言は `project.pick.snapshot_*` / `key_snapshot*` の 24 キー（日英）。利用者向けは `REF:docs/users/faq.md`「ブラウザ版で戻れる地点を作りたい」。検査は `REF:tests/storage_idb.rs`（+7 件）と `REF:scripts/web-smoke.mjs`（保存・同名の拒否・復元・削除に加え、**版 1 の DB を用意して版 2 へ更新する**筋書きを別のブラウズコンテキストで追加）。**C（公開後の追随）**: `REF:scripts/release-matrix.py` に `published_display_files()` を追加し、`REF:README.md`・`REF:README.en.md`・`REF:docs/users/install.md` の「公開しました」の版と導入ガイド §3.2 のファイル名の例・`pip install novnow==<版>` を manifest の版から作る（`versioned_files()` に入れたので `--check` が落とし `--bump` が直す）。`REF:docs/script/reference.py` の検査 12 に `check_published_state()`（「**いまの状態（YYYY-MM-DD）**」の状態行を要求し、公開前の言い回しへ戻っていないかを見る。過去を説明する行は許す）。手順は `REF:docs/distribution.md` §6.1 の 1 表（公開表示ごとに正本・更新する人・検査）。**D（依存の週次監査）**: `REF:.github/workflows/dependency-audit.yml` は週次と手動で npm audit / cargo-deny を実行し、`REF:scripts/dependency-audit.py` が公開経路と開発経路を分ける。公開経路の high 以上は失敗し、指摘は `REF:scripts/action/dependency-audit-issue.sh` が週次 Issue に残す。Rust は `REF:deny.toml` で advisories を検査する。依存の更新は監査と別に、人が内容を確認して通常の PR で行う。検査は `REF:docs/script/reference.py` の検査 14 と `REF:docs/script/test_dependency_policy.py`。週次監査自体は継続し、更新 PR の自動作成はしない。
