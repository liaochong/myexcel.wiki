默认情况下，程序会自动判别单元格内容类型，目前自动识别类型有以下三种：
1. String
2. Double
3. Boolean

时间类型暂时以字符串形式输出。

如需指定单元格数据类型，设置为字符串类型数据可做如下操作：

在`td`上增加属性`string`设置该单元格类型为字符串
```html
<table>
    <tr>
        <td string>19</td>
    </tr>
</table>
```

设置为数值类型数据可做如下操作：

在`td`上增加属性`double `设置该单元格类型为数值
```html
<table>
    <tr>
        <td double>19</td>
    </tr>
</table>
```
设置为布尔类型数据可做如下操作：

在`td`上增加属性`boolean`设置该单元格类型为布尔
```html
<table>
    <tr>
        <td boolean>true</td>
    </tr>
</table>
```
