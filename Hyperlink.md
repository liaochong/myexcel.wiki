### Template
1. Hyperlink
* `<td url="http://www.google.com" style="color:blue">Google</td>`
* `<td><a href="http://www.google.com">google</a></td>`

2. Mail
* `<td email="mailto:poi@apache.org?subject=Hyperlinks" style="color:blue">mailing address</td>`
* `<td style="color:blue"><a href="mailto:poi@apache.org?subject=Hyperlinks">email address</a></td>`


### Bean
```java
@ExcelColumn(linkType=LinkType.URL)
String url;
```
For example, if the URL is separated by `->`, the first place will be used as the hyperlink to display the content, and the second place will be used as the actual hyperlink, for example, `Google -> http://www.google.com`