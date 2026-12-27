# 分析: mesh-drop

- 更新日: 2026-12-27
- 対象: `2f11cef`
- 結論: 受信側の入力検査とテストは厚い。一番の弱点は、パイプ受信・Web 画面・ディレクトリの再開が README のとおりに動かないこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要と現状は [README](../README.md) にあります。コードを読んで確かめたもので、動かしてはいません。直す前に、完了条件のテストを先に書いて再現させてください。

## 指針

- `--pipe` のときは stdout に転送データ以外を出さない。案内・進み具合・エラーは stderr に出す。
- 転送の中身は `internal/transfer/` で直し、`cmd/meshdrop/` と `internal/webui/` は薄く保つ。受信の振り分けは CLI 用(`quic.go` の `dispatchConn`)と Web 画面用(`listen.go` の `dispatchConnToDir`)の 2 か所にあるので、必ず両方を見る。
- `meta.go` の `Meta`・`ChunkMeta`・`ResumeState` と、`dir.go` の `assignChunks` は、送る側と受ける側が同じ前提で使う。変えるときは両側を同じ PR で直し、古い版の相手とつながるかを PR に書く。
- 受信側の検査(`SanitizeName`・`validateChunkRange`・`ensureWithinBase`・`refuseExisting`)は外さない。受信の道を足すときも同じ検査を通す。
- Go の版は `go.mod`・`.github/workflows/ci.yml`・`Dockerfile` を同じ PR でそろえる。CI が見比べるのは前の 2 つだけ。
- テストは同じ PR で足す。`go test ./...` と `go test -tags integration ./internal/transfer/...` の両方を通す。片方でしか動かないテストファイルがある。
- コードのコメントにある `#644` のような番号は、このリポの Issue や PR ではない(今の番号は 29 まで)。リンクとして追わず、コメントの文だけを読む。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 目的と構成 | 良い | 目的は P2P のファイル転送 1 つに絞られ、`internal/` は設定・暗号・探索・NAT 越え・転送・Web 画面の 6 つに分かれている。追跡ファイルは 137 個 |
| 正しさとテスト | 注意 | Go のコード 6,857 行に対しテスト 12,153 行、テスト関数 481 個。ただし、利用者から見た動き(`receive --pipe` コマンド全体の stdout、Web 画面から相手に届く名前、途中で切れたディレクトリの再開)を確かめるテストが見当たらない(R1〜R4)。再開のテストは 1 度 CI で落ちた(R5) |
| 運用と監視 | 注意 | テスト・Windows・統合テスト・既知の脆弱性・秘密の混入を PR で検査し、relay はメトリクスを出す。一方、配布の仕組みはあるのに公開したリリースが 1 つも無い(R6) |
| 進み方 | 良い | 直近 7 日のマージは 5 本、作成からマージまでの中央値は 0.5 時間(`metrics.csv` の 2026-12-27)。2026-11-16〜12-26 の CI の実行 100 件のうち、失敗は 1 件。open の PR は #17 の 1 本 |
| 文書 | 注意 | README は使い方と仕組みがまとまっている。ただし入手の手順が実物と違い(R6)、`docs/data-model.md` の型と `docs/implementation-guide.md` の「Noise のみに統一」は今のコードと合わない。`AGENTS.md` は見出し 1 行だけ |

補足: 改善点に入れなかった小さな点は次のとおり。

- `.github/workflows/benchmark.yml` の「Run benchmarks」は、`go test` の失敗が `tee` に隠れる書き方。すぐ上のステップと同じ `shell: bash` と `set -o pipefail` を足せば直る。
- `.github/workflows/lint.yml` は golangci-lint の `latest` を使う。版を固定する PR #17 が draft のまま残っている。
- `gofmt -l` は 12 ファイルを挙げる(テスト以外は `relay.go`・`errcount.go`・`meta.go` の 3 つ)。整形は CI で見ていない。
- `CHANGELOG.md` に 0.9.0 の節が無く、末尾の比較リンクは 0.7.0 で止まっている。
- Windows には `/dev/tty` が無いので、初めての相手を確かめる質問が出せないはず(推測)。`meshdrop trust` で先に登録する手順を README の Windows 向けに書くとよい。
- 既知の脆弱性の検査(govulncheck)が、PR の変更と関係なく CI を止めうる。#21 に残っている。

## 改善点

### R1 パイプ受信で、案内文を stdout に混ぜない

