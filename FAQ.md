## 我该怎么自定义上传的数据？

[API 说明](https://github.com/mrcaidev/uestc-temperature/wiki/API-说明)详细说明了各个站点的功能和 POST 数据的意义，您可以根据说明进行修改。

## Max retries exceeded with url

出现该问题，说明程序多次请求学校的站点均未成功。请及时提交[问题反馈](https://github.com/mrcaidev/uestc-temperature/issues/new?assignees=&labels=&template=bug-report.md)，我们会增加超时等待时间与重试次数。

## 为什么工作流在 00:30 启动，但 配置中的 `schedule` 写的是 `0 16 * * *`？

1. `0 16 * * *` 指的是 UTC 时间的 16:00，换算成北京时间（UTC+8）就是 24:00；
2. 每个整点的刚开始，是 GitHub 工作流运行的高负载期间，事件可能会延迟，所以工作流并不会在整点启动。