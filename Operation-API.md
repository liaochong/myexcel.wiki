### 操作类：com.github.liaochong.html2excel.core.DefaultExcelBuilder

方法签名（Method）| 描述（Desc）
----------------|-------------
static DefaultExcelBuilder of(Class<?> dataType)|根据需要操作的数据类型获取该类的实例对象，所有操作基于该实例对象
~~ static DefaultExcelBuilder getInstance()~~|获取该类的实例对象，所有操作基于该实例对象，已过期，请使用of方法代替
DefaultExcelBuilder sheetName(String sheetName)|设置导出的excel的sheet名称
DefaultExcelBuilder titles(List<String> titles)|设置excel导出的对应的列标题
DefaultExcelBuilder fieldDisplayOrder(List<String> fieldDisplayOrder)|设置excel导出的对应的字段，其中包含展示顺序
DefaultExcelBuilder workbookType(WorkbookType workbookType)|设置导出的excel的格式，如XLS（.xls）、XLSX（.xlsx）、SXLSX（.xlsx），其中SXLSX（.xlsx）表明采用低内存占用方式生成excel，海量数据导出时建议采用该方式
DefaultExcelBuilder rowAccessWindowSize(int rowAccessWindowSize)|该方法只在workbookType设置为SXLSX生效，设置允许内存中最大保存行数，降低poi的使用内存
Workbook build(List<?> data)|根据指定的数据列表生成最终的workbook

### 操作类：com.github.liaochong.html2excel.core.FreemarkerExcelBuilder

方法签名（Method）| 描述（Desc）
----------------|-------------
ExcelBuilder template(String path)|设置html模板路径
ExcelBuilder rowAccessWindowSize(int rowAccessWindowSize)|设置当生成模式为SXSSF模式时，内存中保留的行数，**请务必在设置workbookType之前设置，否则不生效，此时将采用默认配置-100行**
ExcelBuilder workbookType(WorkbookType workbookType)|设定导出的excel的文件类型，如.xls
ExcelBuilder useDefaultStyle()|使用工具包定义的单元格样式，此时自定义的样式将无效
ExcelBuilder freezePanes(FreezePane... freezePanes)|窗口冻结，即哪些行、列被冻结，序号从1开始
Workbook build(Map<String, Object> data)|根据指定的数据构建Workbook

### 操作类：com.github.liaochong.html2excel.core.BeetlExcelBuilder

方法签名（Method）| 描述（Desc）
----------------|-------------
ExcelBuilder template(String path)|设置html模板路径
ExcelBuilder rowAccessWindowSize(int rowAccessWindowSize)|设置当生成模式为SXSSF模式时，内存中保留的行数，**请务必在设置workbookType之前设置，否则不生效，此时将采用默认配置-100行**
ExcelBuilder workbookType(WorkbookType workbookType)|设定导出的excel的文件类型，如.xls
ExcelBuilder useDefaultStyle()|使用工具包定义的单元格样式，此时自定义的样式将无效
ExcelBuilder freezePanes(FreezePane... freezePanes)|窗口冻结，即哪些行、列被冻结，序号从1开始
Workbook build(Map<String, Object> data)|根据指定的数据构建Workbook