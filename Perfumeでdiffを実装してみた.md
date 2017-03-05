以前からUNIXのdiffコマンドのアルゴリズムに興味があったのでPerfumeで実装してみました。

diffとはテキストファイルの行単位の差異を調べて違う部分を表示してくれるアレですね。

アルゴリズムを調べるにあたって以下のサイトを参照にしました。
* [レコメンデーションとエディットグラフ ](http://www.atmarkit.co.jp/ait/articles/0905/01/news097_2.html)
* [文書比較（diff）アルゴリズム](http://hp.vector.co.jp/authors/VA007799/viviProg/doc5.htm)

これらの文書を読んで、ふたつのテキスト間の差異をエディットグラフという構造で表すということがわかりました。


      1: defun diff (bpath apath display-graph: disp) {
      2:     b-src ::= vector(-1);     # before file id array and append never match mark every source list top
      3:     a-src ::= vector(-2);     # after file id array and append never match mark every source list top
      4:     src-id ::= dict;          # source -> id dict
      5:     id-src ::= dict;          # id -> source dict
      6:
      7:     # read before file
      8:     bpath ::= "" . $bpath;
      9:     if [$bpath = "-"] {bpath := "/dev/tty"};
     10:     bfile := `File($bpath);
     11:     $bfile each do: {| r |
     12:         if [$src-id set? $r] {
     13:             id ::= $src-id get $r;
     14:             $b-src append! $id;
     15:         } {
     16:             id ::= [$src-id len] + 1;
     17:             $src-id set $r $id;
     18:             $id-src set $id $r;
     19:             $b-src append! $id;
     20:         };
     21:     };
     22:     $bfile close;
     23:
     24:     # read after file
     25:     apath ::= "" . $apath;
     26:     if [$apath = "-"] {apath := "/dev/tty"};
     27:     afile := `File($apath);
     28:     $afile each do: {| r |
     29:         if [$src-id set? $r] {
     30:             id ::= $src-id get $r;
     31:             $a-src append! $id;
     32:         } {
     33:             id ::= [$src-id len] + 1;
     34:             $src-id set $r $id;
     35:             $id-src set $id $r;
     36:             $a-src append! $id;
     37:         };
     38:     };
     39:     $afile close;
     40:
     41:     # display edit graph
     42:     if [set? disp] {
     43:         _dsw := nil;
     44:         println "# Before source list(b): " $b-src;
     45:         println "# After source list(a):  " $a-src;
     46:         println "# Edit graph:";
     47:         println "#   \\ (a)";
     48:         0 each to: [[$b-src len] - 1] do: {| bidx |
     49:             if $_dsw {print "#     "} {print "# (b) "; _dsw := t};
     50:             0 each to: [[$a-src len] - 1] do: {| aidx |
     51:                 print [if [diff-has-slant $bidx $aidx $b-src $a-src] {result "\\"} {result "."}];
     52:             };
     53:             println;
     54:         };
     55:     };
     56:
     57:     # walk throw edit graph
     58:     bmax ::= [$b-src len] - 1;
     59:     amax ::= [$a-src len] - 1;
     60:     bcost := -1;                        # cost for down move, -1 is slant not found
     61:     acost := -1;                        # cost for right move, -1 is slant not founc
     62:     broot := 0;                         # root for b-axis, start point is 0
     63:     aroot := 0;                         # root for a-axis, start point is 0
     64:     path := ();                         # collect walked path
     65:     bcost-avail := nil;
     66:
     67:     while {or [$broot < $bmax] [$aroot < $amax]} do: {
     68:         if [$broot = $bmax] {
     69:             # position is bottom, move right to end
     70:             $aroot ++;
     71:             $path append! (a $a-src,$aroot);
     72:             continue;
     73:         };
     74:         if [$aroot = $amax] {
     75:             # position is right, move down to end
     76:             $broot ++;
     77:             $path append! (b $b-src,$broot);
     78:             continue;
     79:         };
     80:
     81:         if [diff-has-slant $broot $aroot $b-src $a-src] {
     82:             # has slant ($broot, $aroot), move slant and cost clear
     83:             $broot ++;
     84:             $aroot ++;
     85:             $path append! (s $a-src,$aroot);
     86:             acost := -1;
     87:             bcost := -1;
     88:             continue;
     89:         };
     90:
     91:         # compute cost down move and right move
     92:         if [and [false? bcost-avail] [$bcost <= -1]] {
     93:             bcost ::= diff-down-cost $broot $bmax $aroot $amax $b-src $a-src;
     94:         };
     95:         if [$acost <= -1] {
     96:             acost ::= diff-right-cost $broot $bmax $aroot $amax $b-src $a-src;
     97:         };
     98:
     99:         bcost-avail := nil;
    100:         if [$bcost = $acost] {
    101:             # if down cost equal right cost, then move down.
    102:             $broot ++;
    103:             $path append! (b $b-src,$broot);
    104:             acost := -1;
    105:             if [$bcost = -1] {bcost-avail := t} {$bcost --};
    106:             continue;
    107:         };
    108:
    109:         if [$acost <= -1] {
    110:             # right move cost unavailable, move down
    111:             $broot ++;
    112:             $path append! (b $b-src,$broot);
    113:             acost := -1;
    114:             $bcost --;
    115:             continue;
    116:         };
    117:
    118:         if [$bcost <= -1] {
    119:             # down move cost unavailable, move right
    120:             $aroot ++;
    121:             $path append! (a $a-src,$aroot);
    122:             $acost --;
    123:             bcost := -1;
    124:             continue;
    125:         };
    126:
    127:        if [$bcost < $acost] {
    128:             # right move cost weak than down move cost, move down
    129:             $broot ++;
    130:             $path append! (b $b-src,$broot);
    131:             acost := -1;
    132:             $bcost --;
    133:             continue;
    134:         } {
    135:             # down move cost weak than right move cost, move right
    136:             $aroot ++;
    137:             $path append! (a $a-src,$aroot);
    138:             $acost --;
    139:             bcost := -1;
    140:             continue;
    141:         };
    142:     };
    143:
    144:     # display path
    145:     if [set? disp] {
    146:         println "# Path: " $path;
    147:     };
    148:
    149:     # display diff source
    150:     $path each do: {| i |
    151:         (c s) := $i;
    152:         case $c
    153:             b {println "- " $id-src,$s}
    154:             a {println "+ " $id-src,$s}
    155:             s {println "  " $id-src,$s}
    156:         ;
    157:     };
    158: };
    159:
    160: defun diff-has-slant (bidx aidx b-src a-src) {
    161:     try {
    162:         if [$b-src,[$bidx + 1] = $a-src,[$aidx + 1]] {
    163:             return t;
    164:         };
    165:         return nil;
    166:     } catch: {return nil};
    167: };
    168:
    169: defun diff-down-cost (broot bmax aroot amax b-src a-src) {
    170:     cost := 1;
    171:     [$broot + 1] each to: $bmax do: {| bidx |
    172:         if [diff-has-slant $bidx $aroot $b-src $a-src] {return $cost};
    173:         $cost ++;
    174:     };
    175:     return -1;
    176: };
    177:
    178: defun diff-right-cost (broot bmax aroot amax b-src a-src) {
    179:     cost := 1;
    180:     [$aroot + 1] each to: $amax do: {| aidx |
    181:         if [diff-has-slant $broot $aidx $b-src $a-src] {return $cost};
    182:         $cost ++;
    183:     };
    184:     return -1;
    185: };
