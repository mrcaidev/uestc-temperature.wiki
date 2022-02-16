## 第一步：获取 Cookie

![](https://s2.loli.net/2022/01/23/2fAQzORceCukFSn.png)
<p align="center">获取 Cookie 流程</p>

## 第二步：开启 Action

![](https://s2.loli.net/2022/01/23/yDXKoqbBnO6Cfkh.png)
<p align="center">Fork 仓库</p>

![](https://s2.loli.net/2022/01/23/WpxD5EqV27CSvg6.png)
<p align="center">添加 Secrets</p>

![](https://s2.loli.net/2022/01/23/iElk6FRYmoQ4PCt.png)
<p align="center">填写 Name 与 Value</p>

如果有多个 Cookie，请用 `#` 隔开。

仓库的工作流默认关闭，请手动打开。现在，工作流已经能够为您自动上报了。

如果您想检验工作流是否正常运行，您也可以如下图所示，手动运行并等待结果。

![](https://s2.loli.net/2022/01/23/tRMEIHArSUvJ452.png)
<p align="center">手动运行工作流</p>

## 备注

1. `sessionId` 过期属于正常现象，请手动在 Secrets 中更新。本项目的合作者们已经作出了多次尝试，但仍未找到一劳永逸的解决办法。
2. 如果您想要自定义上报的数据，请参考 [API 说明](https://github.com/mrcaidev/uestc-temperature/wiki/API-说明)。