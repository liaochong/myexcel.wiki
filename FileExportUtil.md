方法签名（Method）| 描述（Desc）
----------------|-------------
static void export(Workbook workbook, File file) throws IOException|导出Excel到某个文件中，无需后缀名，代码会根据工作簿类型自动添加，以防止设置错误
static void encryptExport(final Workbook workbook, File file, final String password) throws Exception|加密导出Excel到某个文件中，无需后缀名，代码会根据工作簿类型自动添加，以防止设置错误