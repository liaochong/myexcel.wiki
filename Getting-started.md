1.模板引擎选定
------------
1. The following template engine is not introduced by default except Beetl. Users can choose to introduce the introduction in pom.xml according to their needs.（以下模板引擎除Beetl外默认均未被引入，使用者可根据自身需要选择在pom.xml中声明引入）
2. The following template engine version is the lowest version number.（以下模板引擎版本为最低版本号）

```xml
<dependency>
    <groupId>com.ibeetl</groupId>
    <artifactId>beetl</artifactId>
    <version>2.7.23</version>
</dependency>

<dependency>
    <groupId>org.freemarker</groupId>
    <artifactId>freemarker</artifactId>
    <version>2.3.23</version>
</dependency>

<dependency>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy-templates</artifactId>
    <version>2.4.13</version>
</dependency>
```
2.Workbook生成
--------------
1. 已存在html文件，使用这种方式时，html文件不局限于放在项目的classpath下
```java
// get html file
File htmlFile = new File("/Users/liaochong/Downloads/example.html");

// read the html file and use default excel style to create excel
Workbook workbook = HtmlToExcelFactory.readHtml(htmlFile).useDefaultStyle().build();

// this is a example,you can write the workbook to any valid outputstream
OutputStream writer = new FileOutputStream(new File("/Users/liaochong/Downloads/excel.xlsx"));
workbook.write(writer);
```
2. 使用freemarker等模板引擎，具体请参照项目中的example
```java
/**
* use non-default-style excel builder
*
* @param response response
*/
@GetMapping("/freemarker/build")
public void build(HttpServletResponse response) {
      ExcelBuilder excelBuilder = new FreemarkerExcelBuilder();
      Workbook workbook = excelBuilder.template("/templates/freemarker_template.ftl").build(new HashMap<>());

      response.setCharacterEncoding(CharEncoding.UTF_8);
      response.addHeader("Content-Disposition", "attachment;filename=" + new String("freemarker_excel.xlsx".getBytes()));
      try {
         workbook.write(response.getOutputStream());
      } catch (IOException e) {
         e.printStackTrace();
   }
}

/**
* use default-style excel builder
*
* @param response response
*/
@GetMapping("/freemarker/default_style/build")
public void buildWithDefaultStyle(HttpServletResponse response) {
      ExcelBuilder excelBuilder = new FreemarkerExcelBuilder();
      Workbook workbook = excelBuilder.template("/templates/freemarker_template.ftl").useDefaultStyle().build(new HashMap<>());

      response.setCharacterEncoding(CharEncoding.UTF_8);
      response.addHeader("Content-Disposition", "attachment;filename=" + new String("freemarker_excel.xlsx".getBytes()));
      try {
         workbook.write(response.getOutputStream());
      } catch (IOException e) {
         e.printStackTrace();
      }
}

```
3. 默认模板构建器（DefaultExcelBuilder）使用
- 3.1 注解方式（推荐）
```java
List<Child> dataList = new ArrayList<>();
for (int i = 0; i < 500000; i++) {
     Child child = new Child();
     child.setName("liaochong");
     child.setAge(i);
     child.setSex(1);
     child.setIndex(i);
     dataList.add(child);
}
Workbook workbook = DefaultExcelBuilder.getInstance().build(dataList);

@ExcelTable(workbookType = WorkbookType.SXLSX, rowAccessWindowSize = 100, sheetName = "测试")
public static class Child extends Parent {
     @ExcelColumn(order = 3, title = "姓名")
     private String name;

     @ExcludeColumn
     private Integer age;

     public String getName() {
         return name;
     }

     public void setName(String name) {
         this.name = name;
     }

     public Integer getAge() {
         return age;
     }

     public void setAge(Integer age) {
         this.age = age;
     }
}

public static class Parent {

     @ExcelColumn(title = "性别")
     private Integer sex;

     @ExcelColumn(order = -1, title = "index")
     private Integer index;

     public Integer getSex() {
          return sex;
     }

     public void setSex(Integer sex) {
          this.sex = sex;
     }

     public Integer getIndex() {
          return index;
     }

     public void setIndex(Integer index) {
          this.index = index;
     }
}
```
- 3.2 自定义方式
```java
// title
List<String> titles = new ArrayList<>();
titles.add("姓名");
titles.add("年龄");

// field display order
List<String> order = new ArrayList<>();
order.add("name");
order.add("age");

// display data
List<TestDO> dataList = this.getData();

Workbook workbook = DefaultExcelBuilder.getInstance()
                                    .sheetName("default example")
                                    .titles(titles)
                                    .fieldDisplayOrder(order)
                                    .build(dataList);

private List<TestDO> getData(){
  TestDO testDO = new TestDO();
  testDO.setName("张三");
  TestDO testDO1 = new TestDO();
  testDO1.setName("李四");

  TestDO testDO2 = new TestDO();
  testDO2.setName("王五");
  testDO2.setAge(15);
  TestDO testDO3 = new TestDO();
  testDO3.setName("陈六");
  testDO3.setAge(25);

  List<TestDO> dataList = new ArrayList<>();
  dataList.add(testDO);
  dataList.add(testDO1);
  dataList.add(testDO2);
  dataList.add(testDO3);
  
  return dataList;
}
```
#### 注解说明
注解（Annotation）|位置（Position）|方法（Method）|说明（Desc）
-----------------|---------------|---------|-------------
@ExcelTable|Class|<li>includeAllField：是否导出该类的所有字段，默认为true</li><li>excludeParent：是否排出父类字段，默认为false</li><li>workbookType：设置工作簿类型，默认WorkbookType.XLSX</li><li>sheetName：设置导出的工作簿sheet名称</li><li>rowAccessWindowSize：设置当工作簿类型为WorkbookType.SXLSX时，内存中最大行数</li>|设置导出excel的公共属性
@ExcelColumn|Field|<li>title：该字段对应导出列标题</li><li>order：该字段对应的导出展示顺序，默认为0，越大越靠后</li><li>dateFormatPattern：当字段类型为时间类型时生效，用于设置该时间类型字段格式化</li>|设置导出字段属性
@ExcludeColumn|Field|-|排除该字段的导出

#### 生成示例
![avatar](https://raw.githubusercontent.com/wiki/liaochong/html2excel/default-excel-example.png)
> DefaultExcelBuilder生成的excel默认双行淡绿背景色，标题行字体加粗、居中

4. Set Excel sheet name：Add `<caption>sheet名称</caption>` to Table
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
</head>
<body>
	<table>
		<caption>sheet名称</caption>
		<thead>
			<tr>
				<th></th>
				<th></th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td></td>
				<td></td>
			</tr>
		</tbody>
	</table>
</body>
</html>
```