---
description: BCL 戒指鸿蒙原生 SDK 客户集成、使用及接口调用示例
icon: calculator
---

# 鸿蒙原生 SDK 客户对接指南

本文面向鸿蒙应用研发人员，说明 BCL 戒指 HAR 的工程集成、蓝牙连接、主动测量、历史与 GoMore、云服务和固件升级接入。适用于 HarmonyOS 原生 ArkTS Stage 工程。文档核对日期为 2026-12-03。

## 1. 交付内容与支持边界

| 项目 | 说明 |
| --- | --- |
| SDK 包名 | `@bcl/ring-harmonyos`，当前工程版本 `0.1.0` |
| SDK 文件 | `bcl-ring-sdk.har`，交付 Demo 中位于 `examples/harmonyos-demo/libs/` |
| SDK 源码 | `packages/harmonyos-sdk/` |
| 示例工程 | `examples/harmonyos-demo/`，使用 DevEco Studio 打开 |
| 工程版本 | 当前 Demo 兼容配置为 `6.1.1(24)`，目标 SDK 为 `26.0.0` |
| 已验证环境 | DevEco Studio 26、YEW-AL80 手机、HarmonyOS 7 / API 26；API 24 设备需另行验证 |
| 蓝牙核心 | 扫描、连接、服务与特征发现、通知、实际 MTU、RSSI、协议指令及共享 `RingSDK` |
| 网络模块 | 原生 HTTP、Preferences Token、文件上传、流式下载、gzip/Base64，公开 `HarmonyNetworkClient` |
| OTA | Apollo、Nordic Secure DFU、PHY 及 Boot 恢复入口，完整刷写与恢复按目标机型专项验收 |

客户工程依赖交付的 HAR。该包按本地依赖集成，版本和配套 Demo 由对接人员随交付提供。SDK 核心负责协议封包、响应匹配、命令队列与解析，应用负责页面、权限、生命周期、数据保存和业务操作顺序。

当前鸿蒙 Demo 已覆盖设备管理、体温 / 心率 / 血氧、计步、历史同步、App 复合指令、GoMore 和 38 项网络方法。HID、ECG、语音、文件系统等能力的交付范围需逐项确认。项目真机结果见第 8 节。

## 2. 集成与工程配置

### 2.1 引入 HAR

将交付文件复制到客户工程根目录的 `libs/bcl-ring-sdk.har`，在 `entry/oh-package.json5` 的 `dependencies` 中合入以下内容。

```json
{
  "dependencies": {
    "@bcl/ring-harmonyos": "file:../libs/bcl-ring-sdk.har"
  }
}
```

依赖路径相对声明它的 `oh-package.json5`。在 DevEco Studio 同步依赖，然后从主入口导入鸿蒙类与业务类型。

```typescript
import {
  HarmonyRingScanner, HarmonyRingConnection, HarmonyRingDevice,
  HarmonyConnectOptions, HarmonyNetworkClient, HarmonyNetworkOptions
} from '@bcl/ring-harmonyos';
```

ArkTS `.ets` 使用主入口。需要在普通 `.ts` 工具模块中引用网络业务类型时，使用 `@bcl/ring-harmonyos/NetworkTypes`，可参考 Demo 的 `entry/src/main/ts/network-demo.ts`。

### 2.2 声明权限并申请授权

在客户 `entry/src/main/module.json5` 的 `module` 内合入 `requestPermissions`，按实际 Ability 名称填写 `usedScene`。

```json
{
  "requestPermissions": [
    { "name": "ohos.permission.INTERNET" },
    {
      "name": "ohos.permission.ACCESS_BLUETOOTH",
      "reason": "$string:bluetooth_reason",
      "usedScene": {
        "abilities": ["EntryAbility"],
        "when": "inuse"
      }
    }
  ]
}
```

在 `entry/src/main/resources/base/element/string.json` 的 `string` 数组中增加用途说明。

```json
{
  "name": "bluetooth_reason",
  "value": "用于搜索和连接戒指，读取设备状态及同步健康数据"
}
```

权限申请在用户操作扫描或连接时执行，检查返回结果后再启动蓝牙操作。下面函数使用当前页面或 Ability 持有的 `UIAbilityContext`。

```typescript
import { abilityAccessCtrl, common } from '@kit.AbilityKit';

/** 操作开始前检查蓝牙授权，拒绝时由页面提示用户处理。 */
export async function authorizeRingBluetooth(context: common.UIAbilityContext): Promise<void> {
  const result = await abilityAccessCtrl.createAtManager().requestPermissionsFromUser(
    context, ['ohos.permission.ACCESS_BLUETOOTH']);
  if (result.authResults.length !== 1 || result.authResults[0] !== 0) {
    throw new Error('请在系统设置中允许应用访问蓝牙');
  }
}
```

手机系统蓝牙开关也需开启。使用云服务的模块需声明 `INTERNET`。安装客户应用前，在 DevEco Studio 为自己的应用标识和测试设备配置签名。

### 2.3 使用完整 Demo 或从源码构建

1. 使用 DevEco Studio 打开 `examples/harmonyos-demo/`，同步本地 HAR 依赖。
2. 使用客户的应用标识、开发签名和目标系统配置，选择 `entry` 及真实鸿蒙手机运行。
3. 进入“设置 → 蓝牙设备”扫描并选择目标戒指，等待通道就绪。
4. 先验证版本、电量和校时，再逐项接入测量、同步、网络及 OTA。

如持有完整源码，更新共享核心后在仓库根目录重新生成 HAR。

```bash
node tools/harmonyos/build.mjs har
```

产物位于 `packages/harmonyos-sdk/build/default/outputs/default/bcl_ring_sdk.har`，构建脚本同时复制到 `examples/harmonyos-demo/libs/bcl-ring-sdk.har`。需要检查完整 Demo 构建时执行 `node tools/harmonyos/build.mjs hap`。工具默认读取本机 DevEco 安装目录，其他位置通过 `BCL_DEVECO_HOME` 指定。

## 3. 扫描、连接与会话管理

### 3.1 最小业务封装

下面示例保存为客户工程中的 `RingSession.ets`，授权函数使用第 2 节的实现。页面创建一个应用级会话实例，设备列表回调仅用于更新页面状态，日志回调接入客户诊断模块。

