流式导出与默认导出不同之处在于：流式导出采用生产者消费者模式，允许分批获取数据，分批写入Excel，且默认采用SXSSF模式，内存占用量极低，真正意义上实现海量数据导出。

使用流式导出分为三步：
1. 导出配置
```java
DefaultStreamExcelBuilder streamExcelBuilder = DefaultStreamExcelBuilder.of(ArtCrowd.class)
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

`示例：`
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
```java
/**
* 方式三：生产者消费者模式导出，设置Excel容量（capacity(10_000)），最后导出多个文件（buildAsPaths）
*/
@GetMapping("/default/excel/stream/example")
public void streamBuild(HttpServletResponse response) throws Exception {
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
    List<Path> paths = defaultExcelBuilder.buildAsPaths();
    // do something
}

/**
* 方式四：生产者消费者模式导出，设置Excel容量（capacity(10_000)），最后导出zip压缩包（buildAsZip）
*/
@GetMapping("/default/excel/stream/example")
public void streamBuild(HttpServletResponse response) throws Exception {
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
    AttachmentExportUtil.exportAsZip(zip,"finalName");
}


// 数据获取
private List<ArtCrowd> getDataList() {
    List<ArtCrowd> dataList = new ArrayList<>(1000);
    for (int i = 0; i < 1000; i++) {
        ArtCrowd artCrowd = new ArtCrowd();
        if (i % 2 == 0) {
            artCrowd.setName("张三");
            artCrowd.setAge(19);
            artCrowd.setGender("Man");
            artCrowd.setPaintingLevel("一级证书");
            artCrowd.setDance(false);
            artCrowd.setAssessmentTime(LocalDateTime.now());
            artCrowd.setHobby("摔跤");
        } else {
            artCrowd.setName("李四");
            artCrowd.setAge(18);
            artCrowd.setGender("Woman");
            artCrowd.setPaintingLevel("一级证书");
            artCrowd.setDance(true);
            artCrowd.setAssessmentTime(LocalDateTime.now());
            artCrowd.setHobby("钓鱼");
        }
        dataList.add(artCrowd);
    }
    return dataList;
}

public class People {

    @ExcelColumn(order = 1, title = "姓名",groups = People.class)
    private String name;

    @ExcelColumn(order = 2, title = "年龄")
    private Integer age;

    @ExcelColumn(order = 3, title = "性别")
    private String gender;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }

    public String getGender() {
        return gender;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }
}

@ExcelTable(sheetName = "艺术生")
public class ArtCrowd extends People {

    @ExcelColumn(order = 4,groups = String.class)
    private String paintingLevel;

    @ExcelColumn(order = 5, title = "是否会跳舞", groups = {People.class})
    private boolean dance;

    @ExcelColumn(order = 6, title = "考核时间", dateFormatPattern = "yyyy-MM-dd HH:mm:ss", groups = {People.class, String.class})
    private LocalDateTime assessmentTime;

    @ExcludeColumn
    private String hobby;

    public String getPaintingLevel() {
        return paintingLevel;
    }

    public void setPaintingLevel(String paintingLevel) {
        this.paintingLevel = paintingLevel;
    }

    public boolean isDance() {
        return dance;
    }

    public void setDance(boolean dance) {
        this.dance = dance;
    }

    public LocalDateTime getAssessmentTime() {
        return assessmentTime;
    }

    public void setAssessmentTime(LocalDateTime assessmentTime) {
        this.assessmentTime = assessmentTime;
    }

    public String getHobby() {
        return hobby;
    }

    public void setHobby(String hobby) {
        this.hobby = hobby;
    }
}
```
导出使用注解 
1. @ExcelTable(includeAllField,excludeParent,workbookType,sheetName,rowAccessWindowSize,useFieldNameAsTitle,defaultValue)
2. @ExcludeColumn
3. @ExcelColumn(title,order,dateFormatPattern,groups,defaultValue)

对应注解详情请见：[注解](https://github.com/liaochong/myexcel/wiki/Annotation)