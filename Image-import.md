Picture import is only supported by DefaultExcelReader. The attribute type is' InputStream ', and the actual assignment type is' ByteArrayInputStream'.
```java
class People {
   @ExcelColumn(index=0)
   InputStream picture;
}
```