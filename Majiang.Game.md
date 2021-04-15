# Majiang.Game
局進行を実現するクラス

インスタンス生成後、[[Majiang.Game#kaiju]] の呼び出しで対局を開始する。
その後は対局者からの応答により非同期に [[Majiang.Game#next]] が呼ばれることで局が進行する。
対局終了時にはインスタンス生成時に指定したコールバック関数を呼んで処理が終了する。

## クラスメソッド

### constructor()
* **players** - [[Majiang.Player]] の配列
* **callback** - function
* **rule** - [[ルール]]

**players** で指定された4名で **rule** で指定されたルールにしたがい対局を行う。
対局終了時に **callback** で指定した関数が呼ばれる。

### static get_dapai()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* *返り値* - [[牌]] の配列

[[Majiang.Shoupai#get_dapai]] を呼び出し、**rule** にしたがって **shoupai** から打牌可能な牌の一覧を返す。

### static get_chi_mianzi()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **p** - [[牌]]
* **paishu** - number
* *返り値* - [[面子]] の配列

[[Majiang.Shoupai#get_chi_mianzi]] を呼び出し、**rule** にしたがって **shoupai** が **p** でチー可能な面子の一覧を返す。
**paishu** には現在の残り牌数を指定すること。

### static get_peng_mianzi()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **p** - [[牌]]
* **paishu** - number
* *返り値* - [[面子]] の配列

[[Majiang.Shoupai#get_peng_mianzi]] を呼び出し、**rule** にしたがって **shoupai** が **p** でポン可能な面子の一覧を返す。
**paishu** には現在の残り牌数を指定すること。

### static get_gang_mianzi()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **p** - [[牌]]
* **paishu** - number
* *返り値* - [[面子]] の配列

[[Majiang.Shoupai#get_gang_mianzi]] を呼び出し、**rule** にしたがって **shoupai** がカン可能な面子の一覧を返す。
**p** が指定された場合は大明槓を、null の場合は暗槓と加槓が対象になる。
**paishu** には現在の残り牌数を指定すること。

### static allow_lizhi()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **p** - [[牌]]
* **paishu** - number
* **defen** - number
* *返り値* - [[牌]] or boolean

**rule** にしたがって **shoupai** からリーチ可能か判定する。
**p** が null のときはリーチ可能な打牌一覧を返す。
**p** が [[牌]] のときは **p** を打牌してリーチ可能なら true を返す。
**paishu** には現在の残り牌数、**defen** には現在の持ち点を指定すること。

### static allow_hule()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **p** - [[牌]]
* **zhuangfeng** - number
* **menfeng** - number
* **hupai** - boolean
* **neng_rong** - boolean
* *返り値* - boolean

**rule** にしたがって **shoupai** で和了可能か判定する。
**p** が null のときはツモ和了可能なら true を返す。
**p** が [[牌]] のときは **p** でロン和了可能なら true を返す。
**zhuangfeng** には場風(``0``: 東、``1``: 南、``2``: 西、``3``: 北)、**menfeng** には自風、状況役があるときは **hupai** に true、フリテンのときは **neng_rong** に false を指定すること。

### static allow_pingju()
* **rule** - [[ルール]]
* **shoupai** - [[Majiang.Shoupai]]
* **diyizimo** - boolean
* *返り値* - boolean

**rule** にしたがって **shoupai** で九種九牌流局可能か判定する。
第一ツモ順の場合は **diyizimo** に true を指定すること。

## インスタンス変数

### _players
インスタンス生成時に指定された [[Majiang.Player]] の配列。

### _callback
インスタンス生成時に指定された対局終了時に呼び出す関数。

### _rule
インスタンス生成時に指定された [[ルール]]。

### _sync
true の場合、同期モードとなり、``setTimeout()`` による非同期呼び出しは行わない。

### _stop
true の場合、できる限りはやく局進行を停止する。

### _speed
摸打の応答速度。0～5 で指定する。初期値は 3。
指定された速度 × 200msec は応答を読み出さないことで局の進行速度を調整する。

### _wait
ダイアログへの応答速度。msec で指定する。
指定され打時間はダイアログを表示し続ける。

### _reply
対局者からの応答を格納する配列。
[[Majiang.Game#call_players]] 呼び出し時に配列を生成し、[[Majiang.Game#next]] が応答を読み終えたときに破棄する。

## インスタンスメソッド

### kaiju()
非同期で対局を開始する。

### reply()
対局者から応答を通知するために呼び出される。

### stop()
非同期な対局を停止する。

### start()
非同期な対局を再開する。

### do_sync()
デバッグ用。同期モードで対局を開始する。
対局終了まで一切の非同期呼び出しは行わず、無停止で対局を完了する。

## 内部メソッド

### next()
対局者からの応答を読み出し、対局の次のステップに進む。

### notify_players()
対局者に状態を通知する。対局者からの応答はない。

### call_players()
対局者に行動を促す。対局者からの応答を待って、[[Majiang.Game#next]] が非同期に呼び出される。

### delay()
一定時間休止する。ゲームに「タメ」を作るためにチー/ポンなどの発生のタイミングで呼び出される。
