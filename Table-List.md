
### User

|名|カラム名|型|制約|例|
|---|---|---|---|---|
|氏名|name|string|null:false|鈴木太郎|
|学年|grade|string|null:false|Semi2014|
|学籍番号|snum|string|null:false|s14t206|
|パスワード|password|string|null:false|hogehoge|
|アカウント名|account|string|null:false|hukurou|
|管理者権限|admin|boolean|default:true|true|


### Paper

|名|カラム名|型|制約|例|
|---|---|---|---|---|
|論文名(日)|title_ja|string|null:false default:''|論文のタイトル|
|論文名(英)|title_en|string|null:false default:''|English Title|
|筆頭著者|lead_author|string|null:false|鈴木太郎|
|共著者|co_author|string||佐藤花子|
|アブストラクト|abstract|text|null:false default:''|ああああああああ|
