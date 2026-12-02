# Codex Notification

VS Code の公式 Codex IDE 拡張が入力待ちになったとき、または作業を終えたときに、Windows のデスクトップ通知で知らせる VS Code 拡張機能を開発・保守する。拡張機能の表示名は `Codex Notification`。GitHub と Visual Studio Marketplace での将来の公開を見据える。

## 作業対象と着手手順

- 対象は `Dropbox\www\studio\Codex-Notification` と、それに対応する `satsuki-thyme/Codex-Notification` のチェックアウト。`git rev-parse --show-toplevel` と `git status --short --branch` などで作業先、ブランチ、既存の変更を確認する。対象外の変更やステージ済みの差分を保全する。
- 入手できる最新の要件と直近の検証記録を読む。`MGMT.md`、`README.md`、`LICENSE`、`package.json`、ロックファイル、実装、テストが存在する場合は、依頼に関係する箇所を確認する。まだ存在しない構成やコマンドを前提にしない。
- 要望の原資料は `Dropbox\ai\ChatGPT\project\Codex-Notification\hope-cn.md`、ChatGPT 側の指示は同じフォルダの `instructions-cn.md`。作業先の対応は `Dropbox\ai\etc\sources.md` で確認する。資料にアクセスできない場合は、影響する判断を示し、確認済みの範囲で進める。
- 開発・運用は `Dropbox\ai\development-and-operations-model\idad-v1.md` の意図主導型AI開発（IDAD）に従う。依頼の目的と完了条件を確認し、現状調査、試作、実装、検証のうち必要な作業を進める。中断後は既存の変更と結果を確認し、未完了の作業から再開する。対応範囲や使い勝手を変える判断は影響を示してユーザーに確認する。
- 共通のファイル保全、外部転送、Git の運用は、適用される Codex 共通指示に従う。共通指示の管理元は `Dropbox\ai\ChatGPT\etc\AGENTS-base.md`。

## 通知の判定

| 種別 | 通知する状態 | 確認事項 |
|---|---|---|
| 入力待ち | Codex がユーザーに回答、選択、承認などを求め、実際に操作できる状態になった | 自動解決や回答済み・解除済みの要求を除く。応答本文だけで回答を求める場合は、実機で確認し、文末や疑問符だけで推定しない。信頼できる検出方法が確認できなければ、そのケースの扱いをユーザーと決める。 |
| 作業完了 | Codex の作業ターンが正常に終了した | 入力待ち、ツール呼び出しだけの終了、中断、エラーと区別する。通知の文言は確認できた状態を表し、依頼全体の成功を推定しない。 |

- 1 件の入力要求または作業ターンに対して該当する通知は 1 回とする。イベントの再受信、監視開始時の履歴、再起動時の再読込での再通知を防ぐ。別の要求・ターン・セッションはそれぞれ扱う。
- 通知には種別が分かる短い文言を使う。会話本文、実行コマンド、ファイルパス、認証情報は通知と診断ログに含めない。通知の成否にかかわらず Codex の処理と既存の承認フローが継続し、Windows の通知設定が適用されるようにする。

## 実装上の判断

1. 対象の Windows、VS Code、Codex IDE 拡張のバージョンと実行環境を確認する。最初に、既存の通知設定と公式に利用できる連携手段を調べる。入力待ちと作業完了ごとに、実際の VS Code セッションから取得できるイベントと取得条件を確かめる。CLI や新規の App Server プロセスでの観測は、その環境の結果として扱う。
2. イベント検出と Windows 通知送信を最小の試作で個別に確認してから接続する。公開された連携手段で片方しか確認できない場合は、確認済みの範囲、未対応のケース、選べる対応策を示す。内部 UI や非公開ログ・プロトコルを安定した依存先とみなさない。フックや設定を導入する場合は、承認や権限設定を変更せず、既存の設定と共存できる方法を選ぶ。ユーザーの環境を変更する前には同意を得る。
3. 依存関係、権限、常駐処理を必要な範囲に絞る。イベント取得、通知判定、通知送信を個別に検証できる形にし、拡張を無効化・再読込したときは登録した監視やリソースを解放する。対応バージョン、Insiders、WSL、Remote、クラウド実行の対応範囲は、利用環境と検証結果から判断する。

## 検証と報告

- 対象の変更に関係するビルド、型検査、lint、テストを、現行の `package.json` や CI 設定で確認したコマンドで実行する。判定ロジックには、対象イベントの認識、誤通知の抑止、重複抑止をカバーするテストを用いる。
- 通知機能の受け入れでは、Windows デスクトップ版 VS Code に公式 Codex IDE 拡張を入れ、実際の入力待ち、入力後の再開、正常終了を試す。通知を許可した環境で、VS Code が背面または最小化された状態でも Windows のデスクトップに表示され、種別と件数が期待どおりであることを確認する。VS Code 内の表示や Windows の通知センターへの履歴登録は個別に記録する。
- 変更に応じて中断・失敗・再起動・イベントの再受信・Windows 側での通知抑制を確認する。複数ウィンドウやリモート環境をサポートする場合は、別セッションとの混同と重複も確認する。実機が使えない場合は、手順と期待結果を残し、模擬・自動検証と実機検証の結果を区別する。
- 日本語で変更点、実行した検証と結果、未確認事項を報告する。通知を検証した場合は Windows、VS Code、Codex IDE 拡張のバージョンと再現条件を記録する。別セッションへ引き継ぐ場合は、完了済みの作業、次の作業、実行手順、完了条件を添える。

## 配布と公開

- 配布時は `README.md` に対応環境、導入・解除方法、通知の発火条件、Windows 側の通知設定、既知の制約を記載する。既存の `LICENSE` と必要な著作権表示を保全する。VSIX を生成する場合は同梱内容を確認し、Windows にインストールして通知を検証する。
- GitHub での公開、リリースの作成、Visual Studio Marketplace への掲載は、対象と公開範囲についてユーザーの明示的な指示を得て行う。リモートとブランチの対応は実際の設定と権限で確認する。

## 公式資料

- OpenAI の [Codex IDE 拡張](https://learn.chatgpt.com/docs/codex/ide)、[高度な設定](https://learn.chatgpt.com/docs/config-file/config-advanced)、[Hooks](https://learn.chatgpt.com/docs/hooks)、[App Server](https://learn.chatgpt.com/docs/app-server)
- VS Code の [Extension API](https://code.visualstudio.com/api/)、[Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host)、[拡張機能のパッケージ化と公開](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- Microsoft の [Windows 通知の概要](https://learn.microsoft.com/en-us/windows/apps/develop/notifications/)