```typescript
import { common } from '@kit.AbilityKit';
import {
  HarmonyRingScanner, HarmonyRingConnection, HarmonyRingDevice,
  HarmonyConnectOptions, RingSDK
} from '@bcl/ring-harmonyos';
import { authorizeRingBluetooth } from './RingPermission';

/** 管理同一设备的扫描和普通业务连接。 */
export class RingSession {
  private context: common.UIAbilityContext;
  private scanner: HarmonyRingScanner;
  private connection?: HarmonyRingConnection;
  private onLog: (message: string) => void;

  constructor(context: common.UIAbilityContext,
    onDevices: (devices: HarmonyRingDevice[]) => void,
    onLog: (message: string) => void,
    onScanStopped: () => void) {
    this.context = context;
    this.onLog = onLog;
    this.scanner = new HarmonyRingScanner(onDevices, onLog, onScanStopped);
  }

  /** 授权后限时扫描，设备通过回调持续返回。 */
  async scan(): Promise<void> {
    await authorizeRingBluetooth(this.context);
    this.scanner.start(true, 8000);
  }

  /** 使用用户选择的本次扫描结果，等待业务通道完全就绪。 */
  async connect(device: HarmonyRingDevice): Promise<void> {
    if (!device.deviceId) throw new Error('请先选择设备');
    if (device.phyBoot) throw new Error('请进入 PHY Boot 恢复流程');
    await authorizeRingBluetooth(this.context);
    this.close();
    const options = new HarmonyConnectOptions();
    options.timeoutMs = 30000;
    // 普通指令应答等待与蓝牙建连准备分别配置，跟随 Demo 使用 8 秒。
    options.commandTimeoutMs = 8000;
    options.preferredMtu = 247;
    options.onLog = this.onLog;
    const connection = new HarmonyRingConnection(device.deviceId, options);
    // 准备期间即保存实例，使用户取消或后台清理能够关闭当前连接。
    this.connection = connection;
    options.onDisconnected = (reason: string): void => {
      if (this.connection === connection) this.connection = undefined;
      this.onLog(reason);
    };
    try {
      await connection.connect();
      // 当前时间使用毫秒，中国时区为整数小时 8。
      await connection.sdk.syncTime({ timestampMs: Date.now(), timezone: 8 });
    } catch (error) {
      if (this.connection === connection) this.connection = undefined;
      connection.close('连接或校时失败');
      throw error;
    }
  }

  /** 就绪后统一获取业务 SDK，页面调用方需处理断连异常。 */
  get sdk(): RingSDK {
    if (!this.connection) throw new Error('请先连接戒指');
    return this.connection.sdk;
  }

  /** 停止自有扫描并释放 GATT，供断开、后台和页面销毁调用。 */
  close(): void {
    this.scanner.stop();
    const previous = this.connection;
    this.connection = undefined;
    previous?.close('业务释放连接');
  }
}
```

将权限函数保存为同目录的 `RingPermission.ets`。调用方在扫描、连接期间设置忙碌状态，串行执行操作，处理授权等待期间的后台或离页事件。权限返回后若页面已失效，应结束该次操作。多页共享会话时，由共同的管理器负责释放连接。

`HarmonyRingScanner.start()` 同步启动扫描，设备列表通过构造回调返回，默认扫描 8 秒。`stop()` 清理当前实例的扫描及监听。同一应用中的 SDK 扫描器共享扫描所有权，并发扫描会报错。

### 3.2 连接结果与生命周期

| 入口 / 字段 | 说明 |
| --- | --- |
| `HarmonyRingDevice.deviceId` | 本次鸿蒙扫描返回的系统连接标识，系统可能使用变化的虚拟地址 |
| `macAddress` | 厂商广播中的真实 MAC，用于设备身份、云端绑定及 OTA 关联 |
| `name` / `localName` / `rssi` | 名称、广播名与接收信号强度，RSSI 单位 dBm |
| `isBcl` / `phyBoot` | 普通 BCL 厂商识别与 PHY Boot 候选标记 |
| `systemConnected` | 当前扫描开始时系统连接列表中存在此设备，仍需建立 SDK 会话 |
| `advertisementHex` | 原始广播 Hex，供联调解析与身份排查 |
| `HarmonyConnectOptions.timeoutMs` | 连接、MTU、服务发现和通知准备总超时，默认 30000 毫秒 |
| `commandTimeoutMs` | 普通业务指令应答等待，省略时为 5000 毫秒，Demo 为 8000 毫秒；设置为 1～2147483647 的整数 |
| `preferredMtu` | 默认请求 247，支持 23～517，0 表示跳过主动协商 |
| `connection.currentMtu` | 当前连接实际 ATT MTU，初始 23，收到系统事件后更新 |
| `connection.readRssi()` | 就绪后异步获取 GATT RSSI，业务空闲时采样 |
| `connection.close(reason)` | 同步关闭 SDK、监听与 GATT，关闭后重连需创建新实例 |

`connect()` 成功后才访问 `connection.sdk`。普通命令负载随当前 MTU 分片，未确认扩展 MTU 时使用默认 20 字节负载。请求值与实际值分别记录。普通连接的 MTU 协商失败会使连接准备失败，可重新创建连接并使用 `preferredMtu = 0` 验证普通命令。

业务通道使用以下完整 UUID，并兼容 SDK 定义的短 UUID。

| 通道 | UUID |
| --- | --- |
| Service | `BAE80001-4F05-4503-8E65-3AF1F7329D1F` |
| Write | `BAE80010-4F05-4503-8E65-3AF1F7329D1F` |
| Notify | `BAE80011-4F05-4503-8E65-3AF1F7329D1F` |

应用在 `UIAbility.onBackground()`、会话所有者销毁或用户主动断开时调用管理器的 `close()`，同时关闭相关网络运行时与 OTA 控制器。重新进入前台后扫描并创建新会话。关闭可能使等待中的 Promise 拒绝，调用方应统一捕获并恢复按钮状态。

## 4. 常用蓝牙接口

以下 `sdk` 均来自就绪的 `connection.sdk`。业务方法返回 Promise，事件订阅返回取消监听函数。普通命令、测量、历史同步和升级按设备串行执行。

| 功能 | SDK 调用 | 返回与参数 |
| --- | --- | --- |
| 时间同步 / 读取 | `syncTime({ timestampMs, timezone })` / `getTime()` | 毫秒时间戳，整数小时偏移。半小时、四分之一小时时区需另行确认协议支持 |
| 固件 / 硬件版本 | `getFirmwareVersion()` / `getHardwareVersion()` | `{ version }` |
| 电量 | `getBatteryLevel()` | `{ level, isLevelValid, isCharging, isFull }`，先检查百分比是否有效 |
| 充电状态 | `getChargingState()` | `not_charging` / `charging` / `full` |
| 步数 | `getStepCount()` / `readStepCount()` | 当天累计步数，返回对象包含 `stepCount` |
| 采集周期 | `setCollectionPeriod({ periodSeconds: 300 })` / `getCollectionPeriod()` | 单位秒，0 关闭，非零最小 60，设置后检查 `success` |
| 蓝牙名称 | `setBluetoothName({ name: 'BCL-Ring' })` / `getBluetoothName()` | UTF-8 最多 12 字节，设置后检查 `success` |
| 自检 | `oneKeySelfInspection()` | 原始 `errorCode`、`hasError`、`faults` 和 `description` |
| 温度 | `measureTemperature(options)` / `readTemperature(options)` | 使用 `temperatureCelsius` 展示，`onProgress` 接收过程状态 |
| 电量推送 | `onBatteryPush(listener)` | 事件含原始值、有效标志及 Hex |
| 充电变化 | `onChargingStateChanged((state, event) => {})` | 返回取消监听函数，释放页面订阅时调用 |

