流式导出与默认导出不同之处在于：流式导出采用生产者消费者模式，允许分批获取数据，分批写入Excel，且默认采用SXSSF模式，内存占用量极低，真正意义上实现海量数据导出，另外，流式导出支持zip压缩包等独有特性。

使用流式导出分为三步：
1. 导出配置
```java
DefaultStreamExcelBuilder streamExcelBuilder = DefaultStreamExcelBuilder
        .of(ArtCrowd.class)
        .threadPool(Executors.newFixedThreadPool(10))// 线程池，可选
        .capacity(10_000)// 容量设定，在主动划分excel使用，可选
        .start();
```
2. 数据追加
```java
streamExcelBuilder.append(dataList);
```
3. 完成构建
```java
Workbook workbook = streamExcelBuilder.build();
```

`附件导出示例：`
```java
DefaultStreamExcelBuilder streamExcelBuilder = DefaultStreamExcelBuilder.of(ArtCrowd.class)
        .threadPool(Executors.newFixedThreadPool(10))
        .start();
// 多线程异步获取数据并追加至excel，join等待线程执行完成
List<CompletableFuture> futures = new ArrayList<>();
for (int i = 0; i < 100; i++) {
    CompletableFuture future = CompletableFuture.runAsync(() -> {
        List<ArtCrowd> dataList = this.getDataList();
        // 数据追加
        defaultExcelBuilder.append(dataList);
    });
    futures.add(future);
}
futures.forEach(CompletableFuture::join);
// 最终构建
Workbook workbook = defaultExcelBuilder.build();
AttachmentExportUtil.export(workbook, "艺术生信息", response);
```
`多文件导出示例：`
> 设置Excel容量（capacity(10_000)）
```java
DefaultStreamExcelBuilder defaultExcelBuilder = DefaultStreamExcelBuilder.of(ArtCrowd.class)
        .threadPool(Executors.newFixedThreadPool(10))
        .capacity(10_000)
        .start();
// 多线程异步获取数据并追加至excel，join等待线程执行完成
List<CompletableFuture> futures = new ArrayList<>();
for (int i = 0; i < 100; i++) {
    CompletableFuture future = CompletableFuture.runAsync(() -> {
        List<ArtCrowd> dataList = this.getDataList();
        // 数据追加
        defaultExcelBuilder.append(dataList);
    });
    futures.add(future);
}
futures.forEach(CompletableFuture::join);
// 最终构建
List<Path> paths = defaultExcelBuilder.buildAsPaths();
// do something
```
`zip导出示例：`
```java
// 显式标明开始构建
DefaultStreamExcelBuilder defaultExcelBuilder = DefaultStreamExcelBuilder.of(ArtCrowd.class)
        .threadPool(Executors.newFixedThreadPool(10))
        .capacity(10_000)
        .start();
// 多线程异步获取数据并追加至excel，join等待线程执行完成
List<CompletableFuture> futures = new ArrayList<>();
for (int i = 0; i < 100; i++) {
    CompletableFuture future = CompletableFuture.runAsync(() -> {
        List<ArtCrowd> dataList = this.getDataList();
        // 数据追加
        defaultExcelBuilder.append(dataList);
    });
    futures.add(future);
}
futures.forEach(CompletableFuture::join);
// 最终构建
Path zip = defaultExcelBuilder.buildAsZip("test");
AttachmentExportUtil.exportAsZip(zip,"finalName.zip");
```
导出使用注解 
1. @ExcelTable(includeAllField,excludeParent,workbookType,sheetName,rowAccessWindowSize,useFieldNameAsTitle,defaultValue)
2. @ExcludeColumn
3. @ExcelColumn(title,order,dateFormatPattern,groups,defaultValue)

对应注解详情请见：[注解](https://github.com/liaochong/myexcel/wiki/Annotation)