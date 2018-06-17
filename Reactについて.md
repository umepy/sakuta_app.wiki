# React
react.js react-dom.js v16.3.2

        <script src="build/react.js"></script>
        <script src="build/react-dom.js"></script>
        
## 実際の作業

jsx/以下に記述

		jsx/
		├── component
		│   ├── ...
		│   ├── menu.js
		│   └── timeline.js
		└── main.js
		
component/にReact.Componentを継承したコンポーネントを足していって、menu.jsまたはtimeline.jsで読み込む形でお願いします。  

クラスの読み込みはES6のimportとexportを使用

- インポート

		import クラス名 from './ファイル名.js'

- エクスポート

		export default class クラス名 extends React.Component {
		  ...
		}

## コンパイル

1. react-toolsを入れる(node.jsの入れ方は各自で)  
`npm install -g react-tools`

2. jsxコマンドが使えるようになるのでコンパイル **--es6moduleオプションを付ける**  
`jsx --es6module jsx/ js/`  
(-wオプションでファイルの更新チェックができる)(おすすめ)  
`jsx --es6module -w jsx/ js/`

3. js/にコンパイルされたファイルができるので、使用したいhtmlでmain.jsを読み込む**type="module"にする**  
`<script src="js/main.js" type="module"></script>`
