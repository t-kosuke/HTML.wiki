## Webの基礎知識

### HTTP, HTTPSプロトコル（重要度：8）
* HTTP, HTTPS, SSL/TLS
* リクエストメソッド（GET, POST, HEAD, PUT, DELETEなど）
* URI, URL
* ステータスコード, リダイレクト
* HTTP Header Fields（Accept, Authorization, Cache-Control, Content-Language, Expiresなど）
* Basic認証、Digest認証
* HTTP cookie

### HTMLの書式（重要度：9）
* 文書型宣言
* ISO-2022-JP, Shift_JIS, EUC-JP, UTF-8
* 文字実体参照
* <html>,<title>,<link>,<meta>

### Web関連技術の概要（重要度：6）
* セッション
* Ajax
* インタレース, 画像ファイルフォーマット(BMP, PNG, JPEG, GIFなど)
* MVCアーキテクチャ
* Base64
* Data URI スキーム
* SQLインジェクション, クロスサイト・スクリプティング, CSRF (クロスサイト・リクエスト・フォージェリ), ディレクトリ・トラバーサル, HTTP ヘッダ・インジェクション
* DOM
* マイクロデータ, カスタムデータ属性


## CSS

### スタイルシートの基本（重要度：7）
* <link>, @import, <style>, style属性
* セレクタ, タイプセレクタ, クラスセレクタ, IDセレクタ, ユニバーサルセレクタ, 属性セレクタ
* シンプルセレクタ（疑似クラス）, 疑似要素, 結合子, グループ化

### CSSデザイン（重要度：9）
* ボックス(display, margin, padding, width, height, max-width, min-width, max-height, min-height, float, clear, overflow, visibility)
* マルチカラムレイアウト(column-count, column-width, columns, column-gap, column-rule, column-rule-style, column-rule-width, column-rule-color, column-span)
* flex, z-index,clip
* 色指定（color, opacity）
* 背景指定（background, background-color, background-image, background-repeat, background-position, background-attachment, background-clip, background-origin, background-size）
* 罫線（border, border-style, border-width, border-color, border-radius, box-shadow, liner-gradient, radial-gradient）
* フォント（font, font-size, font-weight, font-style, font-variant, font-family, Webフォント(@font-face)）
* テキスト（text-transform, white-space, word-break, hyphens, text-align, word-spacing, letter-spacing, text-indent）
* テキスト装飾（text-decoration, text-decoration-line, text-decoration-style, text-decoration-color, text-shadow, line-height, vertical-align, direction, unicode-bidi, quotes）
* リスト（list-style, list-style-type, list-style-image, list-style-position, content:counter, counter-increment, counter-reset）
* テーブル（caption-side, table-layout, border-collapse, border-spacing, empty-cells）
* 変形（transform, transform-origin）, 移動, 拡大, 縮小, 回転
* トランジション（transition, transition-duration, transition-property, transition-timing-function, transition-delay）
* アニメーション（@keyframes, animation, animation-name, animation-delay, animation-duration, animation-iteration-count, animation-timing-function, animation-direction, animation-play-state, animation-fill-mode）

### カスケード（優先順位）（重要度：2）
* カスケード
* 外部スタイルシート, 内部スタイルシート, インラインスタイルシート
* !important


## 要素

### 要素と属性の意味（セマンティクス）（重要度：10）
* セクション
* 書式方向
* ルビ
* 挿入と削除のセマンティクス
* グルーピングのセマンティクス
* テキストレベルのセマンティクス
* リンクの関連性のセマンティクス
* 言語のセマンティクス
* 表のセマンティクス

### メディア要素（重要度：6）
* ビデオやオーディオに関連するHTML要素と属性
* ビデオコーデック
* オーディオコーデック
* コンテナ
* 字幕

### インタラクティブ要素（重要度：7）
* ハイパーリンク関連要素および属性
* フォーム関連要素および属性
* フレーム関連要素および属性
* コンテキストメニュー関連要素および属性
* ディスクロージャーウィジット関連要素および属性
* コマンドメニュー関連要素および属性


## レスポンシブWebデザイン

### マルチデバイス対応ページの作成（重要度：4）
* フルードグリッド(Fluid Grid)
* フルードイメージ(Fluid Image)
* 固定レイアウト、可変レイアウト
* viewport
* リセットCSS

### メディアクエリ（重要度：5）
* メディアクエリ
* メディアタイプ
* メディア特性
* ピクセル, dpi, dpcm

### スマートフォンサイト最適化（重要度：3）
* CSSスプライト
* 高解像度画面向け対応
* viewport, density, initial-scale
* ファビコン, アイコン設定(apple-touch-icon, apple-touch-icon-precomposed)
* スタンドアローンモード
* 電話番号へのリンク
* script要素, async属性, defer属性


## APIの基礎知識

### マルチメディア・グラフィックス系API概要（重要度：5）
* メディア再生に関するAPI機能
* HLS
* MPEG-DASH
* Media Source Extensions
* Encrypted Media Extensions
* Canvasの機能
* SVGのマークアップとAPIの基礎知識

### デバイスアクセス系API概要（重要度：4）
* Geolocation API
* DeviceOrientation Event
* DOM3 Events (UI Events)
* Touch Events
* Pointer Events

### オフライン・ストレージ系API概要（重要度：8）
* Web Storage
* Indexed Database API
* Application cache
* Web Workers
* Service Workers
* Push API
* fetch

### 通信系API概要（重要度：3）
* XMLHttpRequest
* WebSocket API
* Server-Sent Events
* WebRTC