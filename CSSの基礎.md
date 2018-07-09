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