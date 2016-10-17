|name|type|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|
|size|int|1|false|定义该cell元素占整体均分的分数，例如：主框架potion:12(均分12份)，cell.size:3，表示该cell元素宽度站整体3单位宽度|
|gbc|string|'#f5f5f5'|false|定义该cell元素的背景色，颜色的16进制字符串或者名称字符串均可|
|potion|int|12|false|将容器宽度平均分成的份数，用于定义RRCell的宽度|
|style|object|undefined|false|内容容器的css样式|