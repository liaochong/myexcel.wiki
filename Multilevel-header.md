Multi level header, for defaultexcelbuilder and defaultstreamexcelbuilder, is used as follows:

![](https://github.com/liaochong/myexcel/blob/master/example/src/main/resources/20190730095423.jpg)

### Realization way
```java
@ExcelColumn(title="拓展信息->年龄")
Integer age
```
By default, `->` is used as the separator. You can also customize the separator:`@ExcelTable(titleSeparator="#")`
```java
@ExcelColumn(title="拓展信息#年龄")
Integer age
```
If dynamic construction is adopted, i.e., `titles (List<String> titles)`, the code is as follows:
```java
List<String> titles=new ArrayList<>();
titles.add("拓展信息->年龄");
```