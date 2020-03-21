When using template engines such as `FreemarkerExcelBuilder` to build excel, you can customize the row height as follows:
```html
<tr style="height:30px">
    <td>cell content></td>
</tr>
```
It should be noted that the row height setting can only be set on the `table`, `thead`, `tbody` and `tr` elements, but not on `td`.