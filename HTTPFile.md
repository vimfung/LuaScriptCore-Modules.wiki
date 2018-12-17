- [简介](#Summary)
- [属性](#Properties)
  - [path](#path)
  - [mimeType](#mimetype)
  - [transferEncoding](#transferencoding)

## Summary

在进行HTTP文件上传时，需要用到该类型来描述本地文件并传递给`HTTPTask`。

###### 继承

`HTTPFile` > `Object`

###### 支持平台

`iOS` `Android` `Unity3D`

## Properties

### path

上传文件的本地路径，为绝对路径。

###### 类型

`String`

***

### mimeType

上传文件的内容类型，例如：jpg图片文件对应的MIME为`image/jpg`，默认为`application/octet-stream`。

###### 类型

`String`

***

### transferEncoding

在上传过程中的传输编码类型

###### 类型

`String`



