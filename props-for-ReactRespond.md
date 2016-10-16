## props
|name|type|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|
|id|string|'\_\_PM\_\_'|false|主框架dom的id|
|margin|int|0|false|框架内RRCell元素的间距，上下左右都一样|
|potion|int|12|false|将容器宽度平均分成的份数，用于定义RRCell的宽度|
|style|object|undefined|false|基础样式，此功能在不开放|
|sameHeight|int|'auto'|false|强制框架内的RRCell等高，'auto'时所有RRCell的高度根据其内容自动高度|
|sameSize|int|0|false|强制框架内所有RRCell的size值保持一致，当与respond属性中的sameSize不一致时将被覆盖|

## callback
|name|arguments|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|