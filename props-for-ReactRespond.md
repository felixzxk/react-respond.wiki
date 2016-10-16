## props
|name|type|default|isRequire|description|
|:---|:---:|:---:|:---:|:---|
|id|string|'\_\_PM\_\_'|false|主框架dom的id|
|margin|int|0|false|框架内RRCell元素的间距，上下左右都一样|
|potion|int|12|false|将容器宽度平均分成的份数，用于定义RRCell的宽度|
|style|object|undefined|false|基础样式，此功能在不开放|
|sameHeight|int|'auto'|false|强制框架内的RRCell等高，'auto'时所有RRCell的高度根据其内容自动高度|
|sameSize|int|0|false|强制框架内所有RRCell的size值保持一致，当与respond属性中的sameSize不一致时将被覆盖|
|allowControlSideBar|boolean|true|false|如果true，未强制隐藏侧边栏时允许控制侧边栏的显示和隐藏|
|respond|object|*详见下方|false|组件的响应式属性|
### *respond.defaultValue
```
{
        lg: {
            threshold: 1600,
            width: .8,
            potion: 0,
            unifySize: 0,
            hideSideBar: false
        },
        md: {
            threshold: 1280,
            width: .9,
            potion: 0,
            unifySize: 0,
            hideSideBar: false
        },
        sm: {
            threshold: 768,
            width: 0,
            potion: 2,
            unifySize: 1,
            hideSideBar: true
        },
        xs: {
            threshold: 0,
            width: 0,
            potion: 1,
            unifySize: 1,
            hideSideBar: true
        }
}
```
响应区间类型分4种：lg、md、sm、xs，只允许出现这4种类型，定义的其他类型将被忽略，可以只定义其中的个别属性，其他未定义的都会采用默认值；

|keyName|type|description|
|:---|:---:|:---|
|threshold|int| 触发响应式变化的阈值，当组件宽度大于此值是进入相应的响应式区间类型的设置，例如默认情况下宽度大于1600px时组件将采用lg类型的设置|
|width|float|相应类型主内容区占整体宽度的比例，例如： .8 相当于占整体宽度的80%|
|potion|int|相应类型主内容区平分分数，值为0时则忽略此设置，而采用ReactRespond组件实例的属性-potion的值|
|unifySize|int|强制相应类型的主内容区内的所有RRCell元素被设置相同的size值|
|hideSideBar|boolean|相应类型的侧边栏是否强制隐藏，true为隐藏|

##callback
|funcName|description|type|
|:---|:---|:---|
|onLoading|组件加载中的回调，componentWillMount时触发|function()|
|onLoaded|组件加载完毕的回调，componentDidMount完成时触发|function()|
|onRespond|响应式属性变化时触发的回调,respondType返回当前响应类型，potion返回当前响应类型的等分数，sameSize返回当前强制等宽数，0为不强制等宽|function([respondType:string], [potion: int], [sameSize: int])|
|onScroll|主内容区垂直滚动时的回调，n返回主内容区的scrolltop的值|function([n:int])|
|onScrollUp|主内容区垂直向上滚动时的回调，n返回主内容区的scrolltop的值|function([n:int])|
|onScrollDown|主内容区垂直向下滚动时的回调，n返回主内容区的scrolltop的值|function([n:int])|
|onScrollTop|主内容区垂直滚动到顶时的回调|function()|
|onScrollBottom|主内容区垂直滚动到底时的回调，n返回主内容区的scrolltop的值|function([n:int])|