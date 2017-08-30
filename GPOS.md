# GPOS表

GPOS表處理字符的位置調整。

目前，GPOS表在各種實作環境下的支援程度差異很大。

## 主要的GSUB功能

|功能名|InDesign選單名稱(補充)   |Lookup方式(例) |備註|
|:---:|---|---|---|
|[mark](http://www.microsoft.com/typography/otspec/features_ko.htm#mark)|符號定位至字母|4, 5|
|[mkmk](http://www.microsoft.com/typography/otspec/features_ko.htm#mkmk)|符號定位至符號|6|
|[cpsp](http://www.microsoft.com/typography/otspec/features_ae.htm#cpsp)|全大寫字母的理想間距|1|
|[palt](http://www.microsoft.com/typography/otspec/features_pt.htm#palt)|將全形文字設為比例寬度|1|
|[vpal](http://www.microsoft.com/typography/otspec/features_uz.htm#vpal)|(直排)將全形文字設為比例寬度|1|
|[kern](http://www.microsoft.com/typography/otspec/features_ko.htm#kern)|Kerning|2|
|[vkrn](http://www.microsoft.com/typography/otspec/features_uz.htm#vkrn)|垂直Kerning|2|
|[halt](http://www.microsoft.com/typography/otspec/features_fj.htm#halt)|將全形字元設為半形寬度|1|
|[vhal](http://www.microsoft.com/typography/otspec/features_uz.htm#vhal)|(直排)將全形文字設為半形寬度|1|

## Lookup方式

|編號|名稱|說明|
|:-:|--|--|
|1|[Single adjustment](http://www.microsoft.com/typography/otspec/gpos.htm#SP)|單獨位置調整|
|2|[Pair adjustment](http://www.microsoft.com/typography/otspec/gpos.htm#PP)|Kerning|
|3|[Cursive attachment](http://www.microsoft.com/typography/otspec/gpos.htm#CAP)|連接手寫體|
|4|[MarkToBase attachment](http://www.microsoft.com/typography/otspec/gpos.htm#MBP)|連接文字與符號|
|5|[MarkToLigature attachment](http://www.microsoft.com/typography/otspec/gpos.htm#MLP)|連接連字與符號|
|6|[MarkToMark attachment](http://www.microsoft.com/typography/otspec/gpos.htm#MMP)|連接符號與符號|
|7|[Context positioning](http://www.microsoft.com/typography/otspec/gpos.htm#CP)|根據前後文進行位置調整|
|8|[Chained Context positioning](http://www.microsoft.com/typography/otspec/gpos.htm#CCP)|根據前後文進行連鎖位置調整|
|9|[Extension positioning](http://www.microsoft.com/typography/otspec/gpos.htm#EP)|擴充位置調整|

## AFDKO語法

在AFDKO編寫GPOS語法時，要寫在`feature`區塊。並使用`position`指令，可簡寫為`pos`。如：

    feature palt {
        position one <-80 0 -160 0>;
    } feature palt;


### LookupType 1 單一字符調整

    position one <-80 0 -160 0>;	# 將 one 字符左右都縮減 80 單位

其中位置的描述方式為：

    <x方向位置, y方向位置, x方向前進, y方向前進>
    
    <-80 0 -160 0>    # x 位置調整 -80， x 寬度調整 -160

### LookupType 2 一對多

    pos T [a c o] -60;    # T 後面跟隨 a, c, o 時，少前進60單位

在kern功能時數值部分影響x方向前進量，在vkrn時影響y方向前進量。

### LookupType 3 連接手寫體

TBD

### LookupType 4 連接符號至文字

TBD

### LookupType 5 連接符號至連字

TBD

### LookupType 6 連接符號至符號

TBD

    sub f i by f_i;

## 常見功能說明

### palt, vpal 比例寬文字

TBD

### mark, mkmk 文字重音符號等

TBD
