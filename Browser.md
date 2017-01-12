
## 簡易ブラウザ v1.2.0
find 機能を使う場合は [\_\_config.json](__config.json) に "cdda\_root" の指定が   
lookup 機能を使う場合は それに加えて "po\_path" の指定が     
それぞれ必要です   
これらは実行時引数として渡すことも可能です  
`cdda-modding-helper -b [<cdda/data/json/> [<***.po>]]`   

### command / コマンド

- `find [option|quantifier...]`   
 cdda_root 以下の全部のjsonファイルにあるオブジェクトから検索します   
- `lookup [option|quantifier...] <string> [option|quantifier...]`   
 find の機能に加えて、poファイルを見て逆翻訳した値での検索を行えます   
 正確には「入力文字列を含む訳語に対応した英語を探し、その英語を値に持つオブジェクトを検索する」です   
- `exit`   
 終了する   

### quantifier / 限定子
- `key=value`    
 指定したキーと値の組み合せを持つオブジェクトを対象にする   
- `key=`   
 指定したキーを持つオブジェクトを対象にする    
- `=value`    
 指定した値を持つオブジェクトを対象にする   
- `name`   
 [lookupのみ] poファイルの中でも名前っぽいものだけを対象にする   
- `item`   
 アイテムのみを対象にする `volume=`と等価   
- `no <quantifier>`   
 直後の限定子を否定する   

### option / オプション   
- `up to <number>`   
 検索結果の最大表示数を変更する デフォルトでは25   
- `id`   
 見つけたオブジェクトのidの値のみを表示する   
- `translate`  
 見つけたオブジェクトを翻訳して表示する  
- `show path`  
 見つけたオブジェクトがどのファイルにあったかを表示する  
