目前只支持Bean列表方式导出csv文件。

```java
Csv csv = CsvBuilder.of(People.class).build(getDataList());
AttachmentExportUtil.export(csv.getFilePath(), "test.csv", response);
```

`Bean定义`
```java
public class People {

    @ExcelColumn(order = 0, title = "姓名")
    private String name;

    @ExcelColumn(order = 1, title = "年龄")
    private Integer age;

    @ExcelColumn(order = 2, title = "性别")
    private String gender;
}
```
> 注解请移步：[注解](https://github.com/liaochong/myexcel/wiki/Annotation)