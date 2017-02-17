# dialog
### 这个是好用的小公举
> [api地址](http://electron.atom.io/docs/api/dialog/)
- dialog.showOpenDialog  // 打开
- dialog.showSaveDialog  // 保存
- dialog.showMessageBox  // 消息
- dialog.showErrorBox    // ERROR

```javascript
var remote = require('electron').remote;
var dialog = remote.dialog;

dialog.showOpenDialog({
	properties: ['openFile', 'multiSelections'], // 文件选择，多选
	filters: [ // filters 只限定'jpg', 'png'文件
		{name: 'Images', extensions: ['jpg', 'png']}, 
	]
}, function(optional){
	console.log(optional);  // ['path/a.jpg','path/b.jpg']
})

```