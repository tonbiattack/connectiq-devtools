# Connect IQ DevTools — 開発仕様書

- 状態: Draft / v0.1 MVP
- 作成日: 2026-12-27
- 対象: Windows 11、Garmin Connect IQ SDK（初期検証: 9.3.0）、Forerunner 165 Music（fr165m）
- 参考: [Station Hop](https://github.com/tonbiattack/station-hop) の実機開発メモ

## 1. 目的

Connect IQ アプリの開発・デバッグを、IDE や手動の USB 操作に依存せず、再現可能な CLI から行えるようにする。特に Data Field を標準アクティビティと共存させる際のシミュレータ操作、実機デプロイ、ログ回収、ビルド・テストの反復を短縮する。

人間だけでなく AI コーディングエージェントが実行結果を判定し、修正 → 再実行できることを重視する。Garmin SDK 自体の置き換えではない。

### 成功指標

- SDK の検出からビルド、シミュレータ起動、スクリーンショット保存まで標準手順を CLI で実行できる。
- 対応する MTP 実機の接続中、PRG 配置、ログ準備・回収を手動の Explorer 操作なしに行える。
- 正常/異常/未確認を終了コードと構造化結果で区別できる。
- Data Field で画面分割、GPS 未取得/取得、標準ランニングとの共存の検証結果を記録できる。
- 反復時間を計測し、Station Hop の手動手順との比較値を記録する（短縮率の保証はしない）。

## 2. スコープ・設計方針

| 優先度 | 対象 |
| --- | --- |
| P0 | CLI 基盤、SDK 検出、ビルド/テスト、Win32 メニュー操作、画面キャプチャ、MTP デプロイ、実機ログ |
| P1 | Activity/Position ダイアログ、Data Field レイアウト・GPS検証、診断/メモリレポート、CLI 結合シナリオ |
| P2 | 複数 SDK/機種の互換性拡張、配布・インストール改善、追加 OS の調査 |

非対象: 時計のファームウェア変更、Garmin Connect 同期・FIT 削除の自動化、任意の実機のリモートデバッグ、物理 USB 抜き差し不要の保証、Mac/Linux 対応の初期実装、駅データ等の Station Hop 固有ロジック。

## 3. 実装構成

初期実装は Windows PowerShell 5.1 を基準とし、PowerShell 7 on Windows も互換性を検証する。Win32 API は必要最小限の C# P/Invoke（Add-Type）、MTP は Windows Shell.Application COM を第一候補とする。STA 必須の処理は検出して案内または STA ワーカーに委譲。外部 SDK は既存インストールを利用し、同梱しない。

```text
ciq.ps1                     # 共通CLIディスパッチ
src/
  Core/                     # config、診断、結果、プロセス実行
  Sdk/                      # SDK/device discovery、build/test/run
  Simulator/                # Win32、menu、dialog、capture
  Device/                   # MTP、deploy、logs
  Report/                   # 計測・診断
tests/                      # Pester・mock・契約テスト
examples/                   # 最小の独自 Data Field サンプル
docs/
  SPEC.md
  compatibility.md          # SDK・OS・機種と実測結果
  troubleshooting.md
```

SDK / Win32 / MTP を独立したアダプターに分け、共通 CLI、ユニットテスト、SDK 更新対応から分離する。個別機種名、プロジェクトのディレクトリ構造、メニュー ID をコアに固定しない。

## 4. CLI 契約（案）

以下は実装予定の CLI であり、現時点では未実装。PowerShell から引数を安全に渡せることを確認する。

```powershell
.\ciq.ps1 doctor -Json
.\ciq.ps1 sdk list -Json
.\ciq.ps1 build -Project .\monkey.jungle -Device fr165m -Output .\out\App.prg -Profile debug
.\ciq.ps1 test -Project .\monkey.jungle -Device fr165m -Filter NavTest -Json
.\ciq.ps1 sim launch -Prg .\out\App.prg -Device fr165m
.\ciq.ps1 sim menu list -Json
.\ciq.ps1 sim menu invoke -Path 'File > View Memory'
.\ciq.ps1 sim screenshot -Output .\artifacts\screen.png
.\ciq.ps1 sim position -Latitude 35.58 -Longitude 139.64
.\ciq.ps1 sim activity -Type Running
.\ciq.ps1 sim layout -Fields 1
.\ciq.ps1 device list -Json
.\ciq.ps1 device deploy -Prg .\out\App.prg -DeviceId '<id>' -PrepareLog
.\ciq.ps1 device logs -DeviceId '<id>' -AppName App -Output .\artifacts\App.TXT
.\ciq.ps1 report -Device fr165m -Json
```

### 共通仕様

- SDK 優先順: 明示引数 > 環境変数 CIQ_SDK_HOME > 設定ファイル > 既存インストールの検出。複数候補が曖昧なら一覧を表示して停止する。developer key は外部パスから受け取り、秘密鍵そのものを保存・出力しない。
- 設定ファイル（ciqdevtools.json、任意）は project/device/output/sdkPath/developerKeyPath/timeoutSeconds 等を保持。引数で上書き可能。個人パス・キー・実機ログは Git 管理しない。
- 共通フラグ: -Json, -TimeoutSeconds（既定60、操作別に調整可能）。更新系は -WhatIf を実装。標準出力は JSON モード時に単一 JSON、診断は標準エラー。設定・引数・終了コードの仕様は README に記載。
- JSON 結果: schemaVersion, command, status, code, message, durationMs, data, warnings, artifacts。status は ok / error / partial。partial は処理できたが期待した状態を確認できない場合。
- 終了コード: 0=成功、1=処理失敗、2=設定/引数不正、3=SDK/実機/対象プロセス未検出、4=タイムアウト/検証未完了、5=未対応/要手動操作。SDK のネイティブ終了コードは data に保持。partial は必ず非ゼロ。
- リトライは上限・待機間隔を設定し、状態を再確認する。勝手な SDK ダウンロード、プロセス強制停止、時計再起動、リセット、ファイル削除をしない。

## 5. 機能要件

### F1 SDK とビルド
- SDK、monkeyc/monkeydo、必要な Java・デバイス定義・署名鍵の必要条件を検出。doctor では各確認項目の状態と解決方法を出す。
- CLI の引数は配列で安全に渡し、空白や日本語パスに対応。秘密値をログに出さない。
- build は指定された jungle/project と対象機種のみをビルドし、PRG の存在、サイズ、実行時間、標準出力/エラーを記録。
- debug / release / profiling を独立したビルドモードとして扱い、実 SDK の help と確認済み仕様に基づきフラグを選択する。ユーザーの実測メモにある -g/-r/-k を無条件で固定しない。未対応は明示する。
- test は SDK 対応のテスト PRG を作成しフィルタを渡して実行。失敗、SDK 起動失敗、テスト結果不明、0 件実行を成功扱いしない。結果・終了コード・実行時間をレポートする。

### F2 シミュレータ Win32 操作
- simulator プロセスとトップレベルウィンドウを PID/タイトルで識別。複数候補は選択指定を要求する。
- GetMenu/GetSubMenu/GetMenuItemID 等でメニュー階層と状態を列挙し、実行時に得たコマンド ID を WM_COMMAND 等で送信。座標クリックを標準手段にしない。メニューが無効/未検出なら失敗。
- メニュー名や ID 差異は互換アダプターに隔離。Station Hop の SDK 9.3.0 実測 ID（Save Screen Capture 5003、Kill App 6005、View Memory 6098、View Profiler 6162、Position 6167、GPS Quality 6048、Activity Select 6006、Activity Data 6170 等）は参考値であり、固定値の保証ではない。
- 起動完了をプロセスとウィンドウ状態で確認。起動コマンド終了だけでアプリ動作成功としない。Kill App/Reset は明示的な操作のみ。
- Screenshot は SDK メニューと保存ダイアログ等の検証済み手段を使い、指定パスで新しい画像の保存を確認する。既存ファイルの存在だけで成功にしない。
- Activity/Position/Layout のダイアログは所有 PID とコントロール ID/クラス名を照合して操作。対象や値の特定が不可能なら停止する。
- 設定値の入力成功と、アプリが実際に GPS を取得したことを区別する。画面分割は 1/2/3A/3B/4 を識別可能な引数にする（例: -Fields 3 -Variant A）。

### F3 実機デプロイ（MTP）
- Windows Shell.Application から接続済み MTP 機器と GARMIN/Apps を列挙。表示名だけでなく可能な識別子/パスを返し、曖昧な場合は選択必須。対応機種であることを診断する。
- 指定 PRG を GARMIN/Apps に配置。CopyHere は非同期として扱い、タイムアウトまで再列挙/サイズ確認し、取得可能なら読み戻しハッシュ検証する。検証できない配置は partial として報告。
- 既存同名 PRG は既定で拒否。上書きは明示フラグ。-WhatIf では対象ファイルと変更先のみ出す。別ファイルや活動履歴には触れない。
- 配置成功と時計上のアプリ起動成功は別状態。必要な場合は USB 抜き差し/再起動などの手動ステップを案内する。接続中断はエラーとして回復方法を提示。

### F4 実機ログ
- GARMIN/Apps/LOGS/<APPNAME>.TXT の事前作成を deploy -PrepareLog または専用 prepare コマンドで行う。APPNAME の対応関係をユーザー設定/PRG 名から確認し、大文字小文字・パスを扱う。既存ログは保持し勝手に初期化しない。
- logs コマンドは指定したログのみを PC へコピーし、サイズ、時刻（取得可能なら）、取得元、保存先を返す。ファイル未作成、空、更新なし、MTP 切断を区別する。
- ログに GPS 等が含まれる可能性があるため、自動アップロードしない。CIQ_LOG.YML は補助診断とし、アプリログの代替とみなさない。

### F5 Data Field・診断
- 公式 SDK や実機を利用する統合テストとして、独自の最小 Data Field を用意。アプリの有効性、レイアウト 1/2/3A/3B/4、GPS 待機・取得後、標準アクティビティ記録との共存を検証表にする。
- Simulator の Data Field 起動エラーや currentLocation が null になる事例は既知の環境依存として記録。公式サンプルで起こった過去の事例を一般化しない。実機なしに GPS 取得成功や記録互換を断言しない。
- compiler.json から対象機種のアプリ種別メモリ上限を取得し、確認済みのビルド出力を解析。コード/データ/合計と比率を表示する。PRG ファイルサイズと実行時ヒープは別指標。取得できない値は unknown。
- プロファイラ/メモリ画面の取得手段を検証し、対応可能な情報だけを JSON 化。時系列に実行時間・SDK バージョン・機種・結果・キャプチャを紐づける。

## 6. テストと受入

| レベル | 内容 |
| --- | --- |
| 単体 | SDK 検出/優先順位、引数構築、パス、JSON/終了コード、メニュー階層、ダイアログ対象判定、MTPの非同期/切断/上書き、レポート解析 |
| CI | Windows runner、Pester。SDK・実機不要のモックテストを必須にする。SDK や実機依存テストと区別する |
| SDK 実機なし | SDK 9.3.0 + fr165m で最小サンプルをビルド、テスト、画面保存。SDKがなければ skip と理由を記録 |
| 手動/HIL | 所有する Forerunner 165 Music で PRG 配置、ログ生成/回収、標準アクティビティのレイアウト・GPS・記録互換を確認。未実施は明記 |

互換表は OS、PowerShell、SDK、シミュレータ版、機種、確認日、機能、結果、再現手順を記録する。実測値のみ記載し、SDKの更新時も既存結果を上書きしない。

## 7. マイルストーン

- v0.1: F1〜F4 の P0、最小サンプル、CLI ガイド、Windows CI。実機で未確認の項目は明示する。
- v0.2: F5・Activity/Position/Layout 操作、診断レポート、E2E 統合手順。
- 以降: 対応機種/SDK の実測拡大、配布改善。利用実績を見て OS 拡張を判断。

## 8. 参考・検証事項

- [Connect IQ 開発者サイト](https://developer.garmin.com/connect-iq/)
- [Station Hop](https://github.com/tonbiattack/station-hop)（関連PR #20, #21, #23, #25, #26）
- Station Hop で観測した fr165m の Data Field 262144 bytes、Device App 786432 bytes、画面 390×390、ビルド時間約11/18秒は当該環境の記録。機種定義・SDKの実測から再取得する。
- SDK コマンドの正式なオプション、メニュー構造、実機ログの生成条件、各種 MTP 実装差は実装時に確認する。仕様書中の仮定と実行結果を混同しない。
