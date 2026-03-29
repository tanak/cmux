# Conflict Resolution Plan

- [x] `tasks/lessons.md` の有無を確認し、今回の競合解消に関係する注意点を反映する
- [x] `Sources/GhosttyTerminalView.swift` の競合を、vim copy mode の既存挙動と新 API 対応を両立する形で解消する
- [x] `ghostty.h` の競合を canonical header include 方針で解消する
- [x] `ghostty` サブモジュール競合を、必要な API と upstream 変更を落とさない形で解消する
- [x] 競合マーカーが消えていることと `git status` の競合状態が解消されていることを確認する
- [x] `./scripts/reload.sh --tag fix-vim-mode` を実行してビルド確認する

## Review

- 競合ファイルは `Sources/GhosttyTerminalView.swift`、`ghostty.h`、`ghostty` サブモジュールで、いずれも競合状態は解消済み。
- `Sources/GhosttyTerminalView.swift` は viewport cell/line range ベースの copy mode 改善を残しつつ、既存の `ghostty_surface_*_compat` 呼び出しを維持した。
- `ghostty.h` は bundled Ghostty の canonical C header を読む薄い bridge header に統一した。
- `ghostty` サブモジュールは upstream `3b684a085d40ec79e8a0ae863a4f2b48ed4dba74` を feature branch に merge し、最終参照は `5355a34a04385859f1225ac06c3fa6bddeaf3741` に更新した。
- `git diff --check` は成功し、leftover conflict marker は無い。
- `./scripts/reload.sh --tag fix-vim-mode` は実行したが失敗した。取得できた出力では `ghostty/macos` 側の `DockTilePlugin` target の `CompileSwift` / `SwiftCompile` で停止しており、今回の競合解消箇所そのもののエラー詳細までは標準出力に出ていない。
