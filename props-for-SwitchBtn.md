## props
|name|type|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|
|id|string|'switchB_<index>'|false|该按钮的id|
|show|boolean|false|false|定义该按钮的开启状态，true为开启|
|icoPos|string|'right'|false|定义按钮的状态图标的位置，只有'left'、'right'两个可选值，默认'right'|
|style|object|undefined|false|基础样式，此功能在不开放|
|gbc|string|'transparent'|背景色，默认透明|
|type|string|''|false|定义type属性，该属性值会绑定到dom的data-type属性上|
|visible|boolean|true|false|定义按钮初始状态是否可见，true为可见|

##callback
|funcName|description|type|
|:---|:---|:---|
|willOpen|按钮将要变为开启状态的回调|function([type])，参数为按钮的type属性值|
|opened|按钮变为开启状态后的回调|function([type])，参数为按钮的type属性值|
|willClose|按钮将要变为关闭状态的回调|function([type])，参数为按钮的type属性值|
|closed|按钮变为关闭状态后的回调|function([type])，参数为按钮的type属性值|