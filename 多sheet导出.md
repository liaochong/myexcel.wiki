### 1.DefaultExcelBuilder、DefaultStreamExcelBuilder
```java
Workbook workbook1=DefaultExcelBuilder.of(A.class).build(dataList);
// of(class,workbook)
Workbook workbook2=DefaultExcelBuilder.of(B.class , workbook1).build(dataList);
```

### 2.模板导出
模板导出情况下，每一个`table`就是一个sheet。
> 如需多`table`导出在同一sheet中，v3.11.3及其后续版本，新增`sheetStrategy(SheetStrategy.ONE_SHEET)`支持