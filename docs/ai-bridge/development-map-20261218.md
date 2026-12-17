# AI開発マップ（2026-12-18 / ラウンド game-maintenance-20261218-01）

> 中央受付 gusk2020/ai-work-bridge の Issue #11 による読み取り点検の結果。**このファイルだけが追加物**で、ゲームコード・設定・セーブ・公開版は変更していない。
> 事実＝実際に確認した内容、疑い／提案＝未検証の推測として区別する。トークン削減などの効果は**実測していないため断定しない**。

## 次のAIが最初に読む最小情報
- 既定ブランチ `main` @ `c29213a`（2026-11-05, PR #40 マージ）。ゲーム名 Vind Ving（repo名は bird-flight-simulator のまま）。
- 未マージの開発: PR #44（claude/h9-slow-cruise-ui, Draft, H9: 低速巡航・◎位置編集・着地点2色・飛行ガイド・起動3画面, head `002cc6d`）。#45/#46 は kfm 連携の試作 Draft。#47 は中央受付の試験PR。
- **mainがH9を含まない**点に注意（最新開発＝mainとは限らない）。

## 所在と参照優先順
1. `README.md`（コンセプト）→ `docs/ROADMAP.md`（計画）→ `docs/AUDIT.md`（監査）
2. 直近の判断記録: `docs/H8B_SPOTS.md`, `H8C_LOOKAHEAD.md`, `H8D_CONFIRM.md`, `H8_STEER.md`, `H7_LANDING_ANALYSIS.md`, `H5/H6_PLAYTEST.md`（H番号が新しいほど新しい）
3. コード: `src/`（`main.ts` 425行, `flight.ts`, `autopilot.ts` ほか合計約4.4k行）、テスト `test/`（`all.ts`が集約、`sim.ts`、`browser.mjs`）、計測ツール `tools/`
4. `docs/` 内の `*.txt`, `h7_tables_*.md` は実測出力。通常は読まなくてよい。

## 保護すべきもの
- Pages: `pages.yml` が `main` への push で公開デプロイ。**mainへの直接pushは公開を起動する**。
- 公開済みURL名（repo名）を維持する方針（README記載）。セーブ用 localStorage キーは今回の検索では特定できず**未確認**。

## 確認できたリスク（事実）
- `main` の最新CI（run 41914795362, 2026-11-04）は **failure**: `browser (4)` シャード（`node test/browser.mjs --shard 4/8`）失敗、および `test` 集約ジョブ失敗。直前のrunは cancelled。再実行・原因調査は未実施。
- `playtest-build`/`playtest-publish` は手動実行（workflow_dispatch）のみ。

## 推奨（提案）
- 原因調査: browser shard 4 の失敗がflakyか実不具合かを、#44 を含めて別ラウンドで切り分ける。
- `docs/` が20近いファイルに増えているため、ROADMAP に「現行H番号と最新ドキュメント」の索引を足すと再読込が減る可能性（効果は未測定）。

## 計測の可否
- CI結果はGitHub Actions APIで取得可能。ゲーム内の保存復元試験の有無は未確認。

## 中央受付への参照
- 受付: https://github.com/gusk2020/ai-work-bridge （`docs/ROUTING-AND-SAFETY.md`、`docs/EXECUTION-METRICS.md`）
- 作業は ChatGPT での明示GO → 受付Issue → `ai-bridge-go` ラベル1回 → Claude 1回実行 → 最終コメント1件、の一往復。マージ・公開・削除・課金は個別承認が必要。

## 計測
- 本点検での使用量・トークン・費用は取得手段がなく**不明**（0ではない）。所要時間は受付Issueの最終コメントを参照。
