### react-native 转 web
`react-native` -> `app / web`

`app` === `assets/` + `bundle.js(iOS => index.ios.js / android =>index.android.js )`

`web` === `x0.png...xxx0.png` + `common.js` + `bundle.js` + `index.html`


### 方案
1、[WebPack](https://github.com/webpack/webpack)
- #### h5/微信公众号: 
- - https://github.com/RXReactNative/RNResource/wiki/react_native_web_earlyVersion
- - https://github.com/RXReactNative/RNResource/wiki/react_native_web_lastVersion

- #### 小程序
- - https://github.com/areslabs/alita
- - https://github.com/yorkie/react-native-wechat

2、[parcel](https://github.com/parcel-bundler/parcel)
- demo: https://github.com/assuncaocharles/create-react-app-parcel

---

### react-native 转 微信小程序

#### 方案