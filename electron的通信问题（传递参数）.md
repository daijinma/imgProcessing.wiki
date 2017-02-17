<p align="center">
 <img src="http://ww1.sinaimg.cn/large/70204dedly1fctfz1ti2qj20b40cqaau">
</p>
**或者是两天搞出来的玩意儿没弄明白, 目前这样理解**

## ipc
#### 简单的理解为 一个 `main process` 和多个 `render process`;
 主进程和页面之间通过 ipc (观望应该是 extend EventEmiter)

#### `main process`使用`ipcMain`来监听页面`send`的事件
```javascript
const ipc = require('electron').ipcMain;
ipc.on('some-event', function(event, arg){
  // body...
});
```
#### `render process`使用`ipcRenderer`来监听页面`send`的事件，并发送`string`类型的数据
```javascript
var ipc = require('electron').ipcRenderer;
ipc.send('some-event', string);
```
> 这一过程是单向的，也就是说 mainProcess中只能使用 ipcMain ,只能监听事件，而页面只能send事件；

## global
定义global对象，来共享process之间的数据

#### mainProcess 中 global是全局对象可以直接使用
```javascript
// 设置与页面共用的公共元素
global.sharedObject = {};
```
#### renderPprocess 依然需要require
```javascript
var global = remote.getGlobal('sharedObject');

```
![](http://ww1.sinaimg.cn/large/70204dedly1fctgnka2xvj201l021q2t)
然而这样蹩脚的通信方式让我写的很蛋疼