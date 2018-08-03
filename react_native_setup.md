

# React-native 的第一天 安装基础篇 <br>

### time:2018-6-1

(基于MaxOS + iOS) <br>

## 一、安装工具 
1、[ 安装 homebre ](https://brew.sh)  <br>
```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
2、然后 安装 ` node.js `  <br>
```sh
brew install node
```
3、  配置` node `国内镜像
```sh
# 修改 下载仓库为淘宝镜像
npm config set registry https://registry.npm.taobao.org --global

#如果要发布自己的镜像需要修改回来
#npm config set registry https://registry.npmjs.org/
　 
npm config set disturl https://nodejs.org/dist/ --global

#是否配置成功,请使用下面命令
npm config get registry
npm config get disturl

#查看npm全部配置
npm config get
```
4、Yarn、React Native的命令行工具（react-native-cli） <br>
Yarn是Facebook提供的替代npm的工具，可以加速node模块的下载。React Native的命令行工具用于执行创建、初始化、更新项目、运行打包服务（packager）等任务。 <br>

```sh
npm install -g yarn react-native-cli

yarn config set registry https://registry.npm.taobao.org --global
yarn config set disturl https://npm.taobao.org/dist --global
```

---


## 二、安装 RN <br>
#### 下面是针对 原生项目 新增React-native配置

1、克隆项目(git) <br>

2、<del>在项目根目录是否有 package.json </del> &nbsp; `这个我已经弄了可以忽略`
```objc
# (1)、package.json 不为空
请往下看【忽略(2)】


# (2)、package.json 没有该文件，则创建、需要输入
{
    "name": "项目名", //原生项目名
    "version": "0.0.1", //字段没有太大意义（除非你要把你的项目发布到npm仓库）
    "private": true,
    "scripts": {
        "start": "node node_modules/react-native/local-cli/cli.js start", //启动packager服务的命令
        "test": "jest"
    },
    "dependencies": { //react和react-native的版本取决于你的具体需求,一般来说我们推荐使用最新版本
        "react": "16.3.1",
        "react-native": "0.55.4",
        /*
             你可以使用npm info react和npm info react-native来查看当前的最新版本
             这两个必须是匹配，官方也没能列出匹配的列表，只能通过命令  先尝试执行npm install，然后根据提示 ...
         */
        "eslint": "^3.17.0", //是一个JavaScript代码静态检查工具，可以检查JavaScript的语法错误，提示潜在的bug https://segmentfault.com/a/1190000009914940
                            //安装官网的Rule,配置代码的规范  http://eslint.org/docs/rules/
        "eslint-plugin-react-native": "^3.2.1",
    },
    "devDependencies": {
        "babel-jest": "22.4.3",
        "babel-preset-react-native": "4.0.0",
        "jest": "22.4.3",
        "react-test-renderer": "16.3.1"
    },
    "jest": {
        "preset": "react-native"
    }
}
```

3、添加 yarn (react-native依赖管理工具)
```sh
yarn add react-native

# facebook.github.io/react-native/docs/image.html 看官网最新是哪个版本
yarn add react@16.3.1
```

// 如果你已经安装过 `node`  `Yarn` 就可以安装RN库，和 cocoaPods管理(iOS使用pod 导入RN方式) <br>
4、工程根目录 使用命令(这个会很慢很慢，取决你的网络) <br>
```sh
npm install
```

5、进入项目目录(我的是 ./ios/) ,如果你已经安装[ Cocoapods iOS `包/库` 管理工具]了 
```sh
# Podfile 设置
        platform :ios, '8.0'

        target '项目名' do

          # 你的项目需要库

          #-------以下是RN库--------

          	pod 'React', :path => '../node_modules/react-native', :subspecs => [
            	'Core',
            	'CxxBridge', # 如果RN版本 >= 0.45则加入此行
            	'DevSupport', # 如果RN版本 >= 0.43，则需要加入此行才能开启开发者菜单
                'RCTText',
                'RCTImage',
                'RCTNetwork',
                'RCTSettings',
                'RCTVibration',
                'RCTAnimation',
                'RCTActionSheet',
                'RCTGeolocation',
            	'RCTWebSocket', # 这个模块是用于调试功能的
            	# 在这里继续添加你所需要的RN模块
          	]

          	# 如果你的RN版本 >= 0.42.0，则加入下面这行
            pod "yoga", :path => "../node_modules/react-native/ReactCommon/yoga"

          	 # 如果RN版本 >= 0.45则加入下面三个第三方编译依赖
           	pod 'DoubleConversion', :podspec => '../node_modules/react-native/third-party-podspecs/DoubleConversion.podspec'
           	pod 'GLog', :podspec => '../node_modules/react-native/third-party-podspecs/GLog.podspec'
          	pod 'Folly', :podspec => '../node_modules/react-native/third-party-podspecs/Folly.podspec'




        	post_install do |installer|
        	    installer.pods_project.build_configurations.each do |config|
        	      config.build_settings['SYMROOT'] = '${SRCROOT}/../build'
        	    end
          	end
        end

# ------------------------------------------------------------------

# 安装 CocoaPod
pod install
```

6、react-native (跑 本地服务，方面实时用nodo.js去解析ES6的代码->`main.bundle.js`)
```sh
# 在React Native项目根目录下运行
```sh
npm start   /   react-native start
```

7、index.ios.js 生产可执行的文件(可被RN_server 找到) （作为测试用，真正开发需要 `react-native bundle.........`）
```sh
curl http://localhost:8081/index.ios.bundle -o main.jsbundle
```

8、重新 启动RN服务问题 <br>
凡是遇到 终端命令错误等的问题，记得先 彻底关闭 ` 终端 `，在去执行，可能就好了。 <br>
<br>
或者 <br>
```sh

# 查看`React-Native服务运行进程`命令
lsof -i:8081
# 查询结果(node的PID)
# COMMAND  PID    USER   FD   TYPE             DEVICE   SIZE/OFF   NODE           NAME
# node    9753 srxboys   32u  IPv6 0xd47...     0t0      TCP       *:sproxyadmin  (LISTEN)

# 关掉进程(PID)
kill -9 9753
```

---------

<br><br><br>

# 三、编译项目 之前，一定要自测
1、先 运行`React Native `(上面的第6步)  <br>

2、看看`index.js `是否有问题 (上面的 第7步) <br>

3、你的 `jsCodeLocation ` 是以何种方式 写的, 是否执行你的js <br>
      (1)是 NSBundle 走Xcode的`Copy Bundle resources`里面找文件 xx.jsbundle <br>
      (2) [NSURL filexxx]   ，就是改 app 目录下里面找文件  xx.jsbundle <br>
      (3) [NSURL urlWithxx]  很遗憾，这个不支持，可能RN觉得不安全 <br>
            这个我们可以先下载xx.jsbundle,  然后执行 (2) 步【注意 安全保护处理】 <br>

------

### 三、 运行项目错误
1、如果有用的文件，一定确保文件在 `app` 的目录里  <br>
2、确保js 文件正确(上面)  <br>
3、确保js 调用的RN库，你的项目RN都保函这些库(包括自带、第三方)  <br>
4、RN 以及 支持的第三方，Xcode编译通过  <br>


> 我新建项目总是出现的问题
- WARN eslint-plugin-react-native@3.2.1 requires a peer of eslint@^3.17.0 || ^4.0.0 but none is insta ...  
- package.json 文件追加 最后2行代码 

```sh
   ...
     "dependencies": {
         "react": "16.3.1",
         "react-native": "0.55.4",
         "eslint": "^3.17.0",  #看上面错误3.17.0
         "eslint-plugin-react-native": "^3.2.1"  #看上面错误3.2.1
     },
   ...
```