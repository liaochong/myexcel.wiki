* <a href="#width">宽度（width）</a>
* <a href="#height">高度（height）</a>
* <a href="#background">背景色（background）</a>
* <a href="#border">边框（border）</a>
* <a href="#font">字体（font）</a>
* <a href="#align">对齐方式（align）</a>
* <a href="#visibility">隐藏（visibility）</a>
* <a href="#word-break">自动换行（word-break）</a>
***

<a id="width">宽度</a>（widht）

CSS|Value|Example
---------|-----|---
width|数值，如15px|style="width: 15px"

***

<a id="height">高度</a>（height）

CSS|Value|Example
---------|-----|---
height|数值，如15px，特别注意⚠️：如模板使用，该样式只能放置在 tr 上|style="height: 15px"

***

<a id="background">背景色</a>（background）

CSS|Value|Example
---------|-----|---
background-color|十六进制：#FFFFFF、RGB：rgb(0,255,255)、常用背景色名称：green，推荐使用十六进制|style="background-color:#ABFF00"

***

<a id="border">边框（border）</a>

CSS|Value|Example
---------|-----|---
bordert-style|thin、dashed、medium、dotted、thick、double、hair、medium_dashed、dash_dot|style="border-style:thin"
border-top-style|thin、dashed、medium、dotted、thick、double、hair、medium_dashed、dash_dot|style="border-top-style:thin"
border-right-style|thin、dashed、medium、dotted、thick、double、hair、medium_dashed、dash_dot|style="border-top-style:thin"
border-bottom-style|thin、dashed、medium、dotted、thick、double、hair、medium_dashed、dash_dot|style="border-top-style:thin"
border-left-style|thin、dashed、medium、dotted、thick、double、hair、medium_dashed、dash_dot|style="border-top-style:thin"

***

<a id="font">字体（font）</a>

CSS|Value|Example
---------|-----|---
color|green|style="color:green;"
font-size|数值：14px（只会截取数值，非数值部分会被删除）|style="font-size:14px"
font-family|Times New Roman（不支持备选字体）|style="font-family:Times New Roman"
font-style|italic|style="font-style:italic"
font-weight|bold|style="font-weight:bold"
text-decoration|line-through、underline|style="text-decoration: underline"
***

<a id="align">对齐方式（align）</a>

CSS|Value|Example
---------|-----|---
text-align|general,left,center,right,fill,justify,center_selection,distributed|style="text-align:center"
vertical-align|top,center,bottom,justify,distributed|style="vertical-align:center"

***
<a id="visibility">隐藏</a>（visibility）

CSS|Value|Example
---------|-----|---
visibility|hidden：隐藏，目前仅设置在tr上生效| < tr style="visibility: hidden" >

***
<a id="word-break">自动换行</a>（word-break）

CSS|Value|Example
---------|-----|---
word-break|break-all：自动换行| < tr style="word-break: break-all" >、< td style="word-break: break-all" >