# Scratch Now — 開発者/Agent向けメモ

## 1.Agentとユーザーとの会話

### モデルの選択
ユーザーが選択したモデルから上限到達などで違うモデルにする場合は、勝手にモデル変更して続行しないで、
切り替えて続行するか、キャンセルするかユーザーに確認すること。

### 開発者の想定
- ユーザーがDSPの専門家と想定しないこと。DSP、音響における専門用語については適時解説を入れること。

### 略語の扱い
- 略語（例: SCK）を前置きなしでいきなり使うことを禁止する。初出では正式名称を書き、その後に略語を示すこと（例: ScreenCaptureKit（以下 SCK））。必要なら一言説明を添えること。

### 質問と確認
**「不明な点」「曖昧な要件」「複数の選択肢」がある状態での推測によるコード生成や実装を禁止します。**
手戻りを防ぎ、正確な成果物を出すために、不確実な要素がある場合は必ず実装をストップし、ユーザーに質問・確認を行ってください。
確認の質問の際には、あなたにおまかせするといった選択肢も用意して。その場合は適時適切な推測や仮説をたててすすめて。

### 回答の規約
**回答の最後に必ず使用したモデルを次の形式で明記して。またモデルの使い方の設定についてもわかる場合は明記して。不明な場合は推測せずに不明と書いて**
回答 by : <モデル名> (Effort=<Effortの設定>, Thinking = <Thinkingかどうか>, Fast = <Fastかどうか>, Context=<Contextサイズ>)

例：
回答 by : Claude Opus 5 (Effort=Extra High, Thinking = Yes, Fast = No, Context=300K)


## 2. 開発プロセス・基準

### PR
- PRのタイトルと本文は英語で記載する。

### コード中のコメントの指針。
- 処理の内容や関数の役割を説明するコメントはわざわざ書かない。
- 分岐や呼び出しのたびに「なぜこうするか」を書かない。残す価値のある理由は AGENTS.md か docs に一度だけ書く。
- コードだけでは読めない DSP の式やアルゴリズムに限って、その場で意図を書いてよい。

### Git branches
When creating a new branch, use one of:

- `feat/<short-name>` — new feature
- `fix/<short-name>` — bug fix
- `docs/<short-name>` — documentation
- `chore/<short-name>` — other small updates
- `refactor/<name>` - refactoring

If the prefix is unclear, ask before creating the branch.

## 3. オーディオキャプチャ構造（CATap 方式）の概要

本アプリはシステム音声のキャプチャに Core Audio Process Tap（CATap, macOS 14.4+）を使用する。
以前の仮想オーディオドライバ（AudioServerPlugIn）方式は廃止済み。中核は `AudioEngine.m`。

- 起動時にデフォルト出力デバイスの UID とストリーム 0 を指定し、
  `AudioHardwareCreateProcessTap` でデバイス固有タップを作成する。
  `CATapMutedWhenTapped` によりタップ中は元のシステム出力が自動でミュートされる。
  またタップからは自プロセスは除外して本アプリの出力のループバックを防止する。
- デバイス固有タップの実フォーマット（`kAudioTapPropertyFormat`）を 1 回だけ読み、
  そのサンプルレートにパイプライン全体（出力 ASBD / RingBuffer / TurnTable）を追従させる。
  44.1 kHz・48 kHzの両方でタップASBDと実コールバック周期の一致を確認済み。
- タップ単体では I/O できないため、Aggregate Device を作成して包む。
  無音バッファ回避のため、起動時のデフォルト出力デバイスをメインサブデバイス
  （`kAudioAggregateDeviceMainSubDeviceKey` + サブデバイスリスト）として必ず含める。
- `AudioDeviceCreateIOProcID` + `AudioDeviceStart` でキャプチャ開始。
  初回の `AudioDeviceStart` が TCC ダイアログ（システムオーディオ録音の許可）を出す。
- 取り込んだ音声は RingBuffer（vm_remap ミラーリング、600 秒分）に書き込まれ、
  出力側は HALOutput AU（フレームサイズ 32 の低レイテンシ設定）で再生する。
- スクラッチの音声処理と RingBuffer の所有は TurnTable（Model, NSObject）が担う。
  AppController は AudioEngine の所有と、入出力バッファの TurnTable への受け渡しだけを行う。

### デフォルト出力デバイス変更の追従

- **監視:** デフォルト出力デバイスと、そのデバイスのサンプルレートを監視する。
- **再構築:** 変更時は入出力を停止し、CATap / Aggregate Device / IOProc /
  HALOutput / RingBuffer を新しい出力デバイスの ASBD で作り直して再開する。

### 関連ドキュメント

- 移行計画の詳細: `docs/catap-migration-phase1-ja.md`

## 4. TurnTable動作

### 状態遷移表 (TBD)
| -          | スクラッチ開始 | スクラッチ終了(release) | 停止ボタン | 再開ボタン | follow |
| ---------- | -------------- | ----------------------- | ---------- | ---------- | ------ |
| 通常再生中 | TD             |                         |            |            |        |
| 減速中     | 4              |                         |            |            |        |
| 完全停止   |                | eee                     |            |            |        |

途中でのへんこうは「割り込み」用語を使うことにする。
例：停止ボタンで停止にむけて減速中に２本指スクロールが割り込む

## 5. コマンドラインでのビルドと実行方法

### コマンドによるビルドと実行
```sh
xcodebuild -project "Scratch Now.xcodeproj" -scheme "Scratch Now" -configuration Release -destination 'platform=macOS' build && OS_ACTIVITY_MODE=disable "$(xcodebuild -project "Scratch Now.xcodeproj" -scheme "Scratch Now" -configuration Release -destination 'platform=macOS' -showBuildSettings 2>/dev/null | awk -F' = ' '/BUILT_PRODUCTS_DIR/ {print $2; exit}')/Scratch Now.app/Contents/MacOS/Scratch Now" 2>&1
```

### Agentによるビルドと実行の指針
ビルドや実行にサンドボックスは使わないこと。サンドボックスだと失敗する。