设置名称、恢复出厂等指令可能使设备断连。用户确认清理数据后再调用 `clearStepCount()`、`deleteAllHistoryData()` 或 `restoreFactorySettings()`，按设备应答和重连读回确认结果。

### 4.1 主动测量

以下函数通过回调把心率结果交给页面，函数返回时表示测量已到成功终态。调用方负责 `try/catch` 和按钮状态。

```typescript
import { RingSDK, HeartRateResultEvent } from '@bcl/ring-harmonyos';

/** 更新过程读数，等待设备终态后完成本次测量。 */
export async function measureHeartRate(sdk: RingSDK,
  onValue: (event: HeartRateResultEvent) => void): Promise<void> {
  await sdk.startHeartRate({
    request: {
      collectTime: 30, collectFrequency: 50,
      waveformConfig: 0, progressConfig: 1, intervalConfig: 0
    },
    onMeasureValue: onValue
  });
}
```

血氧使用 `startBloodOxygen({ request, onMeasureValue, onProgress })`，常用请求为 30 秒、25 Hz、`waveformConfig: 0`、`progressConfig: 1`。事件提供血氧、心率与温度，最终完成事件可能只有进度，页面需保留最后一次有效读数。心率可额外订阅 `onWaveform`、`onRRInterval`，血氧可订阅 `onWaveform`、`onPerfusionRate`、`onBloodPressure`，实际事件由固件决定。

停止心率调用 `stopHeartRate()`，停止血氧调用 `stopBloodOxygen()`，同时处理原测量 Promise 的拒绝。体温使用 `measureTemperature()`，当前业务通过关闭连接结束未完成的体温任务。Demo 为测量设置 90 秒应用层总时限，客户可按产品需求管理总时限与后台取消。


心率结果帧 `31/00` 中温度后的扩展字节不再被解析为采集进度。进度通过 `31/FF` 事件及 `onProgress` 提供；`HeartRateResultEvent.progress` 仅保留为可选兼容属性。SDK 收到成功终态后保留固定 1000 毫秒尾包窗口，继续接收本次结果、波形和 RR 回调，随后用最新有效结果完成 Promise。若已有有效结果，返回值归一为 `status: completed`、`isTerminal: true`、`isSuccess: true`；未收到有效结果时返回终态事件。页面等待 Promise 结束后再释放测量状态，停止和断连仍按失败路径处理。

### 4.2 历史同步与复合指令

```typescript
import { RingSDK, HistoryDataSyncResult } from '@bcl/ring-harmonyos';

/** 读取未上传历史，进度回调用于页面展示，结果交给本地数据层保存。 */
export async function readHistory(sdk: RingSDK,
  onProgress: (percent: number) => void): Promise<HistoryDataSyncResult> {
  return await sdk.syncUnuploadedHistoryData({
    timestamp: 0,
    onProgress: (_total: number, _sequence: number, percent: number): void => {
      onProgress(percent);
    }
  });
}
```

全量读取使用 `syncAllHistoryData(options)`，返回 `records` 和最终状态，`no_data` 作为正常终态处理。历史停止使用 `stopHistoryDataUpload()`，等待停止处理结束后再进行后续操作。兼容别名为 `readAllHistoryData()`、`readUnUploadData()` 和 `deleteRingAllHistoryData()`。

App 复合指令为 `appEventBind()`、`appEventConnect()`、`appEventRefresh()`，可传 `request: { timestampMs: Date.now(), timezone: 8, filterTimestamp: 0 }`。连接和刷新需收到设备信息与历史终态，两部分按任意顺序到达均可完成，业务等待 Promise 成功后更新整体状态。`result.deviceInfo` 保存设备快照，`records` 保存历史，`finalEvent` 保留历史终态。首次绑定可能清理设备历史，应先向用户说明并确认。

Demo 将历史、复合与睡眠任务写入应用 `filesDir` 下的 NDJSON 归档，并提供系统保存器导出。异常或后台中断会保留已收部分。客户可沿用 `DataArchive.ets` 管理本地数据，处理存储失败与重试。

### 4.3 GoMore

| 场景 | SDK 调用 | 条件 |
| --- | --- | --- |
| 查询授权 | `queryGoMoreAuthStatus()` | 固件支持，返回授权状态与 MCU 标识 |
| 下发授权 | `sendGoMorePKey({ pKey })` | 使用目标戒指配套的 64 字节 UTF-8 PKey |
| 设置个人信息 | `goMoreSetPersonalInformation(request)` | 年龄 10～99、性别 0 / 1、身高 100～220 cm、体重 10～150 kg |
| 读取个人信息 | `goMoreGetPersonalInformation()` | 返回设备保存的参数，可选心率 / 摄氧量可能缺失 |
| 读取睡眠 | `readGoMoreSleepData(options)` | `onPacket`、`onModel` 回调，结果为 `models` |

个人信息可选字段为 `maxHeartRate`、`normalHeartRate`、`maxOxygenUptake`。睡眠读取可能返回无数据，真实总览与分期需要支持固件、算法授权和有效睡眠数据。App 连接 / 刷新及睡眠任务的中途结束可由应用关闭会话处理。

### 4.4 固件异常日志

先从 App 复合应答读取 `deviceInfo.features.abnormalLogSupported`。值为 `true` 表示固件报告支持，`false` 表示不支持，旧固件省略字段时为未知。原始能力值保留在 `abnormalLogSupportedStatus`。已确认支持后调用 `readAbnormalLog()`，等待收齐分包并通过 UTF-8 校验，返回完整 `FirmwareAbnormalLog`。

```typescript
import { RingSDK, FirmwareAbnormalLog } from '@bcl/ring-harmonyos';

/** 通过 App 刷新查询能力，再读取固件异常日志。 */
export async function readFirmwareLog(sdk: RingSDK): Promise<FirmwareAbnormalLog> {
  const refreshed = await sdk.appEventRefresh({
    request: { timezone: 8, filterTimestamp: 0 }
  });
  const supported = refreshed.deviceInfo?.features.abnormalLogSupported;
  if (supported !== true) {
    throw new Error(supported === false ? '设备不支持固件异常日志' : '设备未返回日志能力');
  }
  return await sdk.readAbnormalLog();
}
```

