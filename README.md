# P4CAN-Custom-Release

> [!CAUTION]
> **固件涉及车辆 CAN 通信与行车安全，仅供封闭场地交流学习与调试使用。请自行评估风险并为自身行为负责，作者无偿发布，不承担任何后果。**

> [!NOTE]
> 本仓库**仅发布编译后的二进制固件与配套 iOS 巨魔版 App（不开放源码）**。核心框架与所引用模块的源码请参阅下方「[上游鸣谢](#上游鸣谢)」中的各开源项目。

## 在线交互预览

**[👉 点击在线体验 iOS App 界面 & 固件 Web 后台交互模拟（GitHub Pages）](https://lianajdbduxn.github.io/P4CAN-Custom-Release/)**

- 支持在浏览器里一键切换 **iOS 巨魔版 App（`v4.9.9.55`）** / **固件 Web 后台（`192.168.4.1`）** 以及 **浅色 / 深色模式**。
- 可交互体验电池健康详情页（功率条、参考容量重算）、系统健康重启记录、SmartShift / TLSSC / 空调干燥开关与 Build 55 Wi-Fi 高速导出流程（纯前端模拟数据，不含任何源码）。

---

## 最新版本：v3.29.3-DIAG4.9.9

适配硬件：**ESP32-P4（post-v3）+ ESP32-C6，32 MB Flash + PSRAM**（Model 3 / Model Y，不含 Model YL）。

已实车全天验证：**无挂挡失败、无误触、无重启、无重置弹窗**。

### 主要特性与修复

- **TLSSC 免重启深度增强**：
  - `0x331` NVS 缓存 + 启动 30 秒高优保持 + 相位护盾防撞帧。
  - P 档 / 远程预热阶段事件驱动 `1+6` 跟发压制（行车保持 `1+1`，AP4 停发即归零，不影响休眠）。
  - **四门全接入**防重启唤醒重开窗（主驾门、左后门、副驾门、右后门拉开均自动重新武装）。
- **SmartShift 自动换挡优化**：
  - 区分空载就绪（`01 02`）与踩刹就绪（`11 12`），兼顾上车第一脚秒挂与黑屏异常态零误触。
  - **D/R → P 未松刹车锁死保护**：停稳踩刹车或解安全带自动回 P 档时，在物理松开刹车前禁止再次触发自动换挡。
  - **PSRAM 双缓冲自动换挡黑匣子**：自动保留最新一次 P 档异常前后原始帧（正常行车不清空，新异常自动覆写）。
- **驻车空调蒸发器干燥**：P 档 + 锁车 + 无人 + 本次行程制冷过才触发，定时吹干后自动还原空调模式与温度。
- **副驾迎宾防夹保护**：检测到副驾后排有人时单次打断第三方迎宾座椅后移，避免挤压后排乘客（不干预手动按键）。
- **电池健康详情页升级**（被动监听 `0x332` / `0x3D2` / `0x3B6`，零 CAN TX）：
  - 保持首页简洁，在「电池健康」详情页展示最高/最低温度与模组号、最高/最低电芯电压与压差及电芯号、累计使用/充电度数、等效循环次数与累计行驶里程。
- **配套 iOS 巨魔增强版 App（`v4.9.9.55` / Build 55）**：
  - 巨魔列表与 App 内同步显示完整版本号 `4.9.9.55`。
  - 平时通过蓝牙无感控制；导出抓包/黑匣子或上传 OTA 时，自动断开当前已连接的 Wi-Fi 并切入板载热点高速传输，期间自动暂停蓝牙轮询防断连，完成后自动切回蜂窝网络并弹出系统分享面板。

---

## 下载与刷写

请在 **[Releases 页面](https://github.com/Lianajdbduxn/P4CAN-Custom-Release/releases/latest)** 下载：

| 文件名 | 用途 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| `P4CAN-v3.29.3-Custom-C6-32M-DIAG4.9.9-OTA.bin` | 网页 / App OTA 升级包 | 1,533,344 B | `b396c0d7101956a17439d32907ea346b49dccfd9d7f373e1cf73f648c707fe81` |
| `P4CAN-v3.29.3-Custom-C6-32M-DIAG4.9.9-FULL.bin` | 32 MB USB 线刷完整包（救砖/首次刷入） | 33,554,432 B | `30dab4f6073fc09a26c01caa066d221316dec6f6e336e113a0de3dfe2fd9b7c6` |
| `Tsl-p4-DIAG4.9.9-iOS15-Build55-TrollStore.ipa` | iOS 15+ 巨魔增强版管理 App（版本 `4.9.9.55`） | 307,878 B | `3ee0cb28bde541262ee318b49a88f863ff8dbd35893243cccd4496f64fea4804` |
| `SHA256SUMS.txt` | 校验清单 | — | — |

> 刷写 OTA 前建议先备份完整包 `FULL.bin` 与 USB 数据线，以备异常时线刷恢复。

---

## 上游鸣谢

本项目基于并参考了以下开源项目与社区研究，特此致谢（详见 [NOTICE.md](NOTICE.md)）：

- **@06066060606060** — [P4can-universal-unlock](https://github.com/06066060606060/P4can-universal-unlock)：P4-CAN 通用底层框架与 `v3.29.3` 基线。
- **@baicyber** — [P4can-No-Reboot](https://github.com/baicyber/P4can-No-Reboot)：`0x331` TLSSC 缓存回放免重启思路、唤醒诊断与蓝牙管理架构。
- **@kl79613** — [P4Can-automatic-shifting](https://github.com/kl79613/P4Can-automatic-shifting)：SmartShift 自动换挡核心引擎（MIT）。
- **@lipanlp** — [Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra)：动力电池健康监控、芯片温控与板卡启动黑匣子参考（GPL-3.0）。
- **@lingxin7377** — [P4CAN-ProMax](https://github.com/lingxin7377/P4CAN-ProMax)：驻车空调干燥等功能思路参考。
- **@dalathegreat** — [Battery-Emulator](https://github.com/dalathegreat/Battery-Emulator)：特斯拉 BMS CAN 帧解码参考。
- **flipper-tesla-fsd**：`0x331` TLSSC 恢复原理参考。

---

## 安全与合规

- 本工具仅供封闭场地技术研究与调试使用，在公共道路上使用可能违反当地法规。
- 刷机前请确认已准备救砖手段（`FULL.bin` 完整包 + USB 线）。
- 本项目与所有上游项目均与特斯拉公司（Tesla, Inc.）无任何关联。Tesla、Model 3、Model Y 等商标归其各自所有者所有。
