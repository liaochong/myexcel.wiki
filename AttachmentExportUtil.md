方法签名（Method）| 描述（Desc）
----------------|-------------
static void export(Workbook workbook, String fileName, HttpServletResponse response) throws IOException|以附件形式导出Excel，其中 **fileName** 为导出后的文件名称，建议不要携带文件后缀名，代码会根据工作簿类型自动添加，以防止设置错误
static void encryptExport(final Workbook workbook, String fileName, HttpServletResponse response, final String password) throws Exception|以附件形式加密导出Excel，其中 **fileName** 为导出后的文件名称，建议不要携带文件后缀名，代码会根据工作簿类型自动添加，以防止设置错误