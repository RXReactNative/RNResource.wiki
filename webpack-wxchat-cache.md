## 微信公众号 - 遇到缓存问题
线上 - - 不是最新代码，头疼不

#### 一、检查代码
1. 打包脚本的`console commit id` 和 `master 最新的 commit id`是否一致，确认打包是最新代码 <br /> <br />

2. 电脑浏览器 打开 `公众号地址(h5)：https://www.rxsegment.com` 查看`index.html`源码中的

```html
<!-- common.1579181753303.js  bundle.1579181753303.js common和bundle后缀应该是一致的-->
<script type="text/javascript" src="common.1579181753303.js"></script>
<script type="text/javascript" src="bundle.1579181753303.js"></script>
<!-- 1579181753303：时间戳，看看日期，是否为上线日期  -->
<!-- 确认线上是最新代码 -->
```


确认打包没有问题， 线上没有问题，那么试试第二步

---

#### 二、微信内部缓存
1、iPhone -> 设置 -> 通用 -> 存储空间 -> 缓存  =>> `清理` <br />
2、iPhone/Android -> 进入相应的公众号页面 -> 浏览器右上角`三个点` -> 底部弹框`刷新` <br />
3、取关公众号，重新关注 <br />
4、退出微信账号登陆，重新登陆微信 <br />

<br />
<br />

这第二步，明显不是正常操作，用户也不应该去关心这个操作，但是...

---

#### 三、服务器缓存(几率很小)
1、刷新CDN <br />
2、服务器缓存框架 清理缓存


<br />


---

<br /><br /><br />


### 防止缓存方案

#### 一、不建议用 <br />
index.html -> header 中添加`自动清理缓存`
```js
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate"/>
<meta http-equiv="Pragma" content="no-cache" />
<meta http-equiv="Expires" content="0" />


// 附：
// html页面中meta的作用
// http-equiv顾名思义，相当于http的文件头作用，它可以向浏览器传回一些有用的信息，
//    以帮助正确和精确地显示网页内容，
//    与之对应的属性值为content，content中的内容其实就是各个参数的变量值。

// 引用
// meat标签的http-equiv属性语法格式是：＜meta http-equiv="参数" content="参数变量值"＞

// 其中http-equiv属性主要有以下几种参数：
// 1、Expires(期限)
// 说明：可以用于设定网页的到期时间。一旦网页过期，必须到服务器上重新传输。
```

二、WebPack 采用动态文件名。([我使用的,请点击查看](https://github.com/RXReactNative/react-native-rxsegment/blob/master/web/webpack.base.config.js))
```js
//大多数采用
   ...
   output: { // 输出重构  打包编译后的 文件名称  【模块名称.版本号.时间戳】
      filename: `js/[name]-[hash].js?time=${time}`,
      chunkFilename: `js/[name]-[hash].js?time=${time}`,
    },
   ...

//我采用
   ...
   output: {
    chunkFilename:"common."+new Date().getTime()+".js",
    filename: "bundle."+new Date().getTime()+".js",
   }
   ...
```

<br />

---

#### 扩展参看
Nginx缓存原理及配置(页面缓存) https://www.jianshu.com/p/0994f8da6128 <br />
html设置http缓存代码 https://blog.csdn.net/museions/article/details/80870190 <br />

<br /><br />
