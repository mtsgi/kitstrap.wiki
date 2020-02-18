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

## 非推奨クラス

kitstrapで非推奨となっているクラスです。今後のアップデートで削除・変更される可能性があります。代替のクラスを使用してください。

- `.textbox`
- `.kit-header`
- 色名クラス(子クラスでないもの)

## Colors

### `.-orange`

オレンジ色 #ffa500

### `.-dodgerblue`

青色 #1e90ff

### `.-deeppink`

ピンク色 #ff1493

### `.-limegreen`

緑色 #32cd32

### `.-crimson`

紅色 #dc143c

### `.-green`

緑色 #008000

### `.-silver`

銀色 #ebebeb

### `.-black`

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