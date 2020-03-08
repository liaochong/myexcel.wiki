### 模板设置
1. 超链接
* `<td url="http://www.google.com" style="color:blue">谷歌</td>`
* `<td><a href="http://www.baidu.com">百度</a></td>`

2. 邮件
* `<td email="mailto:poi@apache.org?subject=Hyperlinks" style="color:blue">邮件地址</td>`
* `<td style="color:blue"><a href="mailto:poi@apache.org?subject=Hyperlinks">邮件地址</a></td>`


### Bean设置
```java
@ExcelColumn(linkType=LinkType.URL)
String url;
```
如url以`->`分隔，则分隔第一位作为超链接展示内容，第二位作为实际超链接，如`谷歌->http://www.google.com`