### release-1.4.1（2019/02/23）
- 新增AttachmentExportUtil、FileExportUtil工具类，导出文件名称无需后缀，主动关闭工作簿，使导出更容易；
- 代码常量优化；
- example中示例代码优化；
- example中模板文件优化，去除非table元素，模板更清晰；

### release-1.4.0（2019/02/13）
- 新增DefaultStreamExcelBuilder流式导出海量数据功能，生产者消费者模式，数据批次构建，极大降低内存占用以及导出时间；
- @ExcelTable新增useFieldNameAsTitle属性，默认为false，允许使用字段名字作为标题；
- @ExcelColumn新增分组属性，允许DefaultExcelBuilder传入分组字段，字段动态选择性导出；
- 缓存由LinkedHashMap修改为WeakHashMap，降低内存占用导致的可能的问题；
- 修正表格因字体大小、加粗导致的自适应宽度失效问题；
- DefaultExcelBuilder新增指定类构建Excel，使用该方式，数据为空时也可导出标题列；
- 修改DefaultExcelBuilder字段格式化方式；
- 修正DefaultExcelBuilder构建Excel数据为空时无法导出标题问题；
- 修正DefaultExcelBuilder设置条件限制不严格问题；
- 修正错误注释；
- 修正模板文件路径必须包含“/”问题，允许只提供文件名称；
- 优化GroovyExcelBuilder设置模板流程，解决模板文件路径可能误加“/”导致的无法找到模板问题；
- 优化ExcelBuilder的build接口参数，不强制要求参数类型为Map<String,Object>，参数改为Map<String,T>；
- 项目基础模块重构，完善接口；
- example项目中示例重构，更清晰、完整；

### release-1.3.1
- 优化精简数据结构，降低内存占用；
- 修复非首行高度无法自适应问题；
- 修复注解@ExcelTable中includeAllField与excludeParent共存问题；
- excel生成流程优化；

### release-1.3.0
- 支持POI的SXSSF模式；
- 优化生成Excel时的内存占用；
- 优化生成Excel时的流程；