该示例的 App 刷新沿用校时和同步未上传历史的行为，业务应处理这次刷新返回的历史数据。若已有当前设备可信的能力快照，可检查快照后直接读取。

| 返回字段 | 含义 |
| --- | --- |
| `totalPacketCount` / `receivedPacketCount` | 固件总包数 / 本次收到的独立分包数 |
| `timestamp` / `date` | 原始 Unix 秒级时间戳 / 对应 `Date` |
| `logContent` | 收齐后按包序聚合并严格解码的完整 UTF-8 正文 |

SDK 发送空请求 `0x36/0x25`，兼容从 0 或 1 起始的连续包序，暂存乱序分包，相同重复包幂等处理。元数据不一致、重复包内容冲突、正文编码错误、超时或断连会使读取失败。同一 SDK 实例内重复读取会报告任务正在进行。读取有效新分包会续期应答等待，相同重复包不会延长等待。

读取指令保留设备异常日志。导出结果可作为第 5.4 节诊断 ZIP 的第三个参数。

### 4.5 SN 与算法参数

| 功能 | 调用 | 返回与边界 |
| --- | --- | --- |
| SN 写入 | `sdk.setSNCode(snCode)`，`F2/45` | `{ status, isSuccess }`，状态 1 成功；原始 UTF-8 正文上限 240 字节 |
| SN 读取 | `sdk.getSNCode()`，`F2/46` | `{ snCode }`，去掉首尾填充，保留内部合法空格；空值、内部控制字符或非法 UTF-8 抛出解析错误 |
| 算法写入 | `sdk.setAlgorithmParameterConfig(config)`，`37/30` | `{ statusRawValue, isSuccess }`，状态 0 成功 |
| 算法读取 | `sdk.getAlgorithmParameterConfig()`，`37/3C` | `{ config }`，校验四字节字段和范围 |

| `AlgorithmParameterConfig` 字段 | 范围与单位 |
| --- | --- |
| `longSleepStartHour` | 0～23，设备保存的长睡开始小时 |
| `longSleepEndHour` | 0～23，设备保存的长睡结束小时 |
| `stepCountInitialThresholdSeconds` | 2～20 秒 |
| `ppgPeriodicMeasurementDurationSeconds` | 20～240 秒 |

四项均使用整数，长睡时段允许跨午夜或开始、结束小时相同。修改前读取原值，用户确认后写入并读回核对。SN 和算法设置使用各自的 `isSuccess`，两条指令的成功状态数字不同。

```typescript
import { RingSDK, AlgorithmParameterConfig } from '@bcl/ring-harmonyos';

/** 用户确认写入值后执行，检查各自状态并读回算法配置。 */
export async function configureRing(sdk: RingSDK, snCode: string,
  config: AlgorithmParameterConfig): Promise<AlgorithmParameterConfig> {
  const snResult = await sdk.setSNCode(snCode);
  if (!snResult.isSuccess) throw new Error('设备未确认 SN 写入');
  const configured = await sdk.setAlgorithmParameterConfig(config);
  if (!configured.isSuccess) throw new Error('设备未确认算法配置');
  return (await sdk.getAlgorithmParameterConfig()).config;
}
```

### 4.6 GoMore 一键授权

`checkAndAuthorizeGoMore(companyKey, options)` 由共享 `RingSDK` 编排设备和服务端操作。调用前准备当前环境的 BCL Token、公司 Key 和当前戒指真实广播 MAC。`options.network` 传入共享网络 SDK，协议 MCU ID 由设备响应的 `mcuIdHexString` 获取。

```typescript
import { RingSDK, BCLRingNetworkSDK, GoMoreAuthResult } from '@bcl/ring-harmonyos';

/** network 来自 HarmonyNetworkClient.sdk，复用该服务的持久 Token。 */
export async function authorizeGoMore(sdk: RingSDK, network: BCLRingNetworkSDK,
  companyKey: string, macAddress: string): Promise<GoMoreAuthResult> {
  return await sdk.checkAndAuthorizeGoMore(companyKey, { network, macAddress });
}
```

步骤依次为 `queryingDeviceAuthStatus`、`queryingServerPKeyStatus`，服务端未登记时继续 `requestingPKey`、`sendingPKeyToDevice`、`savingAuthInfo`，最后 `completed`。已有服务端 PKey 记录时按现有原生规则直接返回 `isAuthorized: true`、`isNewlyAuthorized: false`。该分支沿用登记状态，不再次下发设备密钥。

新申请的 PKey 下发后需确认返回 MCU 与当前设备一致且设备已授权，再保存服务端记录。设备确认后若保存失败，可在同一连接、同一公司 Key 下重试，复用待保存结果。重新连接后需重新核对设备和服务端状态。同一会话中的重复一键授权会报错，业务在授权期间锁定换设备及其他冲突操作。

返回 `GoMoreAuthResult` 包含 `isAuthorized`、`isNewlyAuthorized`、`mcuId`、`macAddress` 和 `pKey`。公司 Key、PKey 与 MCU 标识按客户凭证及隐私策略处理，页面和普通日志只展示步骤及授权状态。独立申请、查询、保存方法见第 6.3 节。

鸿蒙 Demo 在“系统设置”提供 SN 和算法参数操作，“GoMore”提供 BLE 与一键授权，“网络接口 → GoMore”提供三条独立服务方法。新增操作复用网络页当前服务及登录态。

## 5. 云端 SDK 集成

### 5.1 原生网络与 Token

`HarmonyNetworkClient` 内置原生请求、Preferences Token、下载和 gzip/Base64。构造时传入 `UIAbilityContext`，通过 `.sdk` 调用共享云端方法。

```typescript
import { common } from '@kit.AbilityKit';
import { HarmonyNetworkClient, HarmonyNetworkOptions } from '@bcl/ring-harmonyos';

/** 创建一个当前服务的网络运行时，业务所有者在后台或退出时调用 close。 */
export function createRingNetwork(context: common.UIAbilityContext): HarmonyNetworkClient {
  const options = new HarmonyNetworkOptions();
  options.region = 'domestic';
  options.timeoutMs = 30000;
  options.maxDownloadBytes = 128 * 1024 * 1024;
  return new HarmonyNetworkClient(context, options);
}

/** 导入业务已有且受 BCL 服务认可的 Token。 */
export async function useRingToken(network: HarmonyNetworkClient, token: string): Promise<void> {
  await network.sdk.setToken(token);
}
```

