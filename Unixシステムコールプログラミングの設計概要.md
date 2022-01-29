[実装](https://github.com/katataku/unix_systemcall_programming/blob/main/main.c)

# gettoken
  - 引数：
     - char *word: 読みこんだwordの保存場所
  - 標準入力：キーボードからの入力
  - 戻り値：int : 読みこんだtokenを返す
  - 責務：入力された"文字列”のトークンを１つかえす。トークンとして認識できるまで読み込み続ける。

# command
  - 引数：
    - int * waitpid:子プロセスを実行した際に、waitすべきpid
    - bool makepipe:pipe処理の要否
    - int *pipefdp:
  - 標準入力：なし
  - 戻り値：int 最後に処理したtokenを返す。
  - 責務：内部でgettoken,invokeを呼び出す。一連のトークン列を用いてコマンドの実行を行う。

# invoke
  - 引数：
    - int argc:
    - char**argv:
    - int srcfd:
    - char *srcfile:
    - int destfd:
    - char *destfile:
    - bool append:
    - bool bckgrnd:バックグラウンドで実行するかどうか
    - bool makepipe:pipe処理の要否
    - int *pipefdp:
  - 標準入力：なし
  - 戻り値：int forkされた子プロセすpidを返す
  - 責務：内部でforkとexecveの実行を行う。引数に応じて必要なfdの設定を行う。
