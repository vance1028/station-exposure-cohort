# 跨站联合曝光的采样切换和时窗履约

高山站与谷地站执行地面标准光源的联合观测。相机控制记录由各站单独产生。 所有设备标识、测量、时标和运行记录均为合成台架资料。

## 读取和验证来件

使用 Node.js 24.22.2 和随发行版提供的 npm。依赖只使用 Node.js 标准库，无需构建或访问外网。

```sh
npm ci --offline --no-audit --no-fund
npm test
npm start
```

`npm run --silent capture` 可逐行向标准输出重送原始来件。该入口只读取台架资料。

## 台架格式

`fixtures/frames.ndjson` 使用 UTF-8，每行一个 JSON 对象。外层 id 是采集来件的标识，source 表示原始报告方，kind 是来件类别，at 按台架接收顺序记录时间，data 是原始业务字段。没有另行注明单位时，at 使用毫秒。设备产生时间和送达时间分别记录。

catalog.json 的 stations 记录视角、可用档位、相机可保留的帧数和本地时钟最大误差。offers 给出委托对站数、必需视角、采样档与共同曝光毫秒数的约定。曝光区间左闭右开。

scheduled 机型的 saved 表示已持久保存按 effectiveLocalMs 生效的配置，设备离线时也会启用。confirmable 机型的 staged 只代表装载。readback 给出曾实际启用的 generation、mode 和设备上电世代。

frame-run 的 first、count 是一段连续设备帧范围，startMs、endMs 是报告的本地曝光覆盖毫秒数。generation、mode、calibration 来自采集时设备标签。帧率标明相机档位的标称速率。

request 是调度台输入的原始意向，requested 列出请求方首先考虑的站点。substitution 表示是否预先授权按同一份 offers 条款选替代站。各站帧由机器自行上报，先收到的来件不保证其采集时刻最早。
