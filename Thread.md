- [简介](#Summary)
- [构造器](#Constructors)
  - [Thread(handler)](#Threadhandler)
- [实例方法](#Instance-methods)
  - [run](#run)
  
## Summary

lua中并没有真正的线程功能，该类型从原生层作出支持，使用其可以在lua执行真正的线程。其使用如下:

```lua
local t = Thread(function ()
    print("Hello World!");
end);
t:run();
```

###### 继承

`Thread` > `Object`

###### 支持平台

`iOS` `Android`

***

## Constructors

### Thread(handler)

通过传入一个方法来构造线程。构造新的线程后不会立刻执行，需要调用`run`方法来执行线程。

###### 声明

`function Thread(handler);`

###### 参数

handler 用于放入线程执行的方法。

###### 返回值

新的线程对象。

***

## Instance Methods

### run

执行线程

###### 声明

`function Thread:run(arguments);`

###### 参数

- arguments 传入线程方法的参数



