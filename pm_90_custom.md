# Pmacsカスタマイズ方法

---
## 準備
### 1. ホームディレクトリに .pmacs ディレクトリを作成します。

    % mkdir ~/.pmacs

### 2. カスタマイズ用のファイルを作成します。

    (Pmacsの動作をカスタマイズしたい場合は以下のファイルを作成します)
    % touch ~/.pmacs/pmacs.conf
    
    (デフォルトのキーバインドをカスタマイズしたい場合は以下のファイルを作成します)
    % touch ~/.pmacs/default.key
    
    (以下のモードキーバンドファイルは必要に応じて作成します)
    % touch ~/.pmacs/Mode-C.key
    % touch ~/.pmacs/Mode-Java.key
    ....
    
    (テーマカラーをカスタマイズしたい場合は以下のファイルを作成します)
    % touch ~/.pmacs/theme.conf

``

## カスタマイズ方法
### 1. Pmacsの動作に関する設定
$(HOME)/.pmacs/pmacs.conf ファイルには、Pmacsに動作に関する設定を記載します。
ここには、(インストールディレクトリ)/lib/perfume/lib/pmacs.conf で defvar された値を上書きするように設定を記述します。

    (例)
    setvar THEME DARK;    # テーマの初期値をダークモードに設定
    setvar BLINK <nil>;   # カーソルをブリンクしない
    $MODE_SELECT_LIST append! ({eq? $suffix "cs"} "Java");  # *.cs ファイルをJavaモードで開く

このファイルは、Pmacsが起動時に一度だけ読み込まれ、デフォルトの設定を上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。

### 2. グローバルに設定するキーバインド
$(HOME)/.pmacs/default.key ファイルには、グローバルに設定したいキーバインドを記載します。

    (例)
    setkey KEY_F11 <nil>;       # F11 キーバインドを無効にする
    setkey CTRL_I  smart-indent # TAB キーをグローバルにスマートインデントにする

このファイルは、モードの設定が必要になったときに毎回読み込まれ、デフォルトのキーバインドを上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。

### 3. モード毎に設定するキーバインド
$(HOME)/.pmacs/Mode-[モード名].key ファイルには、モード毎に設定したいキーバインドを記載します。
記載例としては、default.key と同様です。

このファイルは、モードの設定が必要になったときに毎回読み込まれ、各モードのキーバインドを上書きします。
このファイル自身もPerfumeのプログラムなので、行末には ";" を忘れないようにしてください。

### 4. テーマ毎の画面の配色
$(HOME)/.pmacs/theme.conf ファイルは、各テーマごとの色データベースに設定する配色、描画属性（太字、斜体、下線、強調、低輝度、反転など）のカスタマイズを記述します。

    (例)
    case $THEME
    MODERN {
        set-color-name INTERP_PROMPT_HILIGHT      [WUtil color-pair GREEN   WHITE   ] attr: ($A_ITALIC $A_UNDERLINE $A_BOLD);
        set-color-name COMMENT_HILIGHT            [WUtil color-pair WHITE   WHITE   ] attr: ($A_ITALIC $A_DIM);
        set-color-name REGION_HILIGHT             [WUtil color-pair WHITE   WHITE   ] attr: ($A_STANDOUT $A_DIM);
    }
    ;;

変更するテーマは case 文の枝で指定します。set-color-name で色データーベース名を指定します。詳細は lib/pmacs-theme.prfm ファイルを参照してください。
