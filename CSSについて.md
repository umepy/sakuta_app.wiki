# CSS

ほとんどReactで書くと思うので必要ないかもしれないですが、一応SASSを使います。  
SASSは平たく言うとコンパイルしたらCSS作れる便利言語です。  
文法はCSS+リッチな機能なのでほぼCSSです。

## ディレクトリ構成

```
css
├── component_styles
│   ├── arrangement.scss
│   ├── main.scss
│   └── ...
├── style.css
├── style.css.map
└── style.scss
```

基本はcomponent_stylesにファイルを作る→style.scssで読み込む形でお願いします。

### style.scss

@importでcomponent_styles以下のファイルを読み込んでます。  
新しいファイルを作ってスタイルを定義したらここで読み込んでください。

### arrangement.scss

全体のコンポーネントレイアウトを作ってます。  
変数が定義されてるので自由に使ってください。（変数用のファイルを分けるか検討中）

## コンパイル

`sass css/style.scss css/style.css`

複数ファイルもstyle.cssにまとまります。