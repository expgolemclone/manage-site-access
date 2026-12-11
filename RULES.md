# Rules

- userscript の変更を `main` へ push したら, 対象 commit で GitHub Release を公開する.
- release には `build.ps1` で生成した `dist/manage-site-access.user.js` を添付し, 公開 asset の一致を確認する.
- release tag は userscript の `@version` に `v` を付けたものとする. 既存 release は上書きせず, 次回 release では `@version` を更新する.