Token 在应用沙箱 Preferences 中按区域与基础地址隔离保存，切换配置应创建新运行时。客户退出登录或切换账号时调用 `await network.sdk.clearToken()`。`refreshToken()` 延长服务端时效；`createToken(companyApiKey, stableUserId)` 创建并自动保存 Token。公司 Key 由合作对接人员提供，生产凭证按客户认证流程管理。

默认国内基址为 `https://ali.bravechip.cn`，SDK 自动增加 `/api`，自定义 `baseURL` 时避免重复前缀。海外区域使用 `region: 'overseas'`，路径直接拼接；正式环境与服务方确认 HTTPS 地址。原生网络自动使用 `clientType: HarmonyOS`，按运行时计算 `timeZone`，携带 `Authorization: Bearer ...` 和 `access_token`。

### 5.2 请求、文件及日志配置

| 配置 / 能力 | 当前行为 |
| --- | --- |
| `HarmonyNetworkOptions.timeoutMs` | 默认 30000 毫秒，原生连接及读取超时 |
| `maxDownloadBytes` | 默认 128 MiB，流式下载大小上限 |
| `onLog(message)` | 请求方法、URL、Header、文本请求 / 响应、HTTP 状态和失败详情 |
| `network.close()` | 取消当前原生请求和下载，关闭后创建新实例 |
| `readHarmonyFile(path, maxBytes)` | 读取沙箱文件或系统选择器授权 URI，返回 `ArrayBuffer`，默认上限 128 MiB |
| `writeHarmonyFile(path, data)` | 写入二进制并处理短写，调用方准备目标目录 |
| 固件下载 | 临时 `.part` 流式写入，验证 HTTP 状态、非空与大小后替换最终文件，取消 / 失败清理临时文件 |
| 文件上传 | UTF-8 multipart，字段名 `file`，Demo 选择文件读取上限 16 MiB |

当前鸿蒙原生网络 `onLog` 回调传出原始 URL、Header 与文本内容，其中可能包含 Token、Key、签名参数和健康数据。接入客户统一日志前先完成脱敏，开发导出的原始诊断文件按授权范围保存和传递。蓝牙原始 Hex 同样可能包含 PKey、MCU 标识或个人参数，日志策略需覆盖这些字段。

### 5.3 初始化统一日志与历史查询

扫描、GATT、普通协议与 HTTP 诊断统一进入 `harmonyLogger`。在应用级初始化一次配置，页面订阅实时记录并在销毁时调用返回的取消函数。日志记录包含毫秒时间戳、等级、模块和消息。

```typescript
import { common } from '@kit.AbilityKit';
import {
  HarmonyLogLevel, HarmonyLogOptions, HarmonyLogEntry, harmonyLogger
} from '@bcl/ring-harmonyos';

/** 配置应用级输出，并为当前页面返回独立的取消订阅入口。 */
export function initializeRingLogs(context: common.UIAbilityContext,
  onEntry: (entry: HarmonyLogEntry) => void): () => void {
  const options = new HarmonyLogOptions();
  options.consoleLevel = HarmonyLogLevel.Info;
  options.filesDir = context.filesDir;
  options.fileLevel = HarmonyLogLevel.Debug;
  harmonyLogger.configure(options);
  return harmonyLogger.subscribe(onEntry);
}
```

默认可订阅实时记录。省略 `consoleLevel` 关闭 SDK 控制台输出，省略 `filesDir` 关闭文件输出。等级支持 `Debug`、`Info`、`Warning`、`Error`，控制台和文件分别按最小等级过滤。Demo 默认两端都记录 Debug 及以上，客户按联调需求配置。

文件追加到 `filesDir/BCLRingLog/yyyy-MM-dd.log`，日期使用设备本地时区。首次写入和日期切换时清理超出 7 个的日期文件。同日重启继续追加。写入采用串行异步批处理，后台或读取前可 `await harmonyLogger.flush()` 等待队列提交。

```typescript
import { HarmonyLogPage, harmonyLogger } from '@bcl/ring-harmonyos';

/** 读取最新日期的最后一页，交给页面显示。 */
export async function readLatestLogPage(): Promise<HarmonyLogPage | undefined> {
  const days = await harmonyLogger.listLogDays();
  if (days.length === 0) return undefined;
  return await harmonyLogger.readLogPage(days[0]);
}
```

`listLogDays()` 按日期从新到旧返回。调用 `readLogPage(day, previousEnd)` 读取更早一页，`previousEnd` 来自上一页结果，为 0 时已到文件开头。每页最多 128 KiB，分页处理 UTF-8 字符边界。Demo 的“清空”清理浮窗实时列表，历史文件继续按保留规则管理。

普通回包日志在同一条多行记录中展示实际命令、子命令、帧序号、完整 Hex 和 SDK 解析值，解析失败附原因。已有扫描、连接及网络 `onLog` 文本回调继续可用。客户同时接入旧回调和实时订阅时，应避免在同一列表重复展示。

SDK 日志输出保留原始参数、完整 Hex 以及 HTTP 凭证字段。启用 SDK 控制台和文件输出会记录这些原始内容；客户自行输出或传递日志时按授权范围进行脱敏。`subscribe` 处理后的显示内容不会改写 SDK 已保存的原始日志文件。

### 5.4 导出诊断 ZIP

`harmonyLogger.createDiagnosticZip(cacheDir, archivePaths, firmwareLog)` 先提交待写日志，再将当前保留日志与调用方提供的归档快照打包。`archivePaths` 使用应用内已存在的历史、网络及 OTA 诊断文件路径，可参考 Demo 的 `DataArchive.listPaths(filesDir)`。

| ZIP 目录 | 内容 |
| --- | --- |
| `BCLRingLog/` | 当前保留的日期日志 |
| `Diagnostics/` | 调用方传入的任务诊断归档，有文件时加入 |
| `FirmwareAbnormalLog/` | 显式传入的完整固件异常日志，文件名为 `abnormal_log_<timestamp>.log` |

下面示例由客户页面提供系统保存器回调，该回调接收建议文件名并返回授权保存 URI，用户取消时返回空字符串。

```typescript
import { common } from '@kit.AbilityKit';
import { FirmwareAbnormalLog, harmonyLogger } from '@bcl/ring-harmonyos';

/** 打包后由系统保存器选择位置，所有结束路径都清理本次缓存。 */
export async function exportRingDiagnostics(context: common.UIAbilityContext,
  archivePaths: string[],
  chooseSaveUri: (fileName: string) => Promise<string>,
  firmwareLog?: FirmwareAbnormalLog): Promise<void> {
  const bundle = await harmonyLogger.createDiagnosticZip(
    context.cacheDir, archivePaths, firmwareLog);
  try {
    const uri = await chooseSaveUri(bundle.name);
    if (uri.length === 0) return;
    await bundle.saveTo(uri);
  } finally {
    await bundle.dispose();
  }
}
```

