# 仕様駆動開発：実装

## 前提確認とspec特定
1. `.sdd/target-spec.txt` を読み込み、spec名を取得
2. `.sdd/specs/[spec名]/` ディレクトリが存在するか確認
3. `.sdd/rules/guardrail_spec.md` を読み込み、内容を理解し遵守


## ステアリング情報の読み込み
以下を必ず読み込む：
1. `.sdd/steering/product.md`
2. `.sdd/steering/tech.md`
3. `.sdd/steering/structure.md`

## ステップ1：spec文書の読み込み
対象specディレクトリ(`.sdd/specs/[spec名]/` )から以下を読み込み：
- requirements.md - 要件定義
- plan.md - 実行計画書
- design.md - 設計書
- progress.md - 進捗管理表

## ステップ2：実装実行

progress.md に列挙された完了になっていないタスクを順番に実装します。各タスクについて以下を徹底してください：

1. 作業の開始前には、ドキュメントを確認してから、必ず最新の主要なコードを読み込み理解して、現在の状況を直接確認すること。

2. ドキュメントを信用しすぎないこと。

3. 結果はprogress.md内にメモで明確に残し、progress.md を完了済みに更新します。タスクのスキップや任意抽出は行わず、全タスクを完遂することを前提に進めます。

## ステップ3：実装後の処理
すべてのタスクが完了したら、以下を実施します：
- テスト・Lint がすべて成功しているか確認
- 必要なドキュメントやコメントを更新
- 新たな仕様がある場合は `/sdd-archive` を実行して現在の仕様をクローズしてから、`.sdd/description.md` を更新して `/sdd-requirements` から再スタート

未解決のタスクや課題が残った場合は、その理由と次のアクションについて、`.sdd/specs/[spec名]/progress.md` に概要を書き、その上で `.sdd/specs/[spec名]/issues.md` に(未だなければ作成して) 詳細を記載し、必ず後続の実装で解消できるよう記録し、`.sdd/specs/[spec名]/issues.md`に加えた旨を教えて下さい。
