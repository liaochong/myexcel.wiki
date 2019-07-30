本模块仅针对DefaultExcelBuilder、DefaultStreamExcelBuilder，模板构建天然支持。

### 标题（title）样式自定义
```java
@ExcelColumn(style="title->color:red")
Integer age;
```

### 内容行样式自定义
```java
@ExcelColumn(style="cell->color:green")
Integer age;
```
具体样式支持，请移步：[https://github.com/liaochong/myexcel/wiki/Style-support](https://github.com/liaochong/myexcel/wiki/Style-support)
