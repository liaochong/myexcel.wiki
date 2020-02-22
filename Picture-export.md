### DefaultExcelBuilder、DefaultStreamExcelBuilder

Image export attribute definition:
```java
@ExcelColumn(fileType = FileType.IMAGE)
File image;
```
⚠️Please note that the property type must be file, and other type support will be added later.

### Template
td cell contains pictures
```html
<td>
   <img src="Absolute path of picture"/>
</td>
```