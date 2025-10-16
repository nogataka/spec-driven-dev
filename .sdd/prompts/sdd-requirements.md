# 仕様駆動開発：要件定義

## ステップ1：前提確認
以下のファイルが存在することを確認：
- `.sdd/description.md` - 実装したい機能の説明
- `.sdd/steering/product.md`、`.sdd/steering/tech.md`、`.sdd/steering/structure.md` - ステアリング文書

存在しない場合は適切なエラーメッセージを表示。

## ステップ2：spec作成または特定
1. `.sdd/description.md` を読み込み、機能内容を理解
2. `.sdd/target-spec.txt` が存在するか確認：
   - 存在しない場合：
     - description.mdから適切なspec名を生成（例：memo-function）
     - `.sdd/specs/[spec名]/` ディレクトリを作成
     - `.sdd/target-spec.txt` にspec名を記録
   - 存在する場合：
     - 記載されているspec名のディレクトリが存在するか確認
     - 存在しなければエラーメッセージ表示

## ステップ3：ステアリング情報の読み込み
1. `.sdd/steering/product.md` - プロダクト概要
2. `.sdd/steering/tech.md` - 技術スタック
3. `.sdd/steering/structure.md` - プロジェクト構造

## ステップ4：要件定義書、設計書、実装計画書の作成
1. `.sdd/target-spec.txt` を読み込み、spec名を取得
2. 要件を管理しやすい単位でタスクに分解する
3. `.sdd/templates/requirements.md` `.sdd/templates/design.md` `.sdd/templates/plan.md` をコピー
4. 分解したタスクを基に、記載されている例を参考にして、`.sdd/specs/[spec名]/requirements.md` `.sdd/specs/[spec名]/design.md` `.sdd/specs/[spec名]/plan.md` という名称で要件定義書、設計書、実装計画書を新規作成
注意：例に記載されている内容は、あくまで記述するための例なので、今回のタスクとは関係ありません。

## ステップ5：タスクの進捗管理と進捗管理表の作成
1. `.sdd/target-spec.txt` を読み込み、spec名を取得
2. タスクごとに進捗がチェックしやすいように、進捗管理表は独立したファイルで作成して、作業が終わる毎に必ず進捗状況を更新反映する
3. 進捗管理表のタスク一覧と要件定義書の項目番号を必ず紐づけて、どのタスクIDがどの要件定義書の項目を実行するのかを簡単に分かるようにする
4. `.sdd/templates/progress.md` をコピーして、記載されている例を参考にして、`.sdd/specs/[spec名]/progress.md` という名称で進捗管理表を新規作成

## 完了確認
「ドキュメント生成完了。内容を確認したら `/sdd-implement` を実行してください。」
