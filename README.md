# 再生电池回灌试验

试验槽与母线仅为模拟台架，用来交换合成测量、请求和回执。

## 现场资料

- inputs/site.json 是设备能力、场地图和现场登记资料，字段按所在设备的单位读。
- inputs/telemetry.json 是设备观测来件。receivedAt 是网关收件时间，device 标识发送端，type 标识消息，payload 内的 at、readingAt、observedAt、sampleAt 或区间起止是设备观测时间。时间以场景起点起算的秒表示，各资料使用同一时间轴。原样保留补报与重送。

D1、D2 为独立母线，来源功率、各吸收支路的额定值及制动电阻一次动作可消纳的热量均列在现场表。车辆模块工作档的功率在同一窗口以区间报告，充电、并网吸收和制动均取消纳方向的正值。停机延时以确认收到指令后的最坏秒数计，切制动用 transferDelayS。
模块配方的试验段须连续，sampleGapS 是有效的相邻表记间隙。不同槽不会共用 cycle，module 跟随实物，换槽或重新安装后有新的 cycle。台架接到的操作附回执 key，跳停并不自动确认其它槽的动作已完成。

## 本地检查

使用 Node.js 22。读取工具会显示资料段、设备和来件数，可传入另一份包含两种 JSON 的目录。

```sh
npm ci --offline --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

现有测试检查载荷读取、备用目录及坏记录提示。设备动作由本地合成数据和仿真定义。
