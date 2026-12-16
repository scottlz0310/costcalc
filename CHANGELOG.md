# CHANGELOG

このファイルはプロジェクトの変更履歴を記録します。  
形式は [Keep a Changelog](https://keepachangelog.com/ja/1.0.0/) に準拠し、バージョン管理は [Semantic Versioning](https://semver.org/lang/ja/) に従います。

---

## [Unreleased]

### Added

- 共有 lint（`scottlz0310/.github` の `workflow-lint` と `data-lint`）を、commit 時（lefthook）と CI に導入した。ワークフローの構文と意味、JSON / YAML の構文を検査する。
- `.gitattributes` を追加し、改行を LF に固定した（Windows の `core.autocrlf` で CRLF の作業ツリーになっても、リポジトリの内容は LF のまま）。`gradlew.bat` などのバッチファイルは、動作のため CRLF でチェックアウトする。

### Fixed

- GitHub Actions の CI・Release にジョブ単位の最小権限を明示し、Code scanning の権限未指定の指摘に対応。
- Codecov のアップロード認証を GitHub Actions の OIDC に移行し、アップロードを行うジョブにのみ `id-token: write` を付与。

### 変更
- `.gitignore` に `.env.*`（`.env.example` は除く）を追加し、`.env.production` などの環境変数ファイルを誤ってコミットしないようにした。
- pnpm の版を `package.json` の `packageManager` から `mise.toml` に移した。開発の準備に `mise install` が必要になる。CI は pnpm を使わないため変更なし。
- CodeQL を既定セットアップから詳細設定ワークフロー（`.github/workflows/codeql.yml`）へ移行し、`java-kotlin` は `:app:assembleDebug` の手動ビルドで解析、`actions` と `javascript-typescript` も継続解析する構成に変更 (#169)
- Release 最適化検証 CI のネイティブシンボル表検証を、抽出されたシンボルが存在する場合に照合する動的検証に改修。配布元でシンボルが削除された依存ライブラリ（DataStore 1.3.0 以降等）の更新時に CI が誤検知で失敗する問題を解消
- `renovate.json` の `extends` から、中央プリセットで解除済みの非推奨プリセット（`options/schedule`・`options/security`）への参照を削除した。スケジュール・待機期間・自動マージ等は中央側で既に解除されているため更新の挙動は変わらず、Dependency Dashboard の警告表示が消える。

### ドキュメント
- Release 最適化検証ドキュメントに、DataStore 1.3.0 でのネイティブシンボル削除と動的 CI 検証の仕様、および Play Console のエッジ ツー エッジ指摘 2 件（#135）の調査結果と許容根拠を追記

---

## [1.3.2] - 2026-10-22

### 変更
- Android UI テスト CI の API 37.0 を必須化。複数回の実成功が確認されたため、暫定運用のローカル検証スクリプト（`scripts/run-ui-tests-local.ps1`）を廃止 (#101)
- 週次 UI テスト CI でランナー標準の Command-line Tools バージョンを検査し、22.0 以上への更新を自己検知して #127 に通知するスクリプトを追加 (#127)

### ドキュメント
- API 37 CI 調査資料に上流 runner-images の Command-line Tools 22.0 更新 PR（#14676）のリンクを追加 (#127)

### 修正
- Release AAB に抽出可能なネイティブシンボル表（DataStore の4 ABI分）を同梱し、CI で検証。シンボル削除済みの依存ライブラリの制約を文書化 (#124)
- Android UI テスト CI の Command-line Tools を 22.0 に更新し、API 37.0 の AVD が `android-0` と誤認される問題を防止。テスト前に AVD target を確認し、設定を診断 artifact に保存 (#101)

---

## [1.3.1] - 2026-10-16

### 修正
- Release ビルドの R8 によるコード最適化・難読化とリソース圧縮を有効化し、Compose・DataStore・Hilt の過剰な keep 指定を整理 (#119)
- Android 14 以下でも `enableEdgeToEdge()` でシステムバーの背後まで描画し、端末のライト／ダークモードに関わらず両システムバーのアイコンを濃色に統一 (#120)

---

## [1.3.0] - 2026-10-16

### 追加
- CI に Android Lint (`:app:lintDebug`) ジョブを追加 (#77)
- `renovate.json` に `options/android-sdk` プリセットを追加し、`compileSdk` / `targetSdk` の更新 PR を提案させる (#77)
- テーマアイコン用のモノクロアイコン `ic_launcher_monochrome.xml` を追加 (#77)
- Compose UI テスト（`app/src/androidTest`）を新設 (#77)
  - 3 画面（単価比較 / 切手 / 設定）のボトムナビ遷移と、テキストがステータスバー・ナビゲーションバーと重ならないことを検証
  - Hilt テスト用ランナー `HiltTestRunner` を追加し、`testInstrumentationRunner` を差し替え
  - `compose-ui-test-junit4` / `hilt-android-testing` / `androidx.test` 系を追加。`espresso-core` は API 37 で廃止された隠し API を呼ぶ 3.5.0 を避けるため 3.7.0 に固定
- `android-ui-tests.yml` を追加。API 36 を必須、API 37 を非必須で併走（`app/**` 等の変更を含む PR と手動実行）(#77, #101)
  - Linux CI の API 37 エミュレータは surfaceflinger 等が abort して不安定なため非必須（原因・証跡・戻す条件は #101）
  - エミュレータ不安定時に AGP がテスト 0 件のまま成功終了する問題を防ぐため、`.github/scripts/run-ui-tests.sh` が結果 XML の件数で判定し、未実行なら再試行する
  - 原因調査用に連続 logcat・dropbox・試行別の状態を `ui-test-diagnostics` として artifact に保存
- `android-ui-tests.yml` を週次（毎週月曜 03:00 JST）でも実行し、非必須の API 37 が全件成功したら #101 に通知する (#101)
  - 上流のエミュレータ修正で API 37 が安定したことを自動で検知し、必須化の判断につなげる。通知の重複投稿を防ぐ `.github/scripts/notify-api37-green.sh` と、その分岐テストを追加し CI で実行
- Codecov を導入し、ユニットテストのカバレッジを可視化 (#99)
  - `debug` ビルドで `enableUnitTestCoverage` を有効化し、`ci.yml` で `createDebugUnitTestCoverageReport` を実行して `codecov/codecov-action` で送信
  - `codecov.yml` は導入直後のため informational（閾値による CI 失敗なし）。Hilt / Dagger の生成コードは計測から除外
  - アップロードの失敗では CI を落とさない（`fail_ci_if_error: false`）。UI テスト（androidTest）のカバレッジは対象外
- ローカルの API 37 エミュレータで UI テストを実行する `scripts/run-ui-tests-local.ps1` を追加 (#77, #101)
  - Linux CI で API 37 を検証できない間の、`targetSdk` 引き上げ PR の検証手段。システムイメージの取得・AVD の作成・エミュレータの起動と停止まで自動化
  - 結果を HEAD の commit status `ui-test/api37-local` として PR に記録。AGP がテスト 0 件で成功終了する問題に備え、結果 XML の件数で判定
- メインメニュー画面（`MenuScreen`）を新設 (#81)
  - 起動時にメニューを表示し、各計算機能をカードで選んで開く。機能の定義（`ToolFeature`）を一覧にして、新しい機能を追加しやすくした
  - 設定はメニュー右上の ⚙️ から開く
- メニューにグラフィックを追加 (#81)
  - ヘッダーに、メニュー専用のバナーを表示。`assets/menu-banner.jpg`（Play ストア用の `assets/feature-graphic.jpg` とは別原画）から `scripts/generate_menu_banner.mjs`（`pnpm gen-menu-banner`）で `drawable-nodpi/menu_banner.webp` に変換する
  - 各機能のカードに、透過 WebP の円形バッジイラスト（`drawable-nodpi/menu_unit_price.webp`・`menu_stamps.webp`）を表示。`ToolFeature` の `icon` を `graphicRes` に置き換え、新しい機能はイラストを添えて追加する
- ストア掲載用に、新しい UI（メニュー・単価比較・切手・設定）のスクリーンショットを追加 (#112)
  - `StoreScreenshotsTest`（`androidTest`）が、画面の状態をセットして撮影する。通常のテスト実行では何もせずに成功し、`captureScreenshots=true` を渡したときだけ撮影する。システムバーを除いた、アプリの画面だけを保存する
  - `assets/screenshot/v1.3/` に追加。`scripts/generate_play_assets.mjs` が、版ごとのディレクトリを 9:16（1440×2560）へ整形する。v1.2.0 用の元画像は、公開済みのリリースノートが参照しているため、変更しない
  - 撮り直し方と、入稿する 5 枚の構成は、`docs/play-store-listing.md` に記載。Play Console への入稿は手作業

### 変更
- `versionCode` を 5 へ、`versionName` を `1.3.0` へ更新
- ナビゲーションをボトムナビからハブ＆スポーク型へ移行 (#81)
  - ボトムナビを廃止し、各画面に戻るボタン付きの TopAppBar を追加。起動時の表示が単価比較からメニューに変わる
  - 単価比較の入力は保存されないため、ViewModel を Activity にスコープし、メニューへ戻っても残る挙動を維持
  - UI テストをメニュー経由の遷移に書き換え、戻る操作と入力の保持のテストを追加
- `targetSdk` を 36 から 37 に引き上げ (#77)
  - Android 17 を対象とするアプリの挙動変更（`MessageQueue` のリフレクション・`static final` フィールドへの書き込み・CJKV 入力のアクセシビリティ）に対し、API 37 エミュレータ上でアプリの起動・3 画面の表示と遷移・システムバーとの非重なり（UI テスト 6 件）とユニットテスト 42 件が通ることを確認。カメラ・OCR は実機未検証
- Android Lint の `OldTargetApi` / `ExpiredTargetSdkVersion` を error に昇格 (#77)
  - 既定の Warning では `targetSdk` が古くなっても CI が落ちない。新しい Android API が出ると CI（Android Lint）が赤くなり、引き上げの検証を促す
- minSdk = 26 で使われないレガシーのランチャーアイコン PNG（`ic_launcher.png` / `ic_launcher_round.png`）を削除
  - アイコンは全密度で、アダプティブアイコンの XML（`mipmap-anydpi`）に解決されており、PNG は実際には使われていなかった
  - XML と PNG の併存は `IconXmlAndPng` の警告になる（新しい画像リソースの追加を契機に lint が検出する）。`scripts/generate_icons.mjs` も PNG を生成しないよう変更
- ktlint の版の定義を、リポジトリ直下の `.ktlint-version` の 1 か所にまとめた (#109)
  - CI とローカルで版が食い違い（CI 1.8.0・ローカル 1.5.0）、ローカルでは通るのに CI で落ちていた。CI も、ローカルの pre-commit（lefthook）も、同じ `scripts/ktlint.sh` を使う。必要なら `scripts/install-ktlint.sh` でインストールし、**PATH ではなくインストール先のバイナリを実行する**（PATH の前方に別の版があっても、版が食い違わない）
  - ダウンロードしたバイナリは、GitHub のリリースアセットの digest（SHA-256）と実行時に照合する（版の更新で SHA を手で書き換えない）。`jq` が必要
  - Renovate が `.ktlint-version` を追従する。以前の `ci.yml` の `# renovate:` コメントは機能していなかった（renovate-config#283）。検出ルールは renovate-config の `languages/android` にあり、`renovate.json` にはローカル定義を持たない（renovate-config#284）
  - インストールスクリプトとラッパーの分岐テストを追加し、CI で実行

### 修正
- ステータスバーのアイコンが白く、ライトな背景に重なって読みにくい問題を修正 (#107)
  - 画面はライト配色のみだが、ウィンドウのテーマに `windowLightStatusBar` の指定が無く、アイコンが白（ダーク用）になっていた。実機の v1.2.0 でも起きていた
  - テーマで常に濃いアイコンにし、端末のライト／ダークの両モードで読めることを確認。UI テスト（`StatusBarAppearanceTest`）を追加
- Play 公開後の実態に合わせてドキュメントを更新
  - `docs/play-store-listing.md`: グラフィック素材の状態、プライバシーポリシー URL（末尾スラッシュ付き）、リリース手順を実績に置き換え
  - `README.md` / `USAGE.md`: 配布先の「現在準備中」を Google Play へのリンクに更新
  - `CHANGELOG.md`: 次のリリース用の雛形コメントを `[1.3.0]` に更新
- CameraX の実験的 API 利用箇所に `@OptIn` を付与し、`UnsafeOptInUsageError` 15 件を解消 (#77)
- 未使用リソース（`ic_launcher_background` / `ic_launcher_foreground` / `label_total` / `label_diff`）を削除 (#77)
- `mipmap-anydpi-v26` を `mipmap-anydpi` へ改名（`minSdk = 26` のため修飾が不要）。`generate_icons.mjs` の出力先と monochrome 参照も追随 (#77)

---

## [1.2.0] - 2026-09-06

**Google Play での初回リリース。** 公式配布を Google Play 一本に切り替え、`applicationId` を移行した。

### 追加
- Google Play 掲載用の原稿を `docs/` に追加 (#73)
  - `docs/privacy-policy.md` — プライバシーポリシー。GitHub Pages で `https://scottlz0310.github.io/costcalc/privacy-policy/` として公開する
  - `docs/play-store-listing.md` — ストア掲載文・データセーフティ申告・コンテンツレーティング・素材チェックリスト
- `docs/` を GitHub Pages で配信する設定（`_config.yml` / `index.md`）(#73)
- `scripts/generate_play_assets.mjs` — Play の要求仕様に合わせて素材を変換する (#73)
  - スクリーンショットは撮影元の 1096×2560 が「長辺は短辺の2倍以内」を満たさないため、システムナビゲーションバーを除いて 9:16（1440×2560）へ整形する
  - フィーチャーグラフィックを 1024×500 へ
- `pnpm-lock.yaml` を追跡対象に追加し、`packageManager` で pnpm 11.25.0 を固定 (#73)
- lefthook を `devDependencies` で管理し、`pnpm install` の `prepare` でフック登録まで完了させる (#73)
- `pnpm-workspace.yaml` の `allowBuilds` で lefthook のビルドスクリプトを明示的に拒否 (#73)
  - pnpm 11 は `strictDepBuilds` が既定 true のため、未定義だと `pnpm install --frozen-lockfile` が終了コード 1 で失敗する

### 破壊的変更
- `applicationId` を `com.example.shoptools` から `io.github.scottlz0310.shoptools` へ変更 (#73)
  - **既存インストールは自動更新されない。** Android は `applicationId` が異なるアプリを別アプリとして扱うため、更新するには一度アンインストールしてから再インストールする必要がある
  - `namespace` と Kotlin の `package` も同じ名前空間へ統一

### 変更
- アプリ名を `ShopTools` から `お買い物計算ツール` へ変更 (#73)
  - Play 掲載にあたり、日本語話者に機能が伝わる名前にする。ランチャー表示名とストア掲載名を揃える
  - コード上の識別子（`ShopToolsApp` / `ShopToolsTheme` / `Theme.ShopTools`）はコード名として維持する
- `versionCode` を 4 へ、`versionName` を `1.2.0` へ更新 (#73)
- 公式配布を Google Play 一本に変更 (#73)
  - GitHub Releases への APK 添付を廃止。タグ push では Play アップロード用の AAB を生成し、Actions artifact としてのみ保持する（retention 7日）
  - GitHub Release の draft 作成はリリースノート用に継続するが、バイナリは添付しない
  - main push での debug APK artifact 公開を廃止（ビルド検証としての `assembleDebug` は継続）
- release 署名鍵を再作成 (#73)
  - 旧鍵は GitHub Actions secrets にしか存在せず読み出し不可のため実質失われていた
  - 新しい鍵は Play へアップロードする AAB のアップロード鍵として使う
- `compileSdk` を 36 → 37 に引き上げ（`androidx.core:core-ktx 1.19.0` の要件に対応）
- Dagger/Hilt 2.60 の生成 Java ソースが参照する `error_prone_annotations` を `compileOnly` 依存として明示し、推移依存への暗黙依存を解消
- Renovate に Node.js / pnpm / lefthook のプリセットを追加 (#73)
  - ロックファイルの追跡により npm エコシステムが対象になったため。`options/automerge` は required status checks でゲートできないため採用しない

---

## [1.1.1] - 2026-06-02

### 変更
- CI ワークフローを整備: `ci.yml`（全ブランチ push + PR → テスト + ktlint）と `release.yml`（main push → debug APK、タグ push → release APK + GitHub Release draft）に分離

---

## [1.1.0] - 2026-06-02

### 追加
- 単価比較：カメラ OCR によるフィールド自動入力（AR タップ方式）(#35)
  - `ProductRowEditor` に「カメラで入力」ボタンを追加
  - CameraX + ML Kit Text Recognition Japanese（オフライン）で値札をリアルタイム認識
  - ステップ式 UI（① 価格 → ② 内容量＋単位 → ③ 入数）で候補チップをタップして確定
  - confidence 0.5 以上を候補表示、0.75 以上を強調（黄色ボーダー）
  - 価格候補スコアリング（周辺語 ¥/円/税込、画面中央付近を加点）
  - ② パース失敗時はエラーメッセージを表示し手入力を促す
  - 「最初から」「スキップ」「閉じる」でミスリカバリー、閉じると手入力値を保持
  - `UnitPriceViewModel` を NavGraph スコープで共有（Activity-scoped 昇格なし）
  - `TextParser`（純粋ロジック）の JUnit テスト 19 ケースを追加
- Android SDK セットアップ手順を README.md に追加（Android Studio なし・cmdline-tools のみでビルド可能）
- `lefthook.yml` 導入: pre-push で `./gradlew :app:testDebugUnitTest` を実行し push 前ゲートとする (#33)

### 変更
- カメラ OCR を真の AR オーバーレイ実装に刷新 (#39)
  - `LazyRow` チップを廃止し、値札上のバウンディングボックスに半透明チップを Canvas 描画
  - `OcrScoreAccumulator`（Android 非依存）: フレーム横断スコア収束ロジック（検出→加算、非検出→減衰、閾値未満→削除）
  - `OcrCoordinateMapper`: `ImageProxyTransformFactory` + `PreviewView.getOutputTransform()` + `CoordinateTransform.mapRect()` で画像座標→View座標変換
  - `OcrRect` / `OcrRectF`: プラットフォーム非依存の座標型（`OcrScoreAccumulator` が Android 非依存であるための基盤）
  - `PreviewView.ImplementationMode.COMPATIBLE` に固定し座標変換の精度を確保
  - `CandidateKey`（step + normalizedText + regionBucket）で同一候補を跨フレームで識別
  - `OcrScoreAccumulatorTest`: 9 ケース追加（スコア蓄積・上限・減衰・削除・表示閾値・regionBucket・reset・ソート・正規化）
- `hiltViewModel` を `hilt-lifecycle-viewmodel-compose:1.3.0` の新パッケージに移行 (#37)
  - `androidx.hilt.navigation.compose.hiltViewModel` → `androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel`
  - `MainActivity.kt` の deprecated 警告を解消

### 修正
- AR オーバーレイ: `pointerInput(candidates)` を `pointerInput(Unit)` + `rememberUpdatedState` に変更し、OCR フレーム更新によるジェスチャー検出コルーチン再起動でタップが消失するバグを修正 (#42)
- AR オーバーレイ: `viewTransformRef` (AtomicReference) を廃止し、アナライザースレッドで `inputTransform` を取得・メインスレッドで `previewView.outputTransform` を直接参照する方式に変更（StateFlow 等値チェックによる recomposition スキップで変換が null 固定になるバグを修正）(#42)
- AR オーバーレイ: QUANTITY/COUNT ステップの `regionBucket=0` 固定化でカメラ微動による `CandidateKey` 分散を解消 (#42)
- `TextParser`: 価格候補抽出時に直前文字が ASCII 英字またはドットの場合を除外し、`900m2` → `2` 等の OCR ノイズ偽陽性を低減 (#42)
- `TextParser`: `QUANTITY_REGEX` を IGNORE_CASE 化し `QUANTITY_REGEX_NOISY_ML` を追加（`㎖` が `m2`/`m!`/`m&` 等に誤読された場合の noisy fallback）、`OCR_O_FOR_ZERO` で `O→0` 補正 (#42)
- `TextParser`: `UNIT_SUFFIXES` の suffix 判定を `ignoreCase=true` に変更し大文字 OCR 結果の価格候補混入を防止 (#42)
- `TextParser`: `QUANTITY_REGEX_NOISY_ML` に `(?![a-zA-Z])` 否定先読みを追加し `500mg`/`900mAh` 等の非 mL 単位の誤マッチを防止 (#42)

---

## [1.0.0] - 2026-02-22

### 追加
- 単価比較機能：商品名・価格・内容量・入数を入力して最安値を自動判定
- 切手組み合わせ機能：手持ちの切手在庫から目標金額を達成する組み合わせを提案
- 設定機能：フォントサイズのプリセット切り替え（標準・大・特大）、桁区切り表示の ON/OFF
- 切手在庫の永続化（DataStore - アプリ終了後もデータを保持）
- 最終行のごみ箱ボタンをクリアボタンとして機能（入力欄が消えない）
- 署名付きリリース APK ビルド環境（GitHub Actions CI）
- アプリアイコン（ShopTools デザイン）

### 修正
- 日本語IME（すみれキーボード等）での入力改善：`singleLine=true` → `maxLines=1` に変更

---

<!-- 次のリリースはここに追加 -->
<!-- ## [1.4.0] - YYYY-MM-DD -->
