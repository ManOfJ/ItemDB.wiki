
##### このModのコンフィグで設定可能な項目は以下の通りです
  - [データベース ファイルパス](#db)
  - [ItemDB 特殊キー](#sk)

--------

#### <a name="db"> データベース ファイルパス / Database filepath
  - [アイテムデータベース](Function#db)のファイルパスを指定します
    - コンフィグファイル上の名前は[ db_filepath ]で相対パス､絶対パスのどちらでも指定可能
      - 相対パスの場合､基準はゲームディレクトリ( mods フォルダのある場所 )となります
    - 初期値は相対パスで[ data/moj_itemdb.zip ]

--------

#### <a name="sk"> ItemDB 特殊キー / ItemDB special key
  - [ [クラフト材料の補充](Function#amf), [手持ちのアイテムを直接収納](Function#ds) ]の機能を動作させるキー
    - コンフィグファイル上の名前は[ db_special_key ]で指定可能な値は[ shift, alt, option, ctrl, control, command ]のいずれか
      - それぞれの設定値は以下の通り解釈されます
      - shift:                   [ Shift キー ]
      - alt:                     [ Alt キー ]
      - ctrl / control / option: Macであれば[ Option キー ] それ以外の場合は[ Ctrl キー ]
    - 初期値は[ alt ]

--------
