该部分内容适合这些人阅读：

- 想要自定义上报的数据的**用户**
- 想要参与本校部分开发的**开发者**

该章节会对整个过程中请求的站点作出详细说明，以便用户快速入门。

## 1. 检测学生状态

检测学生当前的状态，包括是否离校、是否已上报。

### 网址

    https://jzsz.uestc.edu.cn/wxvacation/api/epidemic/checkRegisterNew

### 请求

- method: GET
- cookie: 需要
- data: 无

### 响应

```json5
{
    "code": 0, // 响应状态码。
    "data": {
        "appliedTimes": 1, // 当日已上报的次数。
        "lastTimes": "2022-01-20", // 上一次上报的日期。
        "schoolStatus": 0, // 在校状态的代码：0 代表离校，1 代表在校。
        "schoolStatusStr": "离校" // 在校状态的字符串表述。
    },
    "message": null, // 响应失败时提供的提示信息。
    "otherData": {}, // 响应失败时提供的详细数据。
    "status": true // 响应是否成功。
}
```

## 2. 离校学生上报

为离校学生上报体温。

### 网址

    https://jzsz.uestc.edu.cn/wxvacation/api/epidemic/monitorRegister

### 请求

- method: POST
- cookie: 需要
- data:

```json5
{
    "currentAddress": "XX省XX市XX市", // 当前位置。
    "remark": "", // 备注（非必填）。
    "healthInfo": "正常", // 本人健康状况。
    "healthColor": "绿色", // 今日健康码颜色。
    "isContactWuhan": 0, // 两周内是否与重点地区、其他中、高风险地区相关人员接触：0 为否，1 为是。
    "isFever": 0, // 是否有发烧等症状：0 为无，1 为有。
    "isInSchool": 0, // 当前是否在校：0 为否，1 为是。
    "isLeaveChengdu": 1, // 是否离开学校所在城市：0 为否，1 为是。
    "isSymptom": 0, // 是否为疑似或确认患者：0 为否，1 为是。
    "temperature": "36.5°C~36.9°C", // 当前体温。
    "province": "XX省", // 所在省份。
    "city": "XX市", // 所在城市。
    "county": "XX市", // 所在区域。
}
```

### 响应

```json5
{
    "code": 0, // 响应状态码。
    "data": true, // 上报是否成功。
    "message": null, // 响应失败时提供的提示信息。
    "otherData": {}, // 响应失败时提供的详细数据。
    "status": true // 响应是否成功。
}
```

## 3. 在校学生上报

为在校学生上报体温。

### 网址

    https://jzsz.uestc.edu.cn/wxvacation/api/epidemic/monitorRegisterForReturned

### 请求

- method: POST
- cookie: 需要
- data:

```json5
{
    "healthCondition": "正常", // 本人健康状况。
    "todayMorningTemperature": "36.5°C~36.9°C", // 今日早晨体温。
    "yesterdayEveningTemperature": "36.5°C~36.9°C", // 昨日夜间体温。
    "yesterdayMiddayTemperature": "36.5°C~36.9°C", // 昨日中午体温。
    "location": "四川省成都市郫都区丹桂路", // 当前定位。
    "healthColor": "绿色", // 健康码颜色。
}
```

### 响应

```json5
{
    "code": 0, // 响应状态码。
    "data": true, // 上报是否成功。
    "message": null, // 响应失败时提供的提示信息。
    "otherData": {}, // 响应失败时提供的详细数据。
    "status": true // 响应是否成功。
}
```

## 4. 生成新 Cookie

随机生成一个新的 session ID，该 ID 未与任何账号绑定。

### 网址

    https://jzsz.uestc.edu.cn/wxvacation/api/epidemic/login/checkBind

### 请求

- method: POST
- cookie: 不需要
- data:

```json5
{} // 空请求体。
```

### 响应

```json5
{
    "code": 0, // 响应状态码。
    "data": {
        "bind": false, // 该 ID 是否已被绑定。
        "sessionId": "50235549-2bde-4f26-831c-77a2c37a6f14" // 生成的 Session ID。
    },
    "message": null, // 响应失败时提供的提示信息。
    "otherData": {}, // 响应失败时提供的详细数据。
    "status": true // 响应是否成功。
}
```

## 5. 绑定学生与 Cookie

将 session ID 与学生的学号密码绑定起来。

### 网址

    https://jzsz.uestc.edu.cn/wxvacation/api/epidemic/login/bindUserInfo

### 请求

- method: POST
- cookie: 需要
- data:

```json5
{
    "sn": "YOUR-STUDENT-NUMBER", // 学生的学号。
    "idCard": "YOUR-PASSWORD" // 学号对应的密码。
}
```

> 注意：该请求体数据中，密码疑似非明文。目前仍不知道如何上传正确的密码，也并未得到成功的响应。如果你找到了上传正确密码的方法，请务必发起 Issue 或 PR！这个问题一旦解决，该程序就能够实现通过学号密码打卡，而非依托于容易过期的 session ID。这对我们非常重要！

### 响应

```json5
{
    "code": 50000, // 响应状态码。
    "data": null, // 未知数据。
    "message": "密码错误", // 响应失败时提供的提示信息。
    "otherData": {}, // 响应失败时提供的详细数据。
    "status": false // 响应是否成功。
}
```