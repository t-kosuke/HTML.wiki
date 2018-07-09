### HTTP

#### 300
1. 301-永久的なリダイレクト
2. 302-一時的なリダイレクト
3. 303-リクエスト内容をGETに変換してリダイレクト

#### 400
1. 400-リクエストに異常がある場合
2. 401-認証が必要である場合
3. 403-アクセスすることを拒否された場合
4. 404-見つからなかった場合

#### リクエストヘッダ、レスポンスヘッダに含まれる値
* Content-Typeはウェブサーバから返されるコンテンツのデータ形式を表しており、返却されるコンテンツがHTMLファイルの場合はtext/htmlである
* Acceptはブラウザが受け取るレスポンスデータの種類をMIMEタイプで指定するためのものである
* Refererは現在のウェブページに遷移するためのリンクがあるウェブページのURLを表します
* User-Agentは、どんな環境でアクセスしているのかの利用者の情報のこと

#### リクエストメソッド
* GET-リクエストとして送信されるデータはURLに含まれる
* POST-リクエストとして送信されるデータはメッセージボディ部に含まれる
* PUT-データの変更
* DELETE-データの削除
* HEAD	
* OPTIONS	
* TRACE	
* CONNECT

#### cookie
* 有効期限を設定できる
* ブラウザの設定によって無効にできる
* HTTPSによる通信の場合のみ送信するように設定できる
* ブラウザに最大4KB程度データを保存できる

#### ポート番号
* HTTP-ポート80
* HTTPS-ポート443

#### URL（www.example.co.jp）
* ホスト名-www
* ドメイン名-example.co.jp

#### TCPの特徴
* 通信の信頼性を確保するプロトコルである
* 通信に先立ち、コネクションを確立する
* ポート番号は、1台のコンピュータ上で複数稼動する通信サービスを識別するための情報
* 宛て先の端末はデータを受信すると、送信元の端末へ応答確認を送信する

TCPは、通信の信頼性を確保するために、 コネクション管理や応答確認の仕組みを利用するのが特徴です。  
反して、これらの 信頼性を確保するための機能を排除したUDPは効率的な通信を実現します。

#### DNSの機能
ホスト名・ドメイン名とIPアドレスの名前解決を行う。

### MVCアーキテクチャ
MVCアーキテクチャはModel、View、Controllerの3つに役割を分けて開発する設計パターンです。Modelは業務処理を、Viewは画面表示、ControllerはModelとViewの制御を行います。

### アフィリエイト広告
アフィリエイト広告とは成功報酬型広告のことです。ユーザーのクリック回数や広告主が決めた要件を達成した場合、成功報酬として料金が支払われます。

### ブラウザにキャッシュされたファイルの更新方法
キャッシュされているファイルを更新するには、キャッシュマニフェストの更新が必須です。  
ウェブサーバ上でキャッシュされているファイルを更新しただけでは、キャッシュは更新されないため、注意が必要です。

### キャッシュマニフェストのセクション
CACHEはキャッシュするファイルを指定するセクションです。  
一方、NETWORKはキャッシュしないファイルを指定するセクションです。  
FALLBACKはキャッシュが失敗した場合に表示するファイルを指定するセクションです。


### CSS

#### CSSとは
CSSはウェブページの見栄えやレイアウトを定義するための言語です。

#### CSSを読み込む記述
CSSファイルをHTML内に読み込むには、link要素を使います。rel属性にはstylesheet、href属性にはファイルパスを記述します。type属性を省略した場合にはtype="text/css"として認識されます。

#### CSSの記述法
1. @charsetはCSSファイルの文字コードを指定できる。
2. @mediaは表示するデバイスによって、スタイルを振り分ける際に使用する。
3. @importはCSSファイル内に外部のCSSを読み込む際に使用する。
4. @pageは、文書を印刷する際のスタイルを指定する際に使用する。

#### CSSに関連する用語
1. セレクタとは、スタイルを設定する対象のことである。
2. 1つのセレクタに対して、複数のスタイルを設定できる。 
3. プロパティは、それに対応する値をコロン（:）で区切って記述する。
4. 複数のスタイルを宣言する場合には、各宣言をセミコロン（;）で区切って記述します。

#### セレクタの種類
擬似クラス-ユーザーがマウスで要素に触れたときなど、要素の状態に対してスタイルを設定するセレクタです。
クラスセレクタ-class属性によって特定のclass名がつけられた要素を対象にスタイルを適用するセレクタです。
IDセレクタ-idセレクタは、id属性によって特定のid名がつけられた要素を対象にスタイルを適用するセレクタです。
タイプセレクタ-要素型セレクタ（タイプセレクタ）は、要素名で対象を指定してスタイルを適用する基本的なセレクタです。

#### "text3"のみが赤色になるCSS
```
<body>
 <div>
  <p>text1</p>
   <div>
    <p>text2</p>
   </div>
 </div>
 <p>text3</p>
</body>
```
```
body > p{
 color:red;
}
```
AとBをそれぞれ、HTML内のある要素と仮定します。このときCSSのセレクタを「A > B」とした場合、「A要素の一階層下のすべてのB要素」を指します。問題では、body要素の一階層下にあるp要素は1つに定まり、text3 にのみ赤色が適用されます。

#### "1000円"のみを打ち消し線で装飾するCSS
```
<p>価格
 <span id="old">1000円</span>
 <span id="new">980円</span>
</p>
```
```
#old {
 text-decoration: line-through;
}
```
スタイルを設定したい要素がid属性を持っている場合、「#id属性値」 をセレクタとして、スタイルを設定できます。  
取り消し線で装飾するためのプロパティと値は、text-decoration: line-throughです。  
text-decoration: overlineは上部に線を引く装飾です。

