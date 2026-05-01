# 更新履歴（日本語）

このページは ComiGo の過去の更新内容をバージョン順に整理したものです。GitHub Releases に記載されたリリースノートを元に、日本語の要約を補完しています。

## v1.2.29 リリース準備 - Unreleased

- バージョンを v1.2.29 に更新。
- リポジトリルートの既定エントリをトレイなし版に変更し、CLI、Linux サービス、Docker に適した構成にしました。
- Docker イメージは ./cmd/comi をビルドするように変更し、コンテナ内でシステムトレイを初期化しないようにしました。
- リリース前チェックとリリースコマンド確認用に make release-check と make release-commands を追加しました。

## [v1.2.28](https://github.com/yumenaka/comigo/releases/tag/v1.2.28) - 2026-04-27

- リバースプロキシ用のベースパスを指定する --base-path パラメータを追加しました。例: /some/path。
- 未指定の場合は従来どおりルートパスを使用します。
- Docker Compose の例でサブパス配下に ComiGo を配置する方法を示しました。

## [v1.2.26](https://github.com/yumenaka/comigo/releases/tag/v1.2.26) - 2026-04-26

- ブラウザだけでローカルファイルを読むオフラインモードを追加しました。
- ファイルをサーバーへアップロードする必要はなく、処理はブラウザ内で完結します。
- オフラインリーダーはポータブル HTML として保存でき、PWA としても利用できます。

## [v1.2.25](https://github.com/yumenaka/comigo/releases/tag/v1.2.25) - 2026-04-16

- スクロールモードの同期ページ送りを追加しました。
- 設定ページを改善しました。
- アップグレード方法: comi -u を実行します。

## [v1.2.24](https://github.com/yumenaka/comigo/releases/tag/v1.2.24) - 2026-03-25

- Terminal User Interface 1.0 を公開しました。
- ターミナル環境向けの対話的な起動体験を提供します。

## [v1.2.22](https://github.com/yumenaka/comigo/releases/tag/v1.2.22) - 2026-03-20

- バージョンチェック機能を追加しました。
- TUI インターフェースを追加しました。

## [v1.2.20](https://github.com/yumenaka/comigo/releases/tag/v1.2.20) - 2026-03-05

- 右側の設定パネルに書籍検索ボックスを追加しました。
- 大きな書庫でも目的の本を探しやすくなりました。

## [v1.2.19](https://github.com/yumenaka/comigo/releases/tag/v1.2.19) - 2026-02-25

- カスタムテーマに対応しました。
- macOS 版は DMG パッケージを提供するようになりました。

## [v1.2.18](https://github.com/yumenaka/comigo/releases/tag/v1.2.18) - 2026-02-14

- Web テーマを最適化しました。
- より自然な配色に調整しました。

## [v1.2.17](https://github.com/yumenaka/comigo/releases/tag/v1.2.17) - 2026-02-08

- 実験的機能としてリモート書庫に対応しました。
- SFTP と SMB のリモートディレクトリをサポートします。
- 例: sftp://user:pass@host:22/path、smb://guest@host:445/path。

## [v1.2.16](https://github.com/yumenaka/comigo/releases/tag/v1.2.16) - 2026-02-01

- Windows の右クリックメニューから新しい書庫を追加する際の問題を修正しました。
- 初期画面を改善しました。

## [v1.2.15](https://github.com/yumenaka/comigo/releases/tag/v1.2.15) - 2026-01-27

- サーバー設定ページを改善しました。
- 関連する設定項目をグループ化し、折りたたんで表示できるようにしました。

## [v1.2.13](https://github.com/yumenaka/comigo/releases/tag/v1.2.13) - 2026-01-24

- 手動でブックマークを追加できるようになりました。
- 閲覧履歴の管理画面を追加しました。
- アップロードページなどの操作性を改善しました。

## [v1.2.11](https://github.com/yumenaka/comigo/releases/tag/v1.2.11) - 2026-01-23

- 閲覧履歴画面を改善しました。
- EPUB 変換機能を追加しました。
- ZIP パッケージ機能を追加しました。

