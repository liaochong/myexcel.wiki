### DefaultExcelBuilder、DefaultStreamExcelBuilder下拉列表

上述两种产生下拉列表非常简单，只需要一个一个List或者Array，默认成为下拉列表。

```java
@ExcelColumn(title="下拉列表")
List<String> options;
```

### 模板下拉列表

在td单元格上加上属性“dropDownList”，单元格内容如：`选项1,选项2,选项3`，以英文逗号`,`分隔
```html
<td dropDownList>选项1,选项2,选项3</td>
```