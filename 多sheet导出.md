### 1.DefaultExcelBuilder、DefaultStreamExcelBuilder
```java
Workbook w1=DefaultExcelBuilder.of(A.class).build(dataList);
// of(class,workbook)
Workbook w2=DefaultExcelBuilder.of(B.class,w1).build(dataList);
```

### 2.模板导出
模板导出情况下，每一个`table`就是一个sheet。