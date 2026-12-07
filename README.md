# P4-3can-Lx-promax · 更新说明 · Release Notes


1. 修复 AP 常驻远光 · Fix AP forced high beam 在 Autopilot 内按远光键让远光常驻的功能需要修复。

2. 修复安全带抑制 · Fix seatbelt reminder suppression 抑制安全带提醒音/警告的功能需要修复。

3. 修复强驻车 · Fix strong parking brake 自动/单按强驻车（挂 P 挡长按驻车）的功能需要修复。

4. 增加繁体中文版 · Add Traditional Chinese (zh-TW) 在现有简体中文（zh-CN）基础上新增繁体中文界面。

5. 修复 T2 代码错误 · Fix T2 code error 「T2」相关的代码错误需要修复。

> ESP32-P4 + ESP32-C6/C5 多总线 Tesla CAN 智能控制器固件 · 中英双语
> Multi-bus Tesla CAN smart controller firmware for ESP32-P4 + ESP32-C6/C5 · Bilingual

---

## 核心功能 · Key Features

### 驾驶辅助与免重启 · Driving Assist & No-Reboot
- TLSSC 免重启增强（上电即补发，避免车机重启）· TLSSC no-reboot boost.
- Nag Killer 多种接管模式 · Multiple Nag-Killer takeover modes.
- 自动转向灯 / 连续 AP / 非高速自动变道 · Auto turn signal / Continuous AP / Off-highway auto lane change.
- 智能自动换挡（含障碍物保护）· Smart auto-shift (with obstacle protection).

### 车门、座椅与车身 · Doors, Seats & Body
- 车门快捷开启（滚轮 / 蓝牙按键联动，多重安全门控）· One-tap door open (scroll-wheel / Bluetooth button, multi-layer safety gate).
- 副驾座椅记忆（无人/有人位置、上车自动后调、物理开关让行）· Passenger seat memory.
- 自动雨刮抑制 / 开门双闪 · Auto wiper suppression / door-ajar hazard lights.
- 自动 & 单按强驻车 · Auto & single-press strong parking brake.
- 灯光与领航模式（AP 远光 / 爆闪 / 喇叭闪光 / 后雾灯领航）· Lighting & pilot modes.

### 舒适与进阶 · Comfort & Advanced
- 安全带提醒抑制 · Seatbelt reminder suppression.
- 锁车空调自动干燥 · Cabin-AC auto-dry after lock.
- 门把手开前备箱 · Door-handle frunk release.
- 自动运动模式 · Auto Sport mode.
- 礼貌脉冲喇叭（轻按短鸣、长按放行）· Polite pulse horn.

### 电池与热管理 · Battery & Thermal
- 动力电池 / 电芯 / DCDC 实时看板 · Live battery / cell / DCDC dashboard.
- 电池预热 + 热管理回路可视化 · Battery preheat + thermal-loop visualization.

### 网络与诊断 · Network & Diagnostics
- Wi-Fi 中继（AP+STA）与域名过滤 · Wi-Fi relay (AP+STA) and DNS filtering.
- C5 双频 / C6 单频无线支持 · C5 dual-band / C6 single-band wireless.
- CAN 抓包与 CSV 导出 · CAN capture & CSV export.
- 兼容 S3XY 蓝牙按键 · S3XY Bluetooth button support.

### 🆕 召唤距离（无限距离召唤）· Summon Distance (Unlimited)
- 突破原厂召唤半径限制 · Breaks through the OEM summon radius limit.
- 开关持久化，默认关闭 · Persisted toggle, off by default.
- 实时显示到目标点距离 · Real-time distance-to-target display.

> ⚠️ 请务必在空旷安全场地测试，并保持默认关闭。· Test only in an open, safe area and keep it off by default.

---

## 致谢 / Acknowledgments

本项目基于以下开源项目与开发者的贡献，特此感谢！
This project builds on the contributions of the following open-source projects and developers. Thank you!

- **P4can-universal-unlock**（上游源头 / upstream origin）— 06066060606060/P4can-universal-unlock
- **P4can-No-Reboot** — baicyber/P4can-No-Reboot
- **P4can-universal-noreboot-plus** — VictorHall6055/P4can-universal-noreboot-plus



## 本次修复 · Recent Fixes

- 🔧 **灯光爆闪稳定性**：修复偶发「几秒自动退出」，长时间连续爆闪不再中断。· Fixed occasional strobe auto-stop; long continuous strobing no longer drops.
- 🔧 **AP 强制远光**：修复按键切换失效的回归问题。· Fixed a regression where the AP forced high-beam button stopped working.
- 🎨 **界面重设计**：配色更清爽（告别死黑），菜单分类更合理。· Cleaner palette (no more pitch black) and better menu grouping.
- ✅ **代码质量**：多轮审查修复并发、门控、竞态与前端细节。· Multiple review rounds fixed concurrency, gating, races, and frontend details.

## 赞助 / Sponsor

如果本项目对你有帮助，欢迎请我喝杯咖啡 ☕，感谢支持！
If this project helps you, buy me a coffee ☕. Thank you for your support!

| 支付宝 Alipay | 微信 WeChat |
| :---: | :---: |
| <img src="sponsor/alipay.jpg" width="200"> | <img src="sponsor/wechat.jpg" width="200"> |

## 车型支持 · Supported Models

Model 3 Highland（焕新版）· Model Y Juniper（焕新版）· Model 3 / Y 旧款（含拨杆）· Model Y L

---

## 安全声明 · Safety Notice

本项目仅供学习、研究与个人车辆合法辅助功能测试。行车时请遵守交规、保持完全接管。任何改装导致的风险由使用者自行承担。
This project is for learning, research, and personal legal assisted-driving testing only. Always obey traffic laws and keep full control. Any risk from modification is the user's own responsibility.
