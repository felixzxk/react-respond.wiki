## RRFix
> RRFix是相对于窗口定位的固定位置元素，分为上、右、下、左4中方向类型，每个方向上只能存在一个RRFix元素，多余的将被自动移除;

|name|type|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|
|type|string|'Top'|true|定义该fix元素定位方向|
|width|string|'auto'|false|定义该fix元素宽度，如果不定义，则以其内容宽度为准，top，bottom方向的fix元素慎用width属性|
|height|string|'auto'|false|定义该fix元素高度，如果不定义，则以其内容高度为准，left，right方向的fix元素慎用height属性|
|defaultVisible|boolean|true|false|定义该fix元素默认是否显示，true为显示|
|gbc|string|'#f5f5f5'|false|定义该fix元素的背景色，颜色的16进制字符串或者名称字符串均可|
|title|string|''|false|定义该fix元素的title属性|
|style|object|undefined|false|内容容器的css样式|