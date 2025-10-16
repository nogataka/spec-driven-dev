# {タスク名} 設計書
[要件を満たすための具体的な構成・振る舞い・データ設計を示します。]

## 1. 目的
[設計の意図と非目的を明確にし、要件との対応関係を示します。]

例）
要件 WE-01〜WE-04 を満たすため、タスクワークスペースおよびベースリポジトリのファイル閲覧機能をバックエンド／フロントエンド双方に追加する設計方針を定義する。本機能は読み取り専用であり、既存 RBAC と監査ログ基盤を流用して安全なアクセス経路を提供する。

## 2. 全体像
[主要コンポーネント、データフロー、依存関係を俯瞰図とともに示します。]

例）
```
React (TaskDetail内 WebEditorPanel)
   ├─ useFileTree(scope, taskId, path, cursor)
   ├─ useFileContent(scope, taskId, path)
   └─ ReadOnlyEditor (@uiw/react-codemirror)
            ↓ REST API
Express (/api/filesystem)
   ├─ GET /tree    → WorkspaceFileResolver.list()
   └─ GET /file    → WorkspaceFileResolver.read()
            ↓
DeploymentService.resolveWorkspacePath(scope, task)
            ↓
FilesystemService (既存)：listDirectory, readFile
```

## 3. バックエンド設計
[API/サービス/認可/例外/監査の方針とI/O制約を定義します。]

例）
### 3.1 ルーティング(例)
[公開エンドポイント、パラメータ、認可、レスポンス、代表エラーを定義します。]

例）
- 新規ファイル: `backend/server/src/routes/filesystem.ts` を拡張し、以下のエンドポイントを定義する。
  - `GET /api/filesystem/tree`
    - クエリ: `scope` (`task` or `base`), `taskId` (scope=task時), `path` (省略時は `/`), `cursor` (任意)。
    - 認可: `ensureProjectRole(ProjectRole.VIEWER)`、SuperAdmin は常に許可。
    - レスポンス: `FileTreePage`（nodes/cursor/parentPath）。
  - `GET /api/filesystem/file`
    - クエリ: `scope`, `taskId`, `path`（必須）、`encoding`（任意）。
    - 認可とレスポンスは上記に準じ、`FileContentPayload` を返す。
  - どちらも Zod スキーマでバリデーションを行い、無効な `scope` や `path` には 400 を返却する。

### 3.2 WorkspaceFileResolver(例)
[責務・入出力・主要ロジック・上限・想定例外を記述します。]

例）
- パス: `backend/services/src/services/filesystem/workspaceResolver.ts`。
- 責務:
  - `resolve(scope, taskId)` で基準ディレクトリを決定。
    - `scope=task`: DeploymentService からワークツリーパスを取得。
    - `scope=base`: プロジェクトのメインリポジトリパスを解決。
  - `list(path, cursor)` で `FilesystemService.listDirectory` を呼び出し、`DEFAULT_PAGE_LIMIT=100`・`MAX_PAGE_LIMIT=500` を上限にページングを実装。`hasVisibleChildren` でディレクトリの子要素有無を事前判定する。
  - `read(path)` でファイルを読み出し、メディアタイプ判定とサイズチェックを実施。1 MiB 超のテキスト要求は警告付きでバイナリ扱いに切り替え、4 MiB 超の Base64 ダウンロードは `FILE_TOO_LARGE` を返却してリンクのみ案内する。
  - `buildDownloadUrl` で `encoding=base64` を付与した自己参照リンクを生成し、ブラウザからのダウンロード導線とする。
- 監査ログ: `withAuditContext` を使用し `filesystem.web_editor` チャネルで記録。

### 3.3 既存サービスの拡張(例)
[変更点と後方互換、影響範囲、必要な設定/移行を明示します。]

例）
- `DeploymentService`
  - `resolveWorkspacePath({ projectId, taskId, scope })` を追加し、タスク／ベース双方の実ディレクトリを返す。`scope='task'` では既存ワークスペースの存在確認を行い、`scope='base'` ではプロジェクトの Git ルートを参照する。
- `FilesystemService`
  - 既存 `listDirectory` をラップしてページングできるよう、`WorkspaceFileResolver` 側で slicing を実装。`readFile` 補助関数を追加し、`fs.readFile` から Buffer を受け取る。

### 3.4 エラーハンドリング(例)
[エラー分類、HTTP ステータス、返却ペイロード、ログ方針を定義します。]

例）
- `TASK_NOT_FOUND`, `FORBIDDEN`, `PATH_NOT_DIRECTORY`, `PATH_OUTSIDE_ALLOWED`, `FILE_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE` を `code` として返却。
- HTTP ステータスはそれぞれ 404 / 403 / 400 / 403 / 413 / 415 を想定し、`error_data` に詳細を付与。ログは `logger.warn` で出力。