## [v1.2.10](https://github.com/yumenaka/comigo/releases/tag/v1.2.10) - 2026-01-22

- Web 上でリアルタイムログを表示できるようになりました。
- いくつかの軽微な問題を修正しました。

## [v1.2.9](https://github.com/yumenaka/comigo/releases/tag/v1.2.9) - 2026-01-20

- Web プレイヤーを追加しました。
- 音声と動画のオンライン再生に対応しました。

## [v1.2.8](https://github.com/yumenaka/comigo/releases/tag/v1.2.8) - 2026-01-19

- Windows アイコンを修正しました。
- Windows の書庫管理に関する問題を修正しました。

## [v1.2.6](https://github.com/yumenaka/comigo/releases/tag/v1.2.6) - 2026-01-14

- 環境変数による設定に対応しました。
- Docker イメージを追加しました。
- Debian パッケージを追加しました。

## [v1.2.4](https://github.com/yumenaka/comigo/releases/tag/v1.2.4) - 2026-01-12

- 書庫の手動スキャンを追加しました。
- 書籍数を表示するようにしました。
- ページ送り画面を改善しました。

## [v1.2.3](https://github.com/yumenaka/comigo/releases/tag/v1.2.3) - 2026-01-04

- プラグインシステムを追加しました。
- 自動ページ送り、自動スクロール、時計プラグインを内蔵しました。

## [v1.2.2](https://github.com/yumenaka/comigo/releases/tag/v1.2.2) - 2026-01-01

- 表紙画像をキャッシュし、ファイル数が多い場合の体験を改善しました。
- 動画ファイルのスキャンに関する不具合を修正しました。
- ワンクリックインストールスクリプトを改善し、中国本土向けの高速化オプションを追加しました。

## [v1.1.9](https://github.com/yumenaka/comigo/releases/tag/v1.1.9) - 2025-12-28

- 閲覧履歴を追加し、前回の続きから読みやすくしました。
- 書庫の定期自動スキャンを追加し、新しい本や変更を自動検出できるようにしました。
- UI スタイルを統一し、インストールスクリプト関連の問題を修正しました。

## [v1.1.7](https://github.com/yumenaka/comigo/releases/tag/v1.1.7) - 2025-12-15

- スキャン済みファイルをスキップし、バッチスキャンを高速化しました。
- ライブラリ削除時に対応する書籍データが残る問題を修正しました。

## [v1.1.6](https://github.com/yumenaka/comigo/releases/tag/v1.1.6) - 2025-12-08

- トレイアプリに対応しました。Windows は comigo.exe、macOS は Comigo.app です。
- Windows のトレイ機能で右クリックメニューの登録と削除に対応しました。
- Web のページ送りモードでマウスホイール操作に対応しました。

## [v1.1.4](https://github.com/yumenaka/comigo/releases/tag/v1.1.4) - 2025-11-12

- 読書進捗の自動保存と復元に対応しました。
- Tailscale リモート接続を内蔵し、デバイス間アクセスを簡単にしました。
- 複数書庫の分割表示、タブ間同期、隠しファイル処理、低速回線での表示を改善しました。

## [v1.0.3](https://github.com/yumenaka/comigo/releases/tag/v1.0.3) - 2025-05-06

- ページめくりモードを全面的に書き直し、スワイプページ送りと自動位置合わせを追加しました。
- 設定パネルを大幅に改善し、変更が即時反映されるようにしました。
- スクロールモードにショートカット、ページ分割読み込み、実験的な静的モードを追加しました。
- 技術スタックを Vue から HTMX + Alpine.js に移行し、スキャン関連の問題を多数修正しました。

## [v0.9.13](https://github.com/yumenaka/comigo/releases/tag/v0.9.13) - 2024-12-03

- 非 UTF-8 の Zip ファイルをスキャンするとクラッシュする問題を修正しました。

## [v0.9.12](https://github.com/yumenaka/comigo/releases/tag/v0.9.12) - 2024-12-01

