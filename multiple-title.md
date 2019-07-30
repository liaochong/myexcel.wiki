多级表头，针对的是DefaultExcelBuilder、DefaultStreamExcelBuilder，效果如下：

![](https://github.com/liaochong/myexcel/blob/master/example/src/main/resources/20190730095423.jpg)

### 实现方式
```java
@ExcelColumn(title="拓展信息->年龄")
Integer age
```
默认以`->`作为分隔符，也可自定义分隔符：`@ExcelTable(titleSeparator="#")`
```java
@ExcelColumn(title="拓展信息#年龄")
Integer age
```