#### CSSのボックスモデルで指定できるプロパティ
1. borderでは、枠線の太さ、色、種類が定義できる。
2. marginでは、枠線の外側の余白の幅が定義できる。
3. paddingでは、枠線の内側の余白の幅が定義できる。
4. widthでは、要素の内容の横の長さが定義できる。
5. heightでは、要素の内容の縦の長さが定義できる。

#### CSSのプロパティ
1. opacity-要素の透明度を設定するプロパティ
2. background-color-背景色を指定する際に使用するプロパティ
3. color-文字色を指定する際に使用するプロパティ
4. clear-floatプロパティで左寄せ、または右寄せを指定された要素に対する回り込みを解除する際に使用するプロパティ

#### Transitionsプロパティ
1. transition-durationでは、変化に掛かる時間を指定する。
2. transition-propertyでは、効果を適用するCSSプロパティ名を指定する。
3. transition-timing-functionでは、変化のタイミング・進行割合を指定する。
4. transition-delayでは、変化がいつ始まるかを指定する。

#### ウェブ上のフォントファイルoriginal_font.woffを参照し、p要素に適用させたい
```
@font-face { 
  font-family: original_font; 
  src: url(http://example.com/fonts/original_font.woff); 
} 
p { font-family: original_font; } 
```
ウェブ上にあるフォントファイルを参照するには、@font-faceを使用します。
@font-face内部のfont-familyプロパティでは使用するフォント名を定義し、srcプロパティではurl関数を用いてフォントファイルのURLを指定します。このフォントをHTML内の要素に適用する場合は、適用したい要素のfont-familyプロパティに、フォント名（問題では、original_font）を指定します。

#### !importantについて
```
<!DOCTYPE HTML>
<html lang="ja">
<head>
  <link rel="stylesheet" type="text/css" href="style.css">
 <style type="text/css">
 p{
  color:green;
 }
 </style>
</head>
<body>
 <div>
  <p style="color:blue">文字色</p>
 </div>
</body>
</html>

【style.css】
p{
 color:red !important;
}
div p{
 color:yellow;
} 
```
上のような、ソースの時にpの文字色は赤色になる。  
!importantは最優先であることを示すキーワードです。  
そのため、CSSの適用順にかかわらず、!importantが付けられた設定が反映されます。

#### インラインスタイルについて
```
<!DOCTYPE HTML>
<html lang="ja">
<head>
  <link rel="stylesheet" type="text/css" href="style.css">
 <style type="text/css">
 p{
  color:green;
 }
 </style>
</head>
<body>
 <div>
  <p id="flm" style="color:blue">文字色</p>
 </div>
</body>
</html>

【style.css】
#flm{
 color:red;
}
p{
 color:yellow;
}
```
上のような、ソースの時にpの文字色は青色になる。  
CSSは原則的に適用するタグにもっともに近いものが適用されます。  
そのため、<p>タグにインラインスタイルシートとして記述している青色が適用されます。

#### フルードイメージ（Fluid Image）
スクリーンサイズに合わせて画像のサイズを可変表示する手法をフルードイメージと言います。  
CSSで画像のサイズを固定値ではなく、最大幅を100%に指定することでスクリーンサイズに合わせて伸縮させることができます。

### レスポンシブ

#### viewportの説明

1. viewportの横幅を指定するパラメータであるwidthに「device-width」と指定することで、デバイスの横幅に合わせることができる
2. ユーザーによるページの拡大・縮小を拒否する場合は、user-scalableの値をnoに設定します。initial-scaleはページの初期の拡大率を設定するパラメータです。
3. viewportの設定は、 HTMLのヘッダー部分のmeta要素内で行う
4. iPhoneでviewportを特に設定しなかった場合、横幅は980pxに設定される

#### メディアクエリの説明
1. device-widthはスクリーンの横幅を指定する特性である
2. onlyキーワードはメディアクエリに対応していないブラウザに書式を無視させるときに用います。
3. 複数の特性を指定したいときは、カンマで区切ることで設定できる
4. Internet Explorer 8以下のブラウザはメディアクエリに対応していない

#### メディアクエリ
```
body{
   background-color: gray;
}
@media screen and max-width: 768px and orientation: portrait{
　body{
  　 background-color: blue;
　}
}
@media screen and max-width: 320px and orientation: portrait{
　body{
 　  background-color: green;
　}
}
```
表示領域の幅に応じて背景色を変更したい。  
幅769px以上のときは灰色、幅321～768pxかつデバイスの向きが縦向きのときは青色、  
幅320px以下かつデバイスの向きが縦向きのときは緑色にする場合、  
次のCSSのようなCSSを指定する。

#### メディアタイプ
iPhoneのメディアタイプは「screen」です。  
メディアタイプの既定値は「all」です。  
メディアタイプはlink要素以外にもCSSの@media、@importで指定できます。

#### スマートフォンに対応したコンテンツ
1. Retinaディスプレイのデバイスは1インチ当たりのピクセル数が多いため、デバイスピクセル比（device-pixel-ratio）に応じて高解像度の画像を表示すると良い
2. ホーム画面に表示するアイコンの画像はrel属性に「apple-touch-icon」と指定します。
3. Androidのviewportの横幅はAndroid 3.X以降は980pxが既定値です。

### Ajax
1. JavaScriptのXMLHttpRequestオブジェクトを使用して通信する。
2. ウェブサーバのレスポンスデータを使用して、ページの一部のみを変更できる
3. CORS（Cross-Origin Resource Sharing）ができる。
4. 非同期で通信し、ウェブサーバからレスポンスが返ってくるまでの間、他の処理を実行できる。
