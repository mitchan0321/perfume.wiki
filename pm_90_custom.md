# Pmacsカスタマイズ方法

---
## 準備
1. ホームディレクトリに .pmacs ディレクトリを作成します。

``
    % mkdir ~/.pmacs
``

2. カスタマイズ用のファイルを作成します。

``
    % touch ~/.pmacs/pmacs.conf
    % touch ~/.pmacs/default.key
    (以下のモードキーバンドファイルは必要に応じて作成します)
    % touch ~/.pmacs/Mode-C.key
    % touch ~/.pmacs/Mode-Java.key
    ....
``

## カスタマイズ方法
1. Pmacsの動作に関する設定
$(HOME)/.pmacs/pmacs.conf ファイルには、Pmacsに動作に関する設定を記載します。
ここには、(インストールディレクトリ)/lib/perfume/lib/pmacs.conf で defvar された値を上書きするように設定を記述します。

``
    (例)
    setvar THEME DARK;    # テーマの初期値をダークモードに設定
    setvar BLINK <nil>;   # カーソルをブリンクしない
    $MODE_SELECT_LIST append! ({eq? $suffix "cs"} "Java");  # *.cs ファイルをJavaモードで開く
``

このファイルは、Pmacsが起動時に一度だけ読み込まれ、デフォルトの設定を上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。

2. グローバルに設定するキーバインド
$(HOME)/.pmacs/default.key ファイルには、グローバルに設定したいキーバインドを記載します。

``
    (例)
    setkey KEY_F11 <nil>;       # F11 キーバインドを無効にする
    setkey CTRL_I  smart-indent # TAB キーをグローバルにスマートインデントにする
``

このファイルは、モードの設定が必要になったときに毎回読み込まれ、デフォルトのキーバインドを上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。

3. モード毎に設定するキーバインド
$(HOME)/.pmacs/Mode-[モード名].key ファイルには、モード毎に設定したいキーバインドを記載します。
記載例としては、default.key と同様です。

このファイルは、モードの設定が必要になったときに毎回読み込まれ、デフォルトのキーバインドを上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。