- 優先: 高
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: `meshdrop receive --pipe` は受けたデータを stdout に書く(`internal/transfer/pipe.go:144`)。同時に `cmd/meshdrop/main.go:213` が呼ぶ `discovery.Advertise` も、「Advertising as …」を stdout に出す(`internal/discovery/mdns.go:68`)。そのため README の `meshdrop receive --pipe | tar xzf -` には、先頭に文字が混ざる。`--relay` を付けた受信も、ペアリングコードなどを stdout に出す(`main.go:252`〜`267`)。送る側の NAT 越えは、すでに stderr に直してある(`main.go:703`)。今の `TestRoundTrip_PipeContent` は「送ったデータが含まれるか」だけを見るので、文字が混ざっても通る
- 直し方: `Advertise` の案内を stderr に出す。`receiveNAT` は、`pipe` のとき表示先を stderr に切り替える
- 完了条件: LAN と `--relay` の両方で、`receive --pipe` の stdout が送ったデータと 1 バイトも違わないことを確かめるテストが通る
- Issue: なし

### R2 Web 画面から送ったファイルを、元の名前で届ける

- 優先: 高
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: Web 画面は受け取ったファイルを `meshdrop-ui-<乱数>` という一時ファイルに置き(`internal/webui/server.go:430`)、そのパスを `SendProgress` に渡す(`server.go:487`)。相手に伝える名前はパスの末尾から作る(`internal/transfer/quic.go:482`)ので、相手には元の名前も拡張子も届かない。送った側の画面には元の名前が出るため、気づきにくい。ディレクトリの送信は名前を保つ
- 直し方: `SendProgress` に「相手に伝える名前」を渡せるようにし、検査済みの `safeFilename` を渡す。一時ファイルのパスに利用者の付けた名前を入れない今の決まり(`server.go` のコメント)は守る
- 完了条件: `/api/send` に `report.pdf` を送ると、受信側に `report.pdf` ができるテストが通る
- Issue: なし

### R3 Web 画面で受けたディレクトリを取り出せるようにする

- 優先: 高
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: `internal/transfer/listen.go:96` は、ディレクトリを受けたとき完了の知らせ(`cb`)を呼ばない。ダウンロードと履歴に載せるのはその知らせだけなので(`internal/webui/server.go:905`)、画面には何も出ない。受けた中身は一時ディレクトリにあり、終了時に消える(`server.go:280`)。送った側には成功と出る。受信の待ち受けに失敗したときのエラーも捨てている(`server.go:898`〜`905`)ので、44444 番が使用中だと、画面は動くのに何も受け取れない
- 直し方: 1 回の受信ごとに置き場所を分け、ディレクトリでも `cb` を呼ぶ。画面からは zip で渡す。待ち受けに失敗したら、画面と stderr に出す
- 完了条件: 2 ファイル入りのディレクトリを受けると、履歴に 1 件出て、ダウンロードした zip の中身が元と同じになるテストが通る。ポートが使用中のときにエラーが見える
- Issue: なし

### R4 途中で切れたディレクトリの転送を、続きから再開できるようにする

- 優先: 中
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: 受信側は、失敗すると一時ファイルを全部消す(`internal/transfer/dir.go:531`〜`544`)。最後の名前に変えるのは、全ファイルを検査し終えたあと(`dir.go:629`〜`660`)。再開の判定は最後の名前のファイルだけを見る(`quic.go` の `checkDirDone`)ので、通信が切れると次は最初からになる。README の「Resume」と CHANGELOG 0.5.0 の「Directory Transfer Resume」と合わない。今のテストは判定の関数だけを見ていて、途中で切った転送は試していない
- 直し方: 通信が切れたときは一時ファイルを残す。次の受信で、大きさとハッシュが合う一時ファイルを「完了済み」として送信側へ返す。全部そろうまで名前を変えない今の決まりは守る。ハッシュ不一致のときは、今までどおり消す
- 完了条件: 3 ファイルのうち 1 つを受け終えたところで接続を切り、もう一度送ると、そのファイルを送り直さずに終わるテストが通る
- Issue: なし

### R5 全部そろっている相手への再送が、失敗と出ることがあるのを直す