`saveTo(uri)` 写入系统保存器授权的位置，`dispose()` 释放本轮临时 ZIP 与打包副本，原始运行日志和归档文件继续保留。所有来源均为空时，打包会报告暂无可导出的日志。先完成打包再打开保存器，可使本轮快照在选择器触发后台处理后继续保存。

Demo 提供“导出本地 ZIP”和“导出含固件日志 ZIP”。后者先执行 App 刷新，包含校时与未上传历史同步，检查支持位后才读取异常日志。未连接、能力未知 / 不支持或读取失败时，页面显示原因并继续打包本地日志。只读固件异常日志的协议调用本身保留设备日志。

## 6. 设备绑定、历史上传与查询示例

蓝牙连接、戒指复合绑定和云端绑定分别由对应 API 执行。云端请求可在没有蓝牙连接时使用；上传实际设备数据前确认用户、MAC 与目标服务。

```typescript
import { HarmonyRingConnection, HarmonyNetworkClient } from '@bcl/ring-harmonyos';

/** 在已有登录态下绑定云端设备，并更新当前固件信息。 */
export async function bindCloudDevice(connection: HarmonyRingConnection,
  network: HarmonyNetworkClient, macAddress: string): Promise<void> {
  if (!macAddress) throw new Error('请先取得扫描广播中的真实 MAC');
  await network.sdk.bindDevice(macAddress);
  const firmware = await connection.sdk.getFirmwareVersion();
  await network.sdk.updateDeviceInfo({ macAddress, softwareVersion: firmware.version });
}

/** 查询近一天云端历史，时间范围使用秒。 */
export async function queryRecentHistory(network: HarmonyNetworkClient,
  macAddress: string): Promise<void> {
  const endTime = Math.floor(Date.now() / 1000);
  const records = await network.sdk.queryHistoryData({
    macAddress, startTime: endTime - 86400, endTime
  });
  // records 交给业务数据层与页面，健康记录按授权范围使用。
}
```

### 6.1 历史字段与单位转换

蓝牙 `RingHistoryRecord` 转换为云端 `BCLRingHistoryRecord` 后调用 `uploadHistory(records, mac)`。完整转换可复用交付 Demo 的 `entry/src/main/ts/network-demo.ts` 中 `parseNetworkArchive()`，该函数消费 `DataArchive.ets` 生成的 NDJSON。直接处理内存中的历史时，按相同字段映射。

| 蓝牙 / 业务来源 | 云端字段或单位 |
| --- | --- |
| 广播 `macAddress` | `mac`，使用真实广播 MAC |
| `timestamp` | `time`，Unix 秒 |
| `sequence` / `totalNumber` | `indexNumber` / `totalNumber` |
| `temperatureRaw` | `temperature`，保留 0.01 ℃ 原始值 |
| `activityIntensity` | `exerciseIntensity` |
| `piReserved` / `resReserved` | `measurementMarker` / `reserve` |
| `arrayCount` / `arrayValues` | `rrCount` / `rrBytes`，uint16 数组按小端转换为有符号字节值 |
| `extensions` | 电压用原始毫伏、温度数组用原始 0.01 ℃，其余按 Demo 映射保留 |
| 累计 `stepCount` | 按设备及时间归并，计算当天值时避免把每条累计步数直接相加 |
| 云端查询 `startTime` / `endTime` | 输入为秒，主动测量 `testTime` 和时间线返回时间为毫秒 |

先保存同步数据，再上传与记录成功状态。空记录跳过上传，失败保留数据以便补传。去重与重试按用户、MAC 和记录时间等业务键管理。

GoMore 蓝牙事件的 `type` 为 `overview` / `stages`，云端模型中的 `type` 表示睡眠类型。Demo 的归档转换会使用 `sleepType` 映射云端 `type` 并保留 `resType` 等字段，上传前按对应模型转换。

### 6.2 常用云端接口

下列方法均通过 `network.sdk` 调用。

| 场景 | SDK 方法 | 参数 / 结果 |
| --- | --- | --- |
| 最新历史 | `loadUserLatestHistory()` | 最新对象或 `null` |
| 历史上传 | `uploadHistory(records, mac)` / `uploadHistoryData(mac, records)` | 已转换的云端模型数组 |
| 主动测量 | `insertActiveMeasureData({ mac, testType: '心率', value: '72' })` / `queryActiveMeasureData()` | 成功测量后由业务主动保存 |
| 睡眠 | `getSleepData({ startTime, endTime })` / `getSleepDataByWeekOrMonth(dates)` | 单日对象或 `null`，日期数组用 `yyyy-MM-dd` |
| GoMore | `uploadGoMoreSleepData(models)` / `getGoMoreSleepData(query)` / `getGoMoreSleepDataBatch(dates)` | 需对应固件、授权及正确模型 |
| 运动 / 时间线 | `getSportData(query)` / `getTimeline(startTime, endTime)` | 时间范围输入秒 |
| 设备 / 目标 | `getDeviceByMac(mac)` / `saveUserTarget(target)` / `getUserTarget()` | 参数沿用云端业务模型 |
| 血压 / 血糖 | `uploadBloodPressureData(mac, waveData)` / `uploadBloodGlucoseData(mac, waveData)` | 五元波形或对象数组，鸿蒙原生适配完成 gzip/Base64 |
| 文件 / 反馈 | `uploadFile(arrayBuffer, fileName, mimeType)` / `questionFeedback(...)` | 上传返回 `{ url, fileName }`，反馈日志路径通常用返回的 `fileName` |
| 固件检查 | `checkFirmwareUpdate(version)` | 返回 `hasNewVersion`、版本、下载地址及文件名 |
| 固件目录 | `getFirmwareVersionList(category)` | 返回条目含 `fileName`、`filePath`、`fileUrl`，按设备确认分类 |
| 下载固件 | `downloadFirmware(url, fileName, destinationPath, onProgress)` | 进度 0～1，成功返回本地保存路径 |
| 解绑 / 账号 | `unbindDevice(mac)` / `logout()` / `deleteAccount()` | 成功后业务同步清理本地状态与 Token |

