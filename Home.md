# imgProcessing-用Electron开发桌面应用
![](http://ww1.sinaimg.cn/large/70204dedly1fctfdwqlxdj20cy0cymxc)
### 应用

### 技术栈
1.[Electron](http://electron.atom.io/) (nodejs npm)
```javascript
npm install -g electron-prebuilt  // 全局安装打包Electron开发
electron . --debug                // 在当前目录开发(debug模式)
```
2.前端架构可以忽略，自己乱搞的无任何参考价值（vue混搭原生js）

debug开发中
![](http://ww1.sinaimg.cn/large/70204dedly1fctf9b0fenj20mj0c0gmj)

### 问题
- [通信问题](https://github.com/daijinma/imgProcessing/wiki/electron%E7%9A%84%E9%80%9A%E4%BF%A1%E9%97%AE%E9%A2%98%EF%BC%88%E4%BC%A0%E9%80%92%E5%8F%82%E6%95%B0%EF%BC%89)
- [dialog](https://github.com/daijinma/imgProcessing/wiki/dialog)

### 打包

```javascript
npm install -g electron-packager // 全局安装打包模块

electron-packager . imgProcessing --platform=darwin --arch=x64 --ignore=node_modules/electron-* --electron-version=1.4.13
```
![](http://ww1.sinaimg.cn/large/70204dedly1fctf52ji1sj20rf046wez)