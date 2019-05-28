说实在的jsPlumb很不适合与Vue或者React集成，至少我是没有找到什么好的方案。

原因是这样的。jsPlumb会去直接操纵DOM。而类似Vue或者React的框架，我们是一般不会直接操纵DOM, 我们只负责处理数据，数据展现到DOM由框架自身负责。

问题就出在这里，当jsPlumb和数据驱动的框架一起使用的时候，就会冲突，纠缠到一起。

最好的方案是在jsPlumb和框架之间做一个桥接的中间转换层，尽量不要用框架去操作DOM, DOM完全交给jsPlumb去处理。

仔细想想，也不是不可行。

例如所有节点都保存在Vue数组中。

```js
data: {
    nodes: [{
        id: '1',
        nextNodeId: 'abc',
        position: {
            x: 8,
            y: 10
        }
    },
    {
        id: '11',
        nextNodeId: 'abc',
        position: {
            x: 8,
            y: 10
        }
    }]
}
```

此时我们需要删除一个节点，例如删除第一个节点。
1. 首先要使用jsPlumb的方法删除DOM，此时Vue上数组中还是有两个对象。
2. 然后再使用slice方法删除Vue数组上的第一个对象

也可以先使用slice去删除Vue上的数组的第一个对象，然后再用jsPlumb删除DOM, 但是这时候可能会报错，因为DOM已经被Vue删除。如果这个报错不是致命的，那就还好。

总之：`要保证页面上的节点，连线的数据要和Vue中的状态保持一致。`