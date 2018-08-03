以下收集的资料，文字都是copy 或者 软件翻译过来的。
<br><br>

## React &nbsp; [ *源码* ](https://github.com/facebook/react) &nbsp;、&nbsp; [ *文档* ](https://reactjs.org)
一个声明性的、高效的、灵活的JavaScript库，用于构建用户界面。

---

## React Native &nbsp; [ *源码* ](https://github.com/facebook/react-native) &nbsp;、&nbsp; [ *文档* ](https://facebook.github.io/react-native/)
用React构建本地`应用程序`的框架。

---

<br><br>

## node.js &nbsp; [ *源码* ](https://github.com/nodejs/node) &nbsp;、&nbsp; [ *文档* ](https://nodejs.org) &nbsp;、&nbsp; [ *中文推荐文档* ](http://nodejs.cn/)
首先要了解Node.js，我们可以先要了解什么是v8引擎，可以说Node.js的诞生很大程度上归功于v8引擎的出现。我们都知道计算机处理器智能识别机器语言，而JavaScript是一门高级语言，计算机并不能直接读懂。所以我们需要所谓的引擎来将其转化成计算机所能理解的语言。v8引擎是由Google推出的，为其浏览器Chrome所设计的开源JavaScript引擎。得益于JIT，编译模式的改变与编译阶段的优化，JavaScript的性能得到了一个飞跃。其源代码是用c++写的，感兴趣的可以点GitHub - v8/v8: The official mirror of the V8 git repository除了对JavaScript性能的大幅提升，v8引擎也提供了“嵌入”的功能，使得开发者也可以在自己的c++程序中使用“嵌入”的v8引擎，从而高效地编译JavaScript，并加入c++的feature。要知道，作为一个底层得多的语言，c++可以实现的feature可要比JavaScript多得多。举例说明，JavaScript本身并没有read这么一个function。然而通过v8，我们可以将其绑定到一个用c++写的read callback上，从而通过JavaScript我们也可以直接加载文件了。于是，借助于v8种种便利的功能，Node.js诞生了。Node.js是一项服务器技术。我们都知道客户端提出服务请求，而服务器端负责处理请求并提供服务。而对于互联网来说，在Node.js之前JavaScript是一项完全的客户端技术，被用于浏览器中实现各种动画，对DOM的操作等等。而后端，即服务端则是由PHP、Python、Ruby、Java等等语言来实现。Node.js的出现，使得前后端使用同一种语言，统一模型的梦想得以实现。所以Node.js到底解决了JavaScript的什么痛点和问题？更好的组织代码，提升复用性。当然在ES6中这一点也得到了很大的提升。处理文件与数据库。与互联网进行沟通，以标准化的格式处理请求并发送回答。快速地解决如上问题。同时，Node.js还带来了许多别的后端技术所不具备，或是不完善的优点，如其他人回答中的事件驱动，异步编程，非阻塞式io等等。JavaScript本身语言的特性，以及其的流行程度与社区活跃度给Node.js带来了各种意义上的优势。

---

## Yarn &nbsp; [ *源码* ](https://github.com/yarnpkg/yarn) &nbsp;、&nbsp; [ *文档* ](https://yarnpkg.com/zh-Hans/) 
依赖管理工具 <br>
Yarn 缓存了每个下载过的包，所以再次使用时无需重复下载。 同时利用并行下载以最大化资源利用率，因此安装速度更快。

---

## flow &nbsp; [ *源码*](https://github.com/facebook/flow) &nbsp;、&nbsp; [ *文档 (翻墙我也没有打开)* ](https://flow.org/)
将静态类型添加到JavaScript中，以提高开发人员的生产率和代码质量

---

## Redux &nbsp; [ *源码*](https://github.com/reduxjs/redux) &nbsp;、&nbsp; [ *文档* ](http://redux.js.org) &nbsp;、&nbsp; [ *中文推荐文档* ](http://www.redux.org.cn)
Redux 是 JavaScript 状态容器，提供可预测化的状态管理。 (如果你需要一个 WordPress 框架，请查看 Redux Framework。)
可以让你构建一致化的应用，运行于不同的环境（客户端、服务器、原生应用），并且易于测试。不仅于此，它还提供 超爽的开发体验，比如有一个时间旅行调试器可以编辑后实时预览。
Redux 除了和 React 一起用外，还支持其它界面库。 它体小精悍（只有2kB，包括依赖）

---

<br><br>

## Atom &nbsp; [ *源码*](https://github.com/atom/atom) &nbsp;、&nbsp; [ *文档* ](https://atom.io)
强大的可编辑文本编辑器

---

## Nuclide &nbsp; [ *源码*](https://github.com/facebook/nuclide) &nbsp;、&nbsp; [ *文档* ](https://nuclide.io)
一个开放的IDE，用于Web和本地移动开发，是Atom一个插件。

---