- 優先: 中
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: 2026-12-14 の Benchmark の実行で `TestRoundTrip_ResumeAfterReceiverError` が落ちた。ログは「resumed Send: chunk 0 open: Application error 0x0 (remote): done」。コードから考えられる流れは次のとおり(再現はしていない)。受信側に送るものが残っていないと、受信側は「完了済み」の一覧を返した直後に接続を閉じる。一覧が届く前に閉じると、送信側は空の一覧として扱い(`internal/transfer/quic.go:627`)、全部を送ろうとして失敗する。ファイルは正しく保存されている。ディレクトリの再送も同じ関数を通る
- 直し方: 受信側が閉じる前に、一覧が送信側に届いたことを確かめる。それが難しければ、0 バイトでない転送で一覧の前に正常終了(コード 0)を受けたときは、受信側の完了とみなす
- 完了条件: 一覧が届く前に正常終了する場面を作るテストが通り、`TestRoundTrip_ResumeAfterReceiverError` を `-race -count=200` で回して失敗が 0 回
- Issue: なし

### R6 入手の手順を、実際に配っている物に合わせる

- 優先: 中
- 観点: 文書
- 状態: 未着手
- 根拠: GitHub のリリースは 0 件なので、README と `docs/deploy.md` のダウンロードの URL は使えない。リリースを出しても README の手順は動かない。README は素のバイナリ `meshdrop-linux-amd64` を取りに行くが、`.goreleaser.yml` が作るのは圧縮ファイル。署名も、README は `checksums.txt.bundle` を求めるが、設定が作るのは証明書と署名の別々のファイル。CHANGELOG は 0.9.1 まで書かれている
- 直し方: README の URL を `docs/deploy.md` と同じ `.tar.gz` にし、署名の確かめ方を `.goreleaser.yml` の出力に合わせる。リリースを出すまでは、ソースからの導入を先に書く。版を出すかどうかは人が決める
- 完了条件: 最初のリリースのあと、README の手順をそのまま打つと、ダウンロード・署名の確認・`meshdrop version` が全部通る
- Issue: なし

### R7 relay の待ち時間を、表示と実際でそろえる

- 優先: 中
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: 受信側は「Waiting for sender (up to 60s)...」と出す(`cmd/meshdrop/main.go:261`)。relay は 30 秒で打ち切り、コードも消す(`internal/nat/relay.go:72` と `526`〜`533`)。受信側はやり直さずに終わる。人がコードを相手に伝えて打ち込む時間は 30 秒しか無い。`Rendezvous` のコメントも 60 秒のまま
- 直し方: 表示を `joinWaitTimeout` の値から作り、コメントも直す。時間切れのときは、新しいコードを取り直して待ち続けるか、もう一度打つコマンドを出す
- 完了条件: 表示の秒数が定数から作られ、時間切れのあとの動きを確かめるテストが通る
- Issue: なし

### R8 ディレクトリを送る前に、パスの区切りと一覧の大きさを整える

- 優先: 中
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: `internal/transfer/dir.go:103` は、OS の区切り文字のままパスを送る。Windows から Linux や macOS に送ると、`sub\file.txt` という名前のファイルが 1 つできる計算になる(実機では未確認)。また、受信側はファイルの一覧を 1 MiB までしか受けない(`meta.go:65`)。1 ファイルの情報は約 130 バイト(パス 30 文字のとき)なので、約 8,000 個で断られる。上限の 10 万個(`meta.go:71`)には届かない。送る側は、全ファイルのハッシュを計算し終えてから断られる
- 直し方: `WalkDir` で `filepath.ToSlash` を通し、受信側はファイルを開く前に `filepath.FromSlash` を通す。一覧の大きさは送る前に確かめ、超えたら「tar にして `--pipe` で送る」と案内する。上限を上げるかは別に決める
- 完了条件: Windows の CI で、送る一覧の区切りが `/` になるテストが通る。1 MiB を超える一覧は、接続する前に分かりやすいエラーで止まる
- Issue: なし

### R9 `--auth-token` を付けても Web 画面を開けるようにする

- 優先: 低
- 観点: 正しさとテスト
- 状態: 未着手
- 根拠: `meshdrop ui --auth-token` を付けると、画面のファイルも含む全部の応答に `Authorization` ヘッダーが要る(`internal/webui/server.go:298` と `794`〜`808`)。ブラウザで URL を開くときはこのヘッダーが付かず、`internal/webui/static/app.js` にもトークンを送る処理が無い。そのため、付けるとブラウザからは 401 しか見えず、使えるのは API だけになる
- 直し方: トークンの入力画面を足し、確かめたら `HttpOnly`・`SameSite=Strict` の Cookie を渡す。`Authorization` ヘッダーも今までどおり受ける。URL にトークンを入れる方法は、既存のテストが断っているので使わない
- 完了条件: トークンを入れるとピアの一覧と進み具合が見え、入れないと `/api/` は 401 のままになるテストが通る
- Issue: なし
