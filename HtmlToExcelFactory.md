方法签名（Method）| 描述（Desc）
----------------|-------------
static HtmlToExcelFactory readHtml(File htmlFile) throws Exception|读取Html文件
static HtmlToExcelFactory readHtml(String html)|读取字符串形式Html内容
static HtmlToExcelFactory readHtml(File htmlFile, HtmlToExcelFactory htmlToExcelFactory) throws Exception|指定htmlToExcelFactory读取Html文件
ExcelFactory workbookType(WorkbookType workbookType)|设定导出的excel的文件类型，如.xls
ExcelFactory useDefaultStyle()|使用工具包定义的单元格样式，此时自定义的样式将无效
ExcelFactory freezePanes(FreezePane... freezePanes)|窗口冻结，即哪些行、列被冻结，序号从1开始
Workbook build()|根据Html内容以及其他设置构建Excel