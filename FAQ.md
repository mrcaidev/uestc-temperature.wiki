## 1. 我该怎么自定义上传的数据？

本项目上报的所有数据都存放在 "src/sites.json" 下。[API 说明](https://github.com/mrcaidev/uestc-temperature/wiki/API-说明)详细阐述了各个站点的功能和上传数据的意义，您可以根据说明修改 JSON 文件。

## 2. 每隔几天就会报错：incorrect session id

这属于正常现象，`sessionId` 本身具有“保质期”，过期即失效；您需要手动在 Secrets 中更新。  
这个问题困扰了我们很久，但一直没有找到一劳永逸的解决方法；如果您有好的想法，请务必告知我们！

## 3. 程序报错：Max retries exceeded with url: ...

出现该问题，说明程序多次请求学校的站点均未成功。请及时提交[问题反馈](https://github.com/mrcaidev/uestc-temperature/issues/new?assignees=&labels=&template=bug-report.md)，我们会相应修改程序。

## 4. 为什么工作流在 00:30 启动，但配置中写的是 `0 16 * * *`？

1. `0 16 * * *` 指的是 UTC 时间的 16:00，换算成北京时间（UTC+8）就是 24:00；
2. 每个整点的刚开始，是 GitHub 工作流运行的高负载期间，事件可能会延迟，所以工作流并不会在整点准时启动。