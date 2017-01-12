
## json変換 v1.0.0
実行時引数で指定されたディレクトリ以下にあるjsonファイルを変換します   
`cdda-modding-helper <targetDir> [destDir]`    
`destDir`が省略された場合は、[\_\_config.json](__config.json) の`destination`を参照します     
`destination` も存在しなければ `targetDir/transformed/` に出力します

処理順は   
template → import → replace    
です   

### テンプレート/template v1.0.0
*\_\_template.json で指定されたテンプレートを繋ぎ合わせて出力します*   

```json
{
    "recipe": {
        "type": "recipe",
        "autolearn": true,
        "reversible": false
    }
}
```
__template.json にこのようにある場合、以下のJSONオブジェクトは   
```json
{
    "__templates": ["recipe"],
    "result": "leather"
}
```
  ↓
```json
{
    "type": "recipe",
    "autolearn": true,
    "reversible": false,
    "result": "leather"
}
```
このようにマージされます   

テンプレート指定は階層化や複数継承が可能です   
より若く指定されたテンプレートが優先されてマージされます   

### 読み込み/import v1.4.0
*cdda本体に同梱されている様なjsonオブジェクトを流用します*       
[\_\_config.json](__config.json) に `"cdda_json_root"` の指定が必要です   
以下のようにある場合、ragのレシピをcdda_json_root以下から探して、そのオブジェクト定義で参照できるようにします   
```json
{
    "__import": [{
        "ref": {
            "type": "recipe",
            "result": "rag",
            "id_suffix": "__undefined",
        },
        "bind": "obj",
        "import": "as template",
        "ignore": ["batch_time_factors"]
    }],
```
- **"ref"** では参照するオブジェクトを一意に探し出せる、キーと値の1つ以上の組を与えます   
 この際値として `"__undefined"` を指定すると、そのキーを持たないオブジェクトにマッチします   
 (↑の例では type=recipe result=rag だけでは1つに絞り込めないので、id_suffix=__undefined を与えています)   
- **"bind"** ではそのオブジェクトを参照するための識別子を定義します   
 `"this"` は特殊な用途に使えるよう予約済みとなっています   
- **"import"** では参照したオブジェクトをテンプレートの様にマージするかどうかを指定します   
 `"as template"` の場合マージし、`"bind only"` の場合はマージしません   
- **"ignore"** では参照したオブジェクトの特定のフィールドを読み込まないようにします
  
__import で読み込んだオブジェクトを、その定義中に利用することができます   
値として `"${...}"` が与えられた場合、その内部を式として評価します   
```json
    "difficulty": "${obj.difficulty + 2}",
    "tools": "${obj.tools ++ this.__tools}",
    "__tools": [ [[ "lighter", 1 ]] ]
}
```
obj.key とある場合は、obj に対応するオブジェクトの key の値を指します    
obj の代わりに this を使用した場合は、それはちょうど定義中の自身を指します   

\+ や ++ など、幾つかの二項演算子を提供しています   
現在あるのは    
- 算術計算  + - * 
- 配列結合  ++     

のみです   


### 置換/replace v1.1.0
*\_\_replace.json で指定されたルールに従って、jsonファイルを書き換えます*   

__replace.json  
```json
{
    "__name": ["__name_ja","__name_en"],
    "__description": "__description_ja",
}
```

incomplete.json   
```json
{
    "name": "__name",
    "description": "__description",
    "__name_en": "test item",
    "__description_ja": "ツールのテストです"
}
```
__replace定義と、オブジェクト定義が↑のようにある場合   
これを以下のように変換します   
```json
{
    "name": "test item",
    "description": "ツールのテストです"
}
```

__replace定義でキーに対応する値を配列で与えたときは、若い方から検索して最初に見つかった置換先を利用します   
キーと値が1:1の場合は単一の候補だけを対象とします  
どちらの場合でも置換先が未定義の場合 warning を表示してそのままにします   

### おまけ
接頭辞 "\_\_" が付けられているキーは最後に全部消されるので、   
replace や import での一時利用フィールドとして "\_\_" からはじまる文字列をキーに指定するのがオススメです   

