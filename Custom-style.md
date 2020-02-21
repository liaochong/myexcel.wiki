> This module is only for `DefaultExcelBuilder` and `DefaultStreamExcelBuilder`. Template building is supported naturally.

### Title style customization
```java
@ExcelColumn(style={"title->color:red","cell->color:green"})
Integer age;
```

### Content line style customization
```java
@ExcelColumn(style="cell->color:green")
Integer age;
```
Use `- >` separator:
* `title` indicates that the style is for the title;
* `cell ` indicates that the style is for the content line;
* `odd` indicates that the style is for odd content lines;
* `even` indicates that the style is for even content lines;

> DefaultStreamExcelBuilder is set to be used for mass data export, so all styles are removed by default. If you want styles, you need to call the 'hasstyle' method first to enable styles.

For specific style support, please move to:[https://github.com/liaochong/myexcel/wiki/Style-support](https://github.com/liaochong/myexcel/wiki/Style-support)
