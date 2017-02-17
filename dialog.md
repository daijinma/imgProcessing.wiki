# dialog
### 这个是好用的小公举
> [api地址](http://electron.atom.io/docs/api/dialog/)
```javascript
var remote = require('electron').remote;
var dialog = remote.dialog;

// 文件选择，多选
// filters 只限定'jpg', 'png'文件
dialog.showOpenDialog({
	properties: ['openFile', 'multiSelections'],
	filters: [
		{name: 'Images', extensions: ['jpg', 'png']},
	]
}, function(optional){
	console.log(optional);  // ['path/a.jpg','path/b.jpg']
})

//  
// else
// dialog.showOpenDialog  // 打开
// dialog.showSaveDialog  // 保存
// dialog.showMessageBox  // 消息
// dialog.showErrorBox    // ERROR

**/
```