固件分类由设备系列确定，从列表中由用户明确选择适配条目。下载使用 `fileUrl`，文件路径字段按服务端含义展示。云端业务规则可结合[获取 Token](../sheng-ji-fu-wu/huo-qu-token.md)、[睡眠服务](../sheng-ji-fu-wu/shui-mian-fu-wu.md)和[固件列表](../sheng-ji-fu-wu/huo-qu-gu-jian-lie-biao.md)对照。

### 6.3 GoMore PKey 服务端接口与网络兼容

以下方法由 `network.sdk` 调用，可复用现有 Token、区域和请求适配。

| 方法 | HTTP 路径 | 返回 |
| --- | --- | --- |
| `requestGomorePKey(deviceId, apiKey)` | GET `/app/requestGomorePKey`，Query 传 MCU ID 与公司 Key | PKey 字符串或 `null` |
| `getGomorePKeyStatus(deviceId)` | GET `/app/getPKeyByDeviceId/{deviceId}` | 已登记 PKey 或 `null` |
| `saveGomorePKey(companyApiKey, deviceId, mac, pkey)` | POST `/app/saveGomorePKey`，JSON 传四项参数 | 成功为 `void` |

国内路径自动加 `/api`。这里的 `deviceId` 是协议 MCU ID，`mac` 是真实戒指 MAC。业务状态 601 转为 `BCLNetworkError` 的 `quota_exceeded`，处理申请配额问题；401 使用 `token_error` 处理登录态失效。空 Key、空 MCU ID 等参数在发送前校验。

共享网络注入类型为 `BCLFetch`、`BCLFetchRequest`、`BCLFetchResponse`，请求适配需原样传递字符串或 `ArrayBuffer`，响应仅需 `ok`、`status` 与异步 `json()`。文件参数支持 `ArrayBuffer`、视图和提供 `arrayBuffer()` 的 Blob 兼容对象。JSON 解析失败为 `decoding_error`，顶层非对象响应为 `invalid_response`。

`loadUserLatestHistory()` 仅按当前 Token 查询，无需 MAC 或时间范围。无有效记录时返回 `null`，存在记录时将缺失或为 null 的 `stepCountingType` 归一为 0，保留其他字段和原始单位。

## 7. 固件升级接入

鸿蒙升级入口位于 `HarmonyRingConnection`，由平台层准备专用 GATT、通知和写入类型，再调用共享升级执行器。应用控制升级期间的设备独占、文件选择、确认、前后台取消及重连。

| 类型 | 鸿蒙入口 | 前提 |
| --- | --- | --- |
| Apollo | `checkApolloChannel()`、`startApolloUpgrade(bytes, options)`、`stopApolloUpgrade()` | 同一连接中的 Apollo 特征，实际 MTU ≥ 240，237 字节无响应写入 |
| Nordic | `checkNordicApplication()`、`enterNordicBoot(name, planned)`、`startNordicBootUpgrade(firmware, options)`、`stopNordicOta()` | Secure DFU 单 application ZIP，03 / 04 入口，Boot 独立连接 |
| PHY | `checkPhyApplication()`、`enterPhyBoot()`、`startPhyBootUpgrade(bytes, options)`、`stopPhyBootUpgrade()`、`rebootPhyBoot()` | HEX16 / HEX，Boot FF02 / FF03 / FF04，实际 MTU ≥ 240，237 字节写入 |

### 7.1 Apollo 调用示例

```typescript
import {
  HarmonyRingConnection, readHarmonyFile, parseApolloFirmware
} from '@bcl/ring-harmonyos';

/** 用户确认固件适配后，在已有普通连接上执行 Apollo 升级。 */
export async function upgradeApollo(connection: HarmonyRingConnection,
  filePath: string, onProgress: (percent: number) => void): Promise<void> {
  const firmware = new Uint8Array(readHarmonyFile(filePath));
  parseApolloFirmware(firmware);
  connection.checkApolloChannel();
  await connection.startApolloUpgrade(firmware, {
    onProgress: (progress): void => { onProgress(progress.percent); }
  });
  // 协议已完成，后续由应用重新扫描目标、连接并读取实际版本。
}
```

`filePath` 为应用可访问的文件或系统选择器授权 URI。文件结构检查后由用户核对型号。取消时调用 `connection.stopApolloUpgrade()`，并等待启动方法结束。正文进度 100% 后仍需校验与重启确认，协议完成后重新连接原设备并读取实际固件版本。

### 7.2 Nordic Secure DFU

1. 使用 `readHarmonyNordicFirmware(path)` 读取 ZIP，验证 manifest、DAT / BIN 引用、长度及条目 CRC。支持 Stored / Deflate 单 application 包。
2. 在应用态连接调用 `checkNordicApplication()`，检查实际 03 / 04 特征。
3. 调用 `enterNordicBoot(temporaryName, planned)`，在 `planned(target)` 保存本轮关联目标及所选固件。该流程要求 Enter 确认和真实断连。
4. 03 使用本次临时广播名定位唯一目标，明确不支持 Set Name 时按可验证地址处理。04 使用原系统设备标识与系统绑定信息。
5. 创建新的 `HarmonyConnectOptions`，设置 `nordicBoot = true`，按目标设置 `nordicBonded`，使用新的 `HarmonyRingConnection` 连接 Boot。Boot 就绪后调用 `startNordicBootUpgrade(firmware, options)`。
6. 同包重试依据设备偏移和 CRC。收到最终 Execute 后恢复原应用态连接，读取实际版本。取消调用 `stopNordicOta()`，等待已提交写入排空。

Boot 专用连接通过升级方法访问通道。当前支持标准 Secure DFU 单 application，其他升级包与入口需要单独适配。完整页面流程见交付 Demo 的 `NordicPanel.ets`。

### 7.3 PHY 与 Boot 恢复

截至 2026-12-03，项目记录已有用户反馈鸿蒙 PHY 基本固件升级真机通过。中断恢复、同名目标和异常阶段回归仍需逐项保留验收记录，手机、固件、MTU 和前后版本以实际日志确认。

1. 使用 `parsePhyFirmware(bytes)` 预检适配的 HEX16 / HEX，准备固件持久副本、校验信息及原应用 MAC。
2. 正常升级在应用态调用 `checkPhyApplication()`、`enterPhyBoot()`，等待模式指令触发真实断连。应用态切换只要求 FF02 有响应写入能力。
3. 重新扫描，按原应用 MAC+1 定位唯一 PPLUSOTA 候选。已有 Boot 的设备可在恢复页直接扫描选择 `phyBoot` 候选，确认真实广播 MAC。
4. 新连接的 `HarmonyConnectOptions.phyBoot = true`。`connect()` 在 Boot 检查 FF02 有响应写入、FF03 通知、FF04 无响应写入及实际 MTU。
5. 调用 `startPhyBootUpgrade(bytes, { payloadSize: 237, ... })`。鸿蒙入口按当前连接 MTU 传入实际能力，共享执行器使用 237 字节数据报文。
6. 返回 `protocolCompleted` 后，应用先持久记录已收到 `0083`，再在同一 Boot 连接调用 `rebootPhyBoot()`。重新扫描原应用 MAC，连接并读回实际版本。

