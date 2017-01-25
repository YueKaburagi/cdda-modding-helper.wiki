
## \_\_config.json

\_\_config.json はカレントディレクトリに置いてください   
### typeA
```json
{
    "console_encoding": "windows-31j",
    "destination": "/path/to/cdda/data/mods",
    "cdda_root": "/path/to/cdda/",
    "po_path": "/path/to/po_file.po",
    "translation_targets": ["name","descripion",...]
}
```
### typeB
```json
{
    "default_version": "#6024",
    "console_encoding": "windows-31j",
    "#6024": {
        "destination": "/path/to/cdda/data/mods",
        "cdda_root": "/path/to/cdda/",
        "po_path": "/path/to/po_file.po",
		"translation_targets": ["name","descripion",...]
    },
    "#5934": {
      ...
}
```

- **"console_encoding"**  
コンソールの文字エンコードを指定します        
Windowsの場合、`"windows-31j"`を指定することになるかと思います          
指定が無い場合は `"UTF-8"` として実行します     
uses: `browser`  
- **"default_version"**  
\_\_config.jsonには各種設定をセットとして予め登録しておくことができます  
どのセットをデフォルトで使用するかをここで指定できます
デフォルト以外の version を参照したい場合は、実行時引数に `-w <version>` を加えてください  

--------

- **"cdda_root"**  
cddaのフォルダの場所を指定します      
ブラウザのデフォルトのjsonファイルの探索先として利用します  
uses: `browser`
- **"po_path"**   
任意のpoファイルを指定します    
ブラウザの `lookup` で使う辞書のデフォルト値です    
*"po_path"で指定するpoファイルは `msgunfmt` などを使って予めmoファイルから変換しておいてください*   
*moファイルは cdda/lang/ 以下にあると思います*   
uses: `browser`  
- **"translation_targets"**  
翻訳対象とするキーを列挙します  
未指定の場合で上手く動かないときに限り指定してください  
uses: `make po file` `browser`  
- **"destination"**  
json変換時のデフォルトの出力先を指定します  
uses: `transform`  

