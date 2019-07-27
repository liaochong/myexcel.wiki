### 模板设置
1. 超链接
`<td url="http://www.google.com" style="color:blue">谷歌</td>`

2. 邮件
`<td email="mailto:poi@apache.org?subject=Hyperlinks" style="color:blue">邮件地址</td>`


### Bean设置
```java
@ExcelColumn(linkType=LinkType.URL)
String url;
```
