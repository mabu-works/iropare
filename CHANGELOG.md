# 📜 更新履歴

更新履歴はこのファイルに記録します。

## v1.1.1（2026-12-09）

### 変更

- コード整形の基準を新設（`.editorconfig` / `.prettierrc.json`：インデント2スペース、LF、ダブルクォート、printWidth 100）し、全コードファイル（HTML/CSS/JS/JSON）に一貫適用。Windows 版（`windows/`）は `.prettierignore` で対象外とした。
- ディレクトリ構造を見直し、`style.css` → `css/style.css`、`app.js` → `js/app.js` へ移設（姉妹サイト amidaya / chibigame と同じ型に統一し、純粋ロジックの `js/color-core.js` と同じ階層に揃えた）。index.html・sw.js・package.json・テスト・ドキュメントの全参照を追随させ、公開URLは変更なし。
- Service Workerのキャッシュ名を iropare-v3 に更新。機能・挙動は v1.1.0 から変更なし。

## v1.1.0（2026-12-09）

### 変更

- HTMLをセマンティック構造（header/nav/main/section/footer、見出し階層、skip link）へ基礎から再設計。
- CSSをデザイントークン→ベース→レイアウト→コンポーネントの層構成で再設計。配色・雰囲気は維持し、グラデーション上の白文字はコントラスト比4.5:1以上になる濃色トークンへ分離。
- フッターをブランド＋説明＋ナビ構成に統一。テーマ切り替えボタンの表示を絵文字から文字ラベルへ変更（機能は同一）。
- Service Workerのキャッシュ名を iropare-v2 に更新。

## v1.0.0（2026-11-28）

### 追加

- コアロジック（色変換・パレット生成・色抽出の選色・お気に入りの整形）の単体テスト 29 件（`tests/`、node:test、依存なし）
- CI に手動実行（workflow_dispatch）と単体テストのステップを追加

### 変更

- 全リポジトリ作り直しの一環として、同一仕様のままゼロから再実装。バージョンを 1.0.0 にリセット（旧 Web 版は日付管理）
- 純粋ロジックを `js/color-core.js` に分離（挙動は同一）
- Service Worker のキャッシュ名を `iropare-v1` にリセット（旧コードは `iropare-v2`）
- Windows 版 exe は GitHub Release への添付をやめ、`windows/build.bat` / `build.sh` での各自ビルドに一本化
