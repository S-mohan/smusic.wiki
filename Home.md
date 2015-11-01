参数名	类型	默认值	可选值	说明
musicList	Array Object	[]	自定义,格式如[{title:'标题',singer:'歌手',cover:'封面',src:'地址'}]	播放媒体文件列表
defaultVolume	Number	.7	自定义，范围在 0 - 1 之间	初始化音量值
defaultIndex	Number	0		初始化播放索引
autoPlay[1.0.1新增]	boolean	true		是否自动播放
defaultMode[1.0.2新增]	Number	1	1：列表模式，2：随机模式，3：单曲循环	默认播放模式，随机模式优先于defaultIndex
callback[1.0.2新增]	Function	function (obj) { }		返回当前播放媒体文件信息(Object)