- ファイル削除時に対応する書籍も同期して削除するようにしました。
- アップロード機能を作り直し、最初に利用可能な書庫へ保存するようにしました。
- Web の切り取り機能やページ番号表示などの不具合を修正しました。

## [v0.9.11.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.11.1) - 2024-08-25

- issue #40 を修正しました。
- EPUB の総ページ数認識問題を修正しました。

## [v0.9.10](https://github.com/yumenaka/comigo/releases/tag/v0.9.10) - 2024-08-18

- Comitia 版です。
- イベント展示向けの紹介とダウンロード情報を公開しました。

## [v0.9.9_fix](https://github.com/yumenaka/comigo/releases/tag/v0.9.9_fix) - 2024-08-12

- 書棚で書籍が完全に表示されない問題を修正しました。

## [v0.9.8beta2](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta2) - 2024-03-02

- ファイルアップロード後にアップロードフォルダーが再スキャンされない問題を修正しました。

## [v0.9.8beta1](https://github.com/yumenaka/comigo/releases/tag/v0.9.8beta1) - 2024-02-24

- 画像のみの PDF ファイルに対応しました。
- スクロールモードで無限スクロールまたはページ分割読み込みを選べるようになりました。

## [v0.9.7-1](https://github.com/yumenaka/comigo/releases/tag/v0.9.7-1) - 2024-01-10

- 書棚の最上位へ戻る際にボタンを余分に押す必要がある問題を修正しました。

## [v0.9.7](https://github.com/yumenaka/comigo/releases/tag/v0.9.7) - 2023-12-29

- 読書画面の上部または下部から次の話へ切り替えるクイックスイッチを追加しました。
- サーバー設定を改善し、設定ファイルをサーバーへ保存できるようにしました。
- UI とアイコンを改善し、ボタンツールチップの英語・日本語訳を追加しました。
- EPUB の並び順、前ページ戻り、comi --config、設定ページでパス追加後にスキャンするとクラッシュする問題を修正しました。

## [v0.9.5](https://github.com/yumenaka/comigo/releases/tag/v0.9.5) - 2023-09-15

- Web から書庫を追加し、サーバー設定を変更できるようにしました。
- いくつかの不具合を修正しました。
- ページ間マッチングを変更し、書棚へ戻ったときのスクロール位置を記憶するようにしました。

## [v0.9.4](https://github.com/yumenaka/comigo/releases/tag/v0.9.4) - 2023-07-20

- 設定のホットリロードを改善しました。
- ログインページの不具合を修正しました。

## [v0.9.3](https://github.com/yumenaka/comigo/releases/tag/v0.9.3) - 2023-07-18

- 書棚の並び替えに関する不具合を修正しました。

## [v0.9.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.2.1) - 2023-06-26

- 新しい書棚表示モードを追加しました。
- いくつかの不具合を修正しました。

## [v0.9.1](https://github.com/yumenaka/comigo/releases/tag/v0.9.1) - 2023-06-17

- 日本語環境でのエラーを修正しました。
- ユーザー名・パスワードログインを JWT 実装に変更しました。
- issue #25 の修正テスト版で、一部の新機能はまだ完全には実装されていません。

## [v0.9.0](https://github.com/yumenaka/comigo/releases/tag/v0.9.0) - 2022-12-13

- EPUB の OPF 設定を既定で読み取り、画像を並び替えるようにしました。
- スクロールモードでカスタム余白に対応しました。
- いくつかの不具合を修正しました。

## [v0.8.9](https://github.com/yumenaka/comigo/releases/tag/v0.8.9) - 2022-07-24

- デバイス間同期を追加し、スマートフォンをリモコンとして使えるようにしました。
- ファイルアップロードを追加しました。
- Windows の右クリックメニューを追加しました。
- スクロールモード、サーバー状態表示、右上ショートカットアイコンを改善しました。
- 書名表示を簡略化し、Linux 向けの問題を修正しました。

## [v0.8.2](https://github.com/yumenaka/comigo/releases/tag/v0.8.2) - 2022-06-16

- 設定画面にフルスクリーン切り替えボタンを追加しました。
- いくつかの不具合を修正しました。

