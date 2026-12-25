# swu-checkin-status

西南大学查寝打卡（[Leam231/swu-checkin](https://github.com/Leam231/swu-checkin)）的 GitHub Actions 状态看板。

- 看板地址：<https://leam231.github.io/swu-checkin-status/>
- 状态数据：`status.json`（由签到仓库的 workflow 通过 `tools/sync_status.py` 自动写入）
- 数据只包含：状态码、提示信息、脱敏账号（如 `22****83`）、运行链接、最近的运行历史；**不包含密码或完整学号**

## 状态码

| 状态码 | 含义 | 看板显示 |
|---|---|---|
| 0 | 今日无签到记录（任务未发布） | 任务未发布，等待下一轮 |
| 1 | 签到成功 | 签到成功 |
| 2 | 已签到 | 已签到（今日完成） |
| 3 | 登录失败 | 登录失败 |
| 4 | 网络异常 / 执行异常 | 网络异常 |
| 5 | 请假 | 请假无需签到（今日完成） |
| 6 | 无法反推宿舍坐标 | 无法反推宿舍 |

`done = true` 表示当天无需再轮询，后续每次触发都会在 workflow 第一步跳过。

## 手机使用

用手机浏览器打开看板地址即可：

- 每 30 秒自动刷新
- 支持“添加到主屏幕”，以应用样式打开（`manifest.json`）
- 点击“查看签到日志”直接跳到对应 Actions 运行记录

## 预览

![手机看板预览](docs/preview.png)