中断后保留恢复文件及目标身份，下一次从首分区完整重刷。当前记录和文件持久化由客户应用负责，Demo 的 `PhyPanel.ets` 已提供完整恢复示例。固件副本缺失或目标身份不明确时需重新选择并确认。

### 7.4 页面移植与取消

交付 Demo 中 `ApolloPanel.ets`、`NordicPanel.ets`、`PhyPanel.ets` 位于 `entry/src/main/ets/`，配合 `DataArchive.ets`、`DemoLifecycle.ets`、`NetworkPanel.ets` 与主页面使用。移植时一并保留实际引用的文件、资源和生命周期处理。

三类升级均提供本地文件和云端目录选择入口。系统选择器导致应用进入后台时，按生命周期处理当前连接，返回后重新连接预检。实际传输期间进入后台、用户停止或断连时结束本轮任务，等待写入排空。取消后的设备状态由协议和固件决定，应用应重新确认模式后继续处理。

## 8. 错误处理与客户验收

### 8.1 常见问题

| 表现 | 处理 |
| --- | --- |
| 无法解析 `@bcl/ring-harmonyos` | 检查 HAR 是否存在、依赖相对路径和 DevEco 同步结果，确认使用同版本交付文件 |
| 安装报 `9568320 / no signature file` | 检查客户工程签名配置、当前产品绑定和设备授权 |
| 扫描失败或无结果 | 检查蓝牙授权、系统开关和其他扫描任务。可用 `scanner.start(false, 8000)` 采集定制广播 |
| 连接卡在 MTU | 检查 GATT / MTU 日志，普通业务可用新连接及 `preferredMtu = 0` 重试 |
| 普通业务等待应答超时 | 检查 `commandTimeoutMs` 与设备回包，Demo 使用 8000 毫秒；连接准备超时由 `timeoutMs` 管理 |
| `quota_exceeded` / 业务 601 | GoMore PKey 申请配额超限，核对公司授权与配额后再操作 |
| 固件异常日志读取失败 | 检查支持位、连接与分包解析原因，Demo 可继续导出本地诊断 |
| 历史日志或 ZIP 为空 | 检查是否配置 `filesDir`、是否已有日志或归档，文件读取前等待 `flush()` |
| 业务通道未就绪 | 等待 `connect()` 成功，核对实际 GATT，确认设备处于应用态 |
| 广播 MAC 与系统 ID 不同 | 用本次扫描的 `deviceId` 连接，用真实 `macAddress` 处理设备身份 |
| 充电时电量无有效百分比 | 按 `isLevelValid`、`isCharging`、`isFull` 展示状态 |
| 测量失败 | 根据错误 `status` 提示佩戴、充电、忙碌、超时或停止，恢复页面忙碌状态 |
| 历史或睡眠为空 | 将 `no_data` 视为正常结果，检查设备是否已有有效记录及算法授权 |
| 自检出现未识别状态位 | 保留原始 `errorCode`，交由对接人员核对固件故障位定义 |
| HTTP 401 / `token_error` | 清理过期登录态并重新认证，确认区域及基础地址与 Token 一致 |
| `http_error` / `server_error` | 分别检查 HTTP 状态和云端业务状态，保留脱敏链路 |
| 文件读取或下载失败 | 检查 URI 授权、沙箱空间、目录、大小上限和 HTTP 响应 |
| OTA 预检失败 | 检查目标型号、固件格式、实际 MTU、GATT 与设备模式，停止前先保存诊断 |

### 8.2 已有真机记录

| 范围 | 当前记录 |
| --- | --- |
| 基础链路 | 2026-11-18，API 26 / UWON-R1 完成扫描、连接、MTU 247、版本、电量、时间、主动断开重连和后台清理 |
| 测量与设备管理 | 2026-11-30，API 26 / BCL603S3L 完成体温、心率、血氧及波形接收，采集周期与名称写入读回，历史全量与未上传、复合连接 / 刷新 |
| GoMore | 授权状态与个人信息读写、睡眠无数据终态已验证；真实授权成功及有效睡眠总览 / 分期待验证 |
| 云端与文件 | API 26 本地原生适配自检 35/35，覆盖 HTTP、中文 multipart、gzip、持久 Token、下载与取消。真实国内服务完成 Token、授权历史上传查询、固件列表与下载读回 |
| Apollo | 实机通道 / MTU 预检、目录下载及 BIN 结构检查通过；固件分片传输、ACK 与刷写后版本验证待专项 |
| Nordic | ZIP 目录下载、DAT / BIN / CRC 预检通过；匹配样机的 03 / 04 模式切换、刷写与恢复待专项 |

以上记录对应特定手机与固件。API 24、其他机型、权限拒绝、异常断连、长时间和大批量任务，以及破坏性操作按客户验收计划继续验证。

### 8.3 客户发布前检查

1. 从客户工程依赖 HAR，在目标手机验证授权允许 / 拒绝、蓝牙关闭、冷启动扫描、连接、断开与重连。
2. 验证主要业务命令、测量正常 / 停止 / 失败、后台返回与旧回调清理，确认 UI 不接受重复任务。
3. 核对历史完整性、温度和时间单位、累计步数、GoMore 类型转换、本地保存与云端补传。
4. 验证 Token 持久化、切换用户 / 服务、过期和退出登录，确认日志与导出文件中的敏感字段按授权范围处理。
5. 对实际交付的 OTA 类型，验证完整升级、取消、后台、中途断连、重新进入应用后的恢复和实际版本读回。
6. 联调问题附 SDK 交付版本、系统 / API、硬件 / 固件、复现步骤、原始广播、GATT、实际 MTU、发送 / 响应 Hex 及脱敏网络日志。

## 9. 参考资料

- 同目录的 [Uni-app SDK 客户对接指南](uniapp-sdk.md)和[原生微信小程序 SDK 客户对接指南](wechat-miniprogram-sdk.md)。
- 完整交付源码中的 `packages/harmonyos-sdk/README.md` 与 `examples/harmonyos-demo/README.md`，包含平台接口、Demo 操作及现场记录。
- 交付源码中的 `docs/鸿蒙首轮真机验收记录.md` 和 `docs/鸿蒙TypeScript复用与ArkTS兼容验证记录.md`。
- [HarmonyOS 权限申请 API](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-abilityaccessctrl)。
