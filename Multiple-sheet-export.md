### 1.DefaultExcelBuilder、DefaultStreamExcelBuilder
```java
Workbook workbook1=DefaultExcelBuilder.of(A.class).build(dataList);
// of(class,workbook)
Workbook workbook2=DefaultExcelBuilder.of(B.class , workbook1).build(dataList);
```

### 2.Template export
In the case of template export, each `table` is a sheet.