## [v0.8.1](https://github.com/yumenaka/comigo/releases/tag/v0.8.1) - 2022-06-15

- 書籍と書棚の再ソートを追加し、ファイル名・更新日時・サイズで昇順/降順に並べ替えられるようにしました。
- SQLite データベースでスキャンデータを保存し、重複スキャンを避けられるようにしました。
- PDF や MP4 などをサポートしました。現在は主にブラウザで開きます。

## [v0.7.3](https://github.com/yumenaka/comigo/releases/tag/v0.7.3) - 2022-04-09

- Web UI に QR コードを追加し、設定領域を正方形にしました。
- GIF に対応しました。
- Web キャッシュ有効時にエッジカットや白黒化でエラーが出る問題を修正しました。

## [v0.7.2](https://github.com/yumenaka/comigo/releases/tag/v0.7.2) - 2022-04-04

- 読み込み済み画像のキャッシュを追加しました。
- 大量ファイルのスキャンや表示時にクラッシュする問題を修正しました。

## [v0.7.1](https://github.com/yumenaka/comigo/releases/tag/v0.7.1) - 2022-03-30

- 読書ロジックを最適化し、解凍処理を省略しました。
- 書棚を追加し、複数の本をオンラインで読めるようにしました。
- 自動エッジカット、白黒モード、背景色設定などを追加しました。
- Windows ARM64 ビルドを追加し、一部の不具合を修正しました。

## [v0.6.0](https://github.com/yumenaka/comigo/releases/tag/v0.6.0) - 2021-12-25

- Vue 3.0 にアップグレードしました。
- 見た目と使いやすさが向上しました。

## [v0.5.0](https://github.com/yumenaka/comigo/releases/tag/v0.5.0) - 2021-12-09

- 不具合を修正しました。
- より多くのシステムに対応しました。

## [v0.4.5](https://github.com/yumenaka/comigo/releases/tag/v0.4.5) - 2021-12-06

- 新しいメイドアイコンを追加しました。
-  .cbr と .cbz ファイルに対応しました。
- Zip ファイルのエンコーディングと画像の一時解凍フォルダーを指定できるようにしました。

## [v0.4.4](https://github.com/yumenaka/comigo/releases/tag/v0.4.4) - 2021-04-07

- 一時ファイルキャッシュ関連の設定を変更しました。

## [v0.4.3](https://github.com/yumenaka/comigo/releases/tag/v0.4.3) - 2021-02-17

- Web 側で読書テンプレートを選択できるようにしました。

## [v0.4.2](https://github.com/yumenaka/comigo/releases/tag/v0.4.2) - 2021-02-07

- いくつかのコマンドライン関連の問題を修正しました。

## [v0.4.1](https://github.com/yumenaka/comigo/releases/tag/v0.4.1) - 2021-01-27

- 国際化を追加し、中国語・日本語・英語に対応しました。
- スクロール、見開き、単ページ、スケッチなどの Web 読書テンプレートを追加しました。
- スレッド数を制限し、いくつかの不具合を修正しました。

## [v0.3.0](https://github.com/yumenaka/comigo/releases/tag/v0.3.0) - 2021-01-14

- コマンドライン表示を改善し、不具合を修正しました。
- 多言語対応を初期実装しました。
- Go を 1.16 beta に更新しました。

## [v0.2.3](https://github.com/yumenaka/comigo/releases/tag/v0.2.3) - 2020-10-23

- 画像解像度を既定でサーバー側で解析するようにしました。

## [v0.2.2](https://github.com/yumenaka/comigo/releases/tag/v0.2.2) - 2020-09-02

- Web 側で画像解像度を解析し、起動速度を改善しました。
- 画像解析速度を改善しました。
- 読書リンクのドメイン名をカスタマイズできるようにしました。

## [v0.2.1](https://github.com/yumenaka/comigo/releases/tag/v0.2.1) - 2020-08-16

- メンテナンス版です。

## [v0.2.0](https://github.com/yumenaka/comigo/releases/tag/v0.2.0) - 2020-08-15

- 初回リリースです。
