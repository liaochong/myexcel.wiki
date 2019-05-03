1. 在`td`上添加属性：`formula`，无需设定具体值
```html
<table>
    <tr>
        <td>1</td>
    </tr>
    <tr>
        <td>19</td>
    </tr>
    <tr>
        <td formula>SUM(A1:A2)</td>
    </tr>
</table>
```

2. `td`中书写具体的公式即可，如：`SUM(A1:A2)`