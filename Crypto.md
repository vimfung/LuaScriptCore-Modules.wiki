- [简介](#Summary)
- [类方法](#Class-methods)
  - [md5](#md5)
  - [sha1](#sha1)
  - [hmacMD5](#hmacMD5)
  - [hmacSHA1](#hmacSHA1)

## Summary

该类型提供了与加解密有关的功能

###### 继承

`Crypto` > `Object`

###### 支持平台

`iOS` `Android` `Unity3D`

## Class Methods

### md5

对数据使用MD5

###### 声明

`function Crypto:md5(data);`

###### 参数

- data 需要MD5的数据

###### 返回值

MD5后的数据

***

### sha1

对数据使用SHA1

###### 声明

`function Crypto:sha1(data);`

###### 参数

- data 需要SHA1的数据

###### 返回值

SHA1后的数据

***

### hmacMD5

对数据使用HMAC-MD5

###### 声明

`function Crypto:hmacMD5(data, key);`

###### 参数

- data 需要HMAC-MD5的数据
- key 密钥

###### 返回值

HMAC-MD5后的数据

***

### hmacSHA1

对数据使用HMAC-SHA1

###### 声明

`function Crypto:hmacSHA1(data);`

###### 参数

- data 需要HMAC-SHA1的数据
- key 密钥

###### 返回值

HMAC-SHA1后的数据
