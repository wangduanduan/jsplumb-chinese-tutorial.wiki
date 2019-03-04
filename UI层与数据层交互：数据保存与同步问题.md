jsPlumb只负责UI层，数据层是由你自己处理的。

首先你要有节点的数据结构，例如：

```js
let nodes = [
{id: 1, content: '你', type: 'A', nextNodeId: '', postion: {x: 1, y: 2}},
{id: 2, content: '好', type: 'A', nextNodeId: '', postion: {x: 10, y: 20}},
{id: 3, content: '吗', type: 'A', nextNodeId: '', postion: {x: 100, y: 200}},
]
```

当从节点为1的node上拖动创建链接到id为2的node时，jsPlumb会将事件告诉你，你自己去处理数据。

例如将id为1的对象的nextNodeId值设置为2。

