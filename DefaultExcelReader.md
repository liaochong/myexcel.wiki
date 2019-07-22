方法签名（Method）| 描述（Desc）
----------------|-------------
static DefaultExcelReader<T> of(Class<?> dataType)|根据需要操作的数据类型获取该类的实例对象，所有操作基于该实例对象
DefaultExcelReader<T> sheet(int index)|设置需要导入的sheet索引，默认为0，即第一个sheet
DefaultExcelReader<T> rowFilter(Predicate<Row> rowFilter)|行过滤器，只导入符合rowFilter的行
SaxExcelReader<T> beanFilter(Predicate<T> beanFilter)|过滤bean
~~DefaultExcelReader<T> parallelRead()~~|~~设置是否并行读取~~ 2.4.0版本废弃
List<T> read(@NonNull InputStream fileInputStream) throws Exception|读取文件流
List<T> read(@NonNull InputStream fileInputStream, String password) throws Exception|使用密码读取文件流
List<T> read(@NonNull File file) throws Exception|读取文件
List<T> read(@NonNull File file, String password) throws Exception|使用密码读取文件
void readThen(@NonNull File file,Consumer<T> consumer) throws Exception|读取一行处理一行
void readThen(@NonNull File file, String password,Consumer<T> consumer) throws Exception|使用密码读取一行处理一行
void readThen(@NonNull InputStream fileInputStream,Consumer<T> consumer) throws Exception|读取一行处理一行
void readThen(@NonNull InputStream fileInputStream, String password,Consumer<T> consumer) throws Exception|使用密码读取一行处理一行