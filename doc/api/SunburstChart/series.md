默认值：

```d
series:{
    center: ['50%', '50%'],
    radius: ['12%', '70%'],
    type: 'sunburst',
    sort: undefined,
    emphasis: {
        focus: 'ancestor'
    },
    itemStyle: {
        borderRadius: 4,
        borderWidth: 2,
        borderColor: '#fff',
    },
    label: {
        rotate: 0,
        color: '#191919',
    },
    data: [],
    levels:[],
}
```

说明：自定义 series，使用方式及属性和 eCharts 一致，请参考 eCharts 配置

标签密集时，可设置 ``series.labelLayout.hideOverlap`` 为 ``true``，以隐藏相互重叠的标签。扇区仍会正常显示，鼠标悬停时可以通过提示框查看对应数据。

```js
series: {
    labelLayout: {
        hideOverlap: true,
    },
}
```

<p class='ev_expand_introduce'>详细参数解释见： https://echarts.apache.org/zh/option.html#series-sunburst.type</p>
