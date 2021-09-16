### 多级标题-写
多级表头，针对的是DefaultExcelBuilder、DefaultStreamExcelBuilder，效果如下：

![](https://github.com/liaochong/myexcel/blob/master/example/src/main/resources/20190730095423.jpg)

#### 实现方式
```java
@ExcelColumn(title="拓展信息->年龄")
Integer age
```
默认以`->`作为分隔符，也可自定义分隔符：`@ExcelModel(titleSeparator="#")`
```java
@ExcelColumn(title="拓展信息#年龄")
Integer age
```
如采用动态构建，即使用`titles(List<String> titles)`，代码如下：
```java
List<String> titles=new ArrayList<>();
titles.add("拓展信息->年龄");
```

### 多级标题-读