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