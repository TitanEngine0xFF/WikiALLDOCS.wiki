注: 标题中的分号为 \ , 因为此文档名称没法输入 \

e68tool.socket.onopen = function () {

console.log('e68tool连接成功')

if (e68tool.socketOnOpen) e68tool.socketOnOpen()

}

e68tool.socket.onmessage = function (msg) {

console.log(JSON.parse(msg.data))

e68tool.socketOnMsgCallBack(JSON.parse(msg.data))

if (e68tool.openCallBack) {

e68tool.openCallBack()

e68tool.openCallBack = null

}

}

e68tool.socket.onclose = function (evt) {

console.log('e68tool断开连接')

e68tool.socket = null

e68tool.TimeOutID = -1

}

wwwroot\js\e68tool.js

该文件是用来判断通讯通断的.