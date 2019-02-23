Html2excel，是一个可直接使用Html文件，或者使用内置的Freemarker、Groovy、Beetl等模板引擎Excel构建器生成的Html文件，以Html文件中的Table作为Excel模板来生成任意复杂布局的Excel的工具包，支持.xls、.xlsx格式，支持对背景色、边框、字体等进行个性化设置，支持合并单元格，同时也提供了简单列表形式的Excel构建器，方便快捷导出美观、海量数据的Excel。

Html2excel, is a toolkit that can directly use Html files, or use the built-in Freemarker, Groovy, Beetl and other template engine Excel builder to generate Html files, and use the Table in the Html file as an Excel template to generate Excel of any complex layout. Supports .xls and .xlsx formats, supports personalization of background colors, borders, fonts, etc., and supports merging of cells,at the same time also provides a simple list of Excel builder, easy to quickly export beautiful, massive data of Excel.

定位 | Target
-------------
主要用于生成复杂布局的Excel，复杂布局指的是包含多种不规则合并单元格、背景色、字体大小、斜体等。

Mainly used to generate excels for complex layouts. Complex layouts refer to a variety of irregular merged cells, background colors, font sizes, italics, and more.

优势 | Advantages
------------------
- **可生成任意复杂表格**：本工具使用迭代单元格方式进行Excel绘制，可生成任意复杂度Excel，自适应宽度、高度；
- **零学习成本**：使用Html作为模板，学习成本几乎为零；
- **支持常用背景色、边框、字体等样式设置**：具体参见下方Style-support（样式支持）部分；
- **支持.XLS、.XLSX**：支持生成.xls、.xlsx后缀的Excel；
- **支持低内存SXSSF模式**：支持低内存的SXSSF模式，可利用极低的内存生成.xlsx；
- **支持生产者消费者模式导出**：支持生产者消费者模式导出，无需一次性获取所有数据，分批获取数据配合SXSSF模式实现真正意义上海量数据导出；
- **支持多种模板引擎**：已内置Freemarker、Groovy、Beetl等常用模板引擎Excel构建器（详情参见文档[Getting started](https://github.com/liaochong/html2excel/wiki/Getting-started)），默认内置Beetl模板引擎（推荐引擎，[Beetl文档](http://ibeetl.com/guide/#beetl)）；
- **提供默认Excel构建器，直接输出简单Excel**：无需编写任何Html，已内置默认模板，可直接根据POJO数据列表输出；
- **支持一次生成多sheet**：以table作为sheet单元，支持一份Excel文档中多sheet导出；

依赖 | Dependency
-----------------
Maven
```xml
<dependency>
  <groupId>com.github.liaochong</groupId>
  <artifactId>html2excel</artifactId>
  <version>1.4.1</version>
</dependency>
```

Gradle
```xml
compile group: 'com.github.liaochong', name: 'html2excel', version: '1.4.1'
```

Ivy
```xml
<dependency org="com.github.liaochong" name="html2excel" rev="1.4.1"/>
```

其它方式请参见：https://search.maven.org/artifact/com.github.liaochong/html2excel

For other ways, see website https://search.maven.org/artifact/com.github.liaochong/html2excel

开始使用 | Getting started
-------------------------
https://github.com/liaochong/html2excel/wiki/Getting-started

样式支持 | Style support
----------------------
https://github.com/liaochong/html2excel/wiki/Style-support

操作API接口 | Operation API
--------------------------
https://github.com/liaochong/html2excel/wiki/Operation-API

常见使用问题 | Frequently Asked Questions
--------------------------
https://github.com/liaochong/html2excel/wiki/Frequently-Asked-Questions

自定义ExcelBuilder | Custom
--------------------------
https://github.com/liaochong/html2excel/wiki/Custom-extend

异常说明 | Exception
-------------------
https://github.com/liaochong/html2excel/wiki/Exception

版本日志 | Version log
---------------------
https://github.com/liaochong/html2excel/wiki/Version-log