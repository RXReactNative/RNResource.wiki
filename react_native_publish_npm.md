react-native组件并发布到npm

[简书详细教程](https://www.jianshu.com/p/091a68ea1ca7)

#### 以下操作是更新npm上的库
```sh
# 你可以查看当前使用的registry:
$ npm config get registry

-----

# 全局切换
$ npm config set registry http://registry.npmjs.org/

# 也可以使用--registry来指定临时切换的registry，比如在npm发布
$ npm publish --registry http://registry.npmjs.org/

---

# 1、登录
npm login

2、更新package.json 的 版本

3、发布
npm publish
```