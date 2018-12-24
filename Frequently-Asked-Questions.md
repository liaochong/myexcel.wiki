1.工具包是否支持jdk6、jdk7？
------------------------
Html2excel所有版本均只支持jdk8

2.Response流输出文件名称如何支持中文？
------------------------------
使用URLEncoder.encode进行编码：`URLEncoder.encode("测试.xlsx", StandardCharsets.UTF_8.name())`。
整体例子如下：
```xml
/**
* use non-default-style excel builder
*
* @param response response
*/
@GetMapping("/freemarker/build")
public void build(HttpServletResponse response) {
      ExcelBuilder excelBuilder = new FreemarkerExcelBuilder();
      Workbook workbook = excelBuilder.template("/templates/freemarker_template.ftl").build(new HashMap<>());
      try {
          response.setCharacterEncoding(CharEncoding.UTF_8);
          response.addHeader("Content-Disposition", "attachment;filename=" + URLEncoder.encode("测试.xlsx", StandardCharsets.UTF_8.name()));
          workbook.write(response.getOutputStream());
      } catch (IOException e) {
          e.printStackTrace();
      }
}
```
3.模板文件可以存放的位置有哪些？
--------------------------
目前默认支持的模板引擎有：Freemarker、Beetl、Groovy template engine，使用上述默认ExcelBuilder创建Excel时，模板文件只能放在classpath下，如resources下

4.性能说明
---------
第三代酷睿i5，双核，8G内存环境下3万单元格数据处理约6秒，因本工具主要是针对复杂布局的excel（包含样式等）导出，因此性能上会缺失些，当然这也是后续需要不断完善的目标之一，计划在1月份的1.3.0版本及以后会增加海量数据的csv导出，敬请关注！