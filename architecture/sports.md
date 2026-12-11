# QQ 运动协议

`@weqbot/protocol` 导出 `GetUserStep` 和 `ReportSteps`，也可通过 `ProtocolClient.trpc` 调用。当前仅提供协议接口，尚未接入 OneBot action。

```ts
import { GetUserStep, ReportSteps } from '@weqbot/protocol';

const result = await GetUserStep.invoke(native, sessionId, { uin: '10001' });
console.log(result.steps, result.wording, result.card, result.notice);

await ReportSteps.invoke(native, sessionId, {
  data: [{ time: Math.floor(Date.now() / 1000), steps: 3000 }],
  model: 'your-device-model',
  imei: 'your-device-id',
});
```

查询命令为 `trpc.qq_sports.user_server.CommInfo.SsoUserStep`，请求字段 1 为目标 QQ 号，字段 2 固定为 1。返回账号、步数、文案、跳转地址、卡片及提示；回包缺少账号或账号不匹配时抛错。

上报命令为 `yundong_report.steps`，只影响当前登录会话的账号，不接受目标 QQ 号。请求字段 1 为客户端信息，字段 2 为 JSON。每条记录包含 `type=1`、Unix **秒**时间戳和非负整数步数，可同时提供多日记录。设备型号和标识由调用方提供。默认使用抓包中的 Android 平台值 109、系统版本 13、QQ 版本 9.3.75、时区 `GMT+08:00 Asia/Shanghai`、`oauth_consumer_key=1002`、`lastRecordTime=0`、`mode=1`、`stepSource=0`、`foreground=1`，可通过参数覆盖可选字段。

2026-12-12 使用 Windows QQ 9.9.37 的在线会话复现：上报返回 `{"code":0,"msg":""}`。这表示服务端接受上报，不保证步数立即更新或最终采用。非零业务码、缺少 JSON、格式错误或传输错误均抛出异常，不自动重试。查询和上报在 Windows 自建 SSO 会话下均可不签名；其他平台的客户端签名策略尚未观测。

抓包导出的四字节大端长度前缀不属于协议 body，调用接口时无需添加。
