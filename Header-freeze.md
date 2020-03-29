> This function is only for DefaultExcelBuilder and DefaultStreamExcelBuilder, and the template mode is supported naturally.

Use the `fixedtitles` method
```java
List<ArtCrowd> dataList = this.getDataList();
Workbook workbook = DefaultExcelBuilder.of(ArtCrowd.class)
                                       .fixedTitles()
                                       .build(dataList);
```