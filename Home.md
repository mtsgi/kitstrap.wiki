## Installation

kitstrapの使用を開始する方法です。

### 導入方法

- [最新のkitstrap](https://github.com/mtsgi/kitstrap/archive/master.zip)をダウンロードし、プロジェクトのディレクトリに展開します
- kitstrapを使用するHTMLファイル内でkitstrap.cssのパスを指定して読み込みます。
```
<link rel="stylesheet" href="./d/kitstrap.css">
```
> これは例です。実際のkitstrap.cssへの相対パスまたは絶対パスを指定してください。

### 導入方法(CDN)

- kitstrapのGitHubリポジトリを参照する形で読み込むこともできます。
- ディレクトリ内へのバンドルが不要になりますが、github.ioへのアクセス環境がないとロードできません。
- また、次の方法では最新のkitstrapへ自動でアップデートされます。更新の変更内容によってウェブページの見た目が変化する場合があります。
```
<link rel="stylesheet" href="https://mtsgi.github.io/kitstrap/d/kitstrap.css">
```

## Classes and Elements

kitstrapで使用可能なクラスや要素名です。

### `.kit-button / <kit-button>`
### `.kit-button-alt / <kit-button-alt>`
ボタン要素を配置します。
- レイアウト：インライン
- 標準色：dodgerblue
- カーソル：1,default 

### `.kit-badge / <kit-badge>`
バッジ要素を配置します。
- レイアウト：インライン
- 標準色：orange
- カーソル：未指定

### `.textbox`
テキストボックスのスタイルを付与します(主にinputタグに使用)。
- レイアウト：インライン
- カーソル：3,text

### `<kit-space>`
スペースを挿入します。
- レイアウト：ブロック

### `.kit-flex / <kit-flex>`
flexコンテナを作成します。
- レイアウト：ブロック
- カーソル：未指定

### `<code>`
コードを表します。
- レイアウト：インライン
- カーソル：未指定

### `<blockquote>`
引用を表します。
- レイアウト：ブロック
- カーソル：未指定

### `<h2>`
見出しを表します。
- レイアウト：ブロック
- カーソル：未指定

## Layouts

要素のレイアウトを構成するのに使用できるクラスです。

### `.kit-block`
- 要素はブロック要素になります。

### `.kit-inblock`
- 要素はインラインブロック要素になります。

### `.kit-flex`
- 要素はflexboxコンテナになります。

### `.p` `.p-s` `.p-m` `.p-l`
- 要素にそれぞれ8px、4px、10px、16pxのパディングを設定します

### `.m` `.m-s` `.m-m` `.m-l`
- 要素にそれぞれ8px、4px、10px、16pxのマージンを設定します

## Colors

### `.orange`
オレンジ色 #ffa500
### `.dodgerblue`
青色 #1e90ff
### `.deeppink`
ピンク色 #ff1493
### `.limegreen`
緑色 #32cd32
### `.crimson`
紅色 #dc143c
### `.green`
緑色 #008000
### `.silver`
銀色 #ebebeb
### `.black`
黒色 #353535

## Modules

kitstrapにはいくつかのモジュールが存在します。

kitstrap本体のロード後に各種モジュールをロードすることで利用できます。

### cursor module
kitstrapの独自カーソルを使用します。
- ファイル名:kitstrap-cursor.css

### font module
Noto Sans(Google Fonts)を使用します。
- ファイル名:kitstrap-font.css