## 4. フロントエンド設計
[ディレクトリ構成、API クライアント、状態管理、UX の振る舞いを定義します。]

例）
### 4.1 フォルダ構成(例)
[主要ファイルの責務と依存関係を示します。]

例）
- 新規ディレクトリ: `frontend/src/features/web-editor/`
  - `components/FileTree.tsx`: 遅延ロードツリー（TanStack Query の `useInfiniteQuery` を利用）。
  - `components/ScopeSwitcher.tsx`: タスク／ベース切替トグル。
  - `components/ReadOnlyEditor.tsx`: `@uiw/react-codemirror` を使った viewer。
  - `hooks/useFileTree.ts`, `hooks/useFileContent.ts`: API 呼び出しとキャッシュ制御。
  - `index.ts`: TaskDetail から呼び出すエントリーポイント。

### 4.2 API クライアント(例)
[関数の引数/戻り値、エラー処理方針、型の所在を示します。]

例）
- `frontend/src/lib/api.ts` に `fileSystemApi` セクションを追加。
  ```ts
  const fileSystemApi = {
    listTree: (params: FileTreeParams) => client.get<FileTreePage>("/filesystem/tree", { params }),
    readFile: (params: FileContentParams) => client.get<FileContentPayload>("/filesystem/file", { params })
  };
  ```
- `shared/types.ts` に `FileTreeNode`, `FileTreePage`, `FileContentPayload` を追加し、Zod スキーマと整合。

### 4.3 UI 振る舞い(例)
[状態遷移、イベント、非同期制御、例外時の表示を定義します。]

例）
- TaskDetail 画面に `WebEditorPanel` を追加し、`scope` state と `selectedPath` state を保持。
- ツリー項目クリックで `selectedPath` を更新し、`useFileContent` が自動リフレッシュ。
- `mediaType==='binary'` の場合は CodeMirror を表示せず、ダウンロードリンクと注意メッセージを描画。4 MiB 超の Base64 要求ではトーストで警告しつつダウンロード導線を案内する。
- スコープ／選択パス／展開状態は React Query + Zustand で保持し、タブ切替や画面縮小後も状態が保持されるようメモリキャッシュする。
- API エラーは `toast.error` と空状態 UI で通知。`error_data.code` に応じた文言を定義（例: `FORBIDDEN` → 「閲覧権限がありません」, `FILE_TOO_LARGE` → 「4 MiB を超えるファイルはダウンロードのみ対応」）。

## 5. データモデル
[DTO/型定義を表形式で示し、意味・制約・対応要件を記載します。]

例）
| 型名 | フィールド | 説明 | 対応要件 |
|------|------------|------|----------|
| `FileTreeNode` | `name: string`, `path: string`, `type: 'file' | 'directory'`, `size: number | null`, `lastModified: string | null`, `hasChildren: boolean` | ツリー表示用ノード情報 | WE-01 |
| `FileTreePage` | `parentPath: string`, `nodes: FileTreeNode[]`, `cursor: string | null` | 遅延ロード用のページングレスポンス | WE-01, WE-04 |
| `FileContentPayload` | `path: string`, `mediaType: 'text' | 'binary' | 'unsupported'`, `encoding: 'utf-8' | 'base64' | null`, `content: string | null`, `downloadUrl: string | null`, `warnings: string[]` | エディター表示に必要なメタデータ | WE-02 |

## 6. テスト戦略
[主要シナリオ、境界/エラー、性能検証と自動化方針を記載します。]

例）
- **バックエンド**: `/api/filesystem/tree`・`/api/filesystem/file` のルートテストを作成し、権限・ページング・バイナリ応答を検証する。モックファイルシステムを用いたユニットテストも追加。
- **フロントエンド**: React Testing Library でツリー展開とエディター表示の基本動作をテスト。403/404/413 エラー時のトースト表示とフォールバック UI を自動検証する。
- **性能チェック**: 疑似大量ファイルリポジトリでの `listTree` 呼び出しに対し、応答時間を計測し進捗表に記録（WE-04）。

## 7. ログ・監査
[記録対象、粒度、保持/PII/トレーシング方針を定義します。]

例）
- すべての API 呼び出しで `withAuditContext` によりアクセスログを残す。
- 403/404/500 などのエラーは `logger.warn` / `logger.error` を使い原因を付帯情報と一緒に記録する。

## 8. オープンポイント
[未決事項、論点、次アクションと期限/責任者を記載します。]

例）
- ベースリポジトリの最新状態取得で Git fetch が必要か調査（必要なら DeploymentService に同期処理追加）。
- 1 MiB 超ファイルの閾値は運用と相談し調整（現在はテキストプレビュー 1 MiB、Base64 ダウンロード 4 MiB を上限とする）。
- 将来的な編集機能（差分適用）を見据えた API 拡張の余地をコメント化しておく。
