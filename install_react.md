教程都是来源于 [b站](https://search.bilibili.com/all?keyword=react)

# 这个是 [2018年的黑马视频教程](https://www.bilibili.com/video/av37668737)，现在不用这个了。
### 一、先学些webpack配置
```sh
# 1、创建一个新项目
npm init -y

# 2、安装 webpack
npm i webpack webpack-cli webpack-dev-server -D

# 3、安装webpack 插件html-webpack-plugin：
npm i html-webpack-plugin -D

# -D 代表上线不用，开发时用的工具。   也可以写 --save-dev
# -S 代表开发、上线都需要用到的。     也可以写 --save
```

webpack:

webpack-cli:

webpack-dev-server 打包好的 main.js 是托管到了内存中；所以在项目根目录看不到；
但是，我们可以认为，在项目根目录中，有一个看不到的 main.js。

html-webpack-plugin：在内存中自动导入生成的 index 页面插件；并会在 index.html 中自动插入 js 脚本(导入mian.js文件)。

自动导入内存的好处(webpack-dev-server、html-webpack-plugi)：
1、在内存中操作，不会影响(windows)磁盘的多次访问
2、(webpack-dev-server)修改代码后，自动编译并生成新的代码，不需要刷新 网页

---

### 二、学习React
1. 专门用于创建组件和虚拟DOM，同时组件的生命周期都在这个包中。
2. react-dom: 专门进行DOM操作的，最主要的应用场景，就是ReactDOM.render()。

```sh
npm i react react-dom -S
```

使用 JSX 语法：
安装bebel
```sh
npm i babel-core babel-loader babel-plugin-transform-runtime -D
# npm i babel-preset-env babel-preset-stage-0 babel-preset-react -D
npm i babel-preset-env babel-preset-react -D
```

---
---
---

# 下面是 [React+React-router4.x+Ant Design+Flux视频教程](https://www.bilibili.com/video/av97239065)
```sh
  tnpx create-react-app react-demo
```

[serve](https://github.com/zeit/serv)用于把 build 目录下的，文件变成可 真正的html
```sh
npm install -g serve
```