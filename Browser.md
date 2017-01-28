
# 簡易ブラウザ v1.2.0〜
find 機能を使う場合は [\_\_config.json](__config.json) に "cdda\_root" の指定が   
lookup 機能を使う場合は それに加えて "po\_path" の指定が     
それぞれ必要です   
これらは実行時引数として渡すことも可能です  
`cdda-modding-helper -b [<cdda/data/json/> [<***.po>]]`   

## command / コマンド

- `find [option|quantifier...]`   
 cdda_root 以下の全部のjsonファイルにあるオブジェクトから検索します   
- `lookup [option|quantifier...]`  
 find の機能に加えて、quantifier を翻訳して検索します  
 po ファイルの指定が必要です  
- `exit`   
 終了する   

## quantifier / 限定子
`<value>` は文字列として扱います (=[1,2,3]のように指定されても配列ではなく文字列)   

#### 完全一致検索
- `<key>=<value>`    
 指定したキーと値の組み合せを持つオブジェクトを検索する  
- `<key>=`   
 指定したキーを持つオブジェクトを検索する   
- `=<value>`    
 指定した値を持つオブジェクトを検索する   
- `mod <mod_ident>`   
 指定した`"ident"`を持つmodから検索する
 
#### 部分一致検索
? が付いている側が部分一致になります  
現在有効なのは ↓   
- `<key>=?<value>`    
- `=?<value>`    

#### その他
- `no <quantifier>`   
 直後の限定子を否定する   

## option / オプション   
#### 表示数
- `up to <number>`   
 検索結果の最大表示数を変更する デフォルトでは25   
- `all`  
 検索結果を全て表示する (up to 指定を無視する)  
 
#### 表示項目
- `show <key>`  
 見つけたオブジェクトの<key>の値のみを表示する  
- `disp path`  
 見つけたオブジェクトがどのファイルにあったかを表示する  
 
#### ソート
- `sort [asc|desc] by <key>`   
 `<key>`の値でソートする  
 ソート方向が未指定の場合 asc としてソートする  
 
#### 出力フォーマット
- `short`  
 検索結果をコンパクトに表示する  
- `num`  
 検索結果の数(幾つのjsonオブジェクトを見つけたか)を表示する  
- `translate`  
 検索結果を翻訳して表示する  
