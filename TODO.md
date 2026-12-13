# prokishi の TODO

## prokishi（クライアント）

### macOS / Linux でのテスト

release.yml でクライアントを Windows / macOS / Linux 向けにビルドして配っているが、
実機で確認しているのは Windows だけ。macOS と Linux で次を確かめる。

- [ ] macOS: 配布物（`prokishi`）がそのまま起動できるか（署名していないので Gatekeeper に止められないか）
- [ ] macOS: ShogiHome にエンジンとして登録し、対局・検討ができるか
- [ ] Linux: 配布物が起動し、将棋ソフトにエンジンとして登録して使えるか
- [ ] 共通: `prokishi.ini` を実行ファイルと同じ場所から読むか。無いときに雛形がそこに作られるか
- [ ] 共通: `prokishi.log` が実行ファイルと同じ場所に出るか
- [ ] 共通: `prokishi version` でバージョンが出るか
- [ ] 共通: quit・強制終了・サーバ停止のそれぞれで、prokishi とサーバ側のエンジンがどうなるか

## prokishi-server

- [ ] Windows でファイルダイアログを取り消すと「cancelled by user」がエラーとして画面に出るはず（2026-12-13。ソースで確認・実機は未確認）。
  `AdminService.SelectEnginePath` と `SaveClientConfig` がダイアログのエラーをそのまま返し、フロントが `notify(String(e), 'error')` する。
  Wails（beta.26 でも v3.0.0 でも）は Windows だけ取り消しを `cancelled by user` のエラーで返すため。
  境目で `("", nil)` に揃える（ikkyoku の `_cmd/ikkyoku/dialog.go` と同じ形）
- [ ] `_cmd/prokishi-server/frontend` の `npm audit` が high を含む脆弱性を出す（2026-12-13。`nanoid`・`postcss`・`source-map-js`・`undici`・
  `@vitest/mocker` など。開発・テスト側のもの）。`npm audit fix` で上がるかを見て、上げたら `npm run build` と `npm test` を通す
