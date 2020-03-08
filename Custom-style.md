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

### Call method to set style
```java
DefaultExcelBuilder.of(ArtCrowd.class)
                   .style("title->color:red","background-color:green;")
                   .build(dataList);
```

Use `- >` separator:
* `title` indicates that the style is for the title;
* `cell ` indicates that the style is for the content line;
* `odd` indicates that the style is for odd content lines;
* `even` indicates that the style is for even content lines;

For specific style support, please move to:[https://github.com/liaochong/myexcel/wiki/Style-support](https://github.com/liaochong/myexcel/wiki/Style-support)
