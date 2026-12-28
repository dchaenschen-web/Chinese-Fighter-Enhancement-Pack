# Chinese Fighter Enhancement Pack (PLAAF-pl15-and-AESA-Performance-Enhancement)

WT-Offline（War Thunder Offline）中系战机增强模组，当前版本 **1.15.10**。

## ⚠️ 挂架来源与致谢（双联挂架 / SDB 挂架）

本版本的**双联挂架**和 **YL-14（SDB）小直径炸弹挂架**（含三联/六联 SDB 架、分体/双联挂架、侧卫中线双挂、J-35 外挂分叉导轨等）改编自：

- **作者**：**子成_Zicheng**
- **原 MOD**：**🇨🇳 中国空军武器增强 MOD**（`cn_air_weapons` v1.0.0，`WTO-cn_air_weapons-v1.0.0.zip`）
- **原包下载链接**：https://filebin.net/c3d0ff58ec984c5bbee147

原包资源与具体改动见包内 `RACK-CREDITS.txt`。原包未明确说明这些挂架的再发布授权，公开分发前请向原作者确认。

## 下载

到 [Releases](../../releases) 页面下载最新 `PLAAF-1.15.10-*.zip` 及对应 `.sha256` 文件。

## 安装

1. 解压压缩包，得到 `PLAAF-pl15-and-AESA-Performance-Enhancement` 文件夹。
2. 放到 WT-Offline 启动器的 mods 目录：
   `%APPDATA%\WTOffline Launcher\mods\`
   最终路径应为 `%APPDATA%\WTOffline Launcher\mods\PLAAF-pl15-and-AESA-Performance-Enhancement\`。
3. 启动 WT-Offline，在启动器/游戏内启用该模组。

## 适配版本

- WT-Offline 2.61.0.37 到 .69 / 2.63.0.11 到 .32（实测 2.61.0.58、2.63.0.32）
- `mod.jsonc` 声明 `game_versions: ["2.61.0.*", "2.63.0.*"]`

## 1.15.10 更新内容

- **云雷系列**：云雷-V501 调整为 500 kg（侵彻装药 90 kg DHL-1）、云雷-14 调整为 100 kg；新增云雷-V501 杀爆型（DHL-1 200 kg）、云雷-V501 末敏型（30 枚子弹药、散布 32 m、破甲 600 mm、单枚后效 600）、云雷-14 杀爆型（DHL-1 40 kg）；全部统一 DHL-1 钝黑铝装药；云雷系列电视/FPV 云台俯仰与水平限位从 ±60° 扩大到 ±75°。
- **AKD-100**：末端改为**红外 + 主动雷达双导引头**（发射参数不变：`uncageBeforeLaunch=no`、`lockAfterLaunch=yes`、`reacquireTarget=no`、`lockDistance=45 km`）；红外视场/锁角放大到 FOV 15°、锁定角 50°、框架角 69°、速率 30、门宽 0.5；新增主动雷达头（X 波段、60/80 km、锁定角 60°/框架 78°、速率 45、功率 2500）；末端机动加强（50 g 过载指令、PN5、60° 舵偏、60 g 过载上限）。
- **YJ-100 / YJ-101 / YJ-21E/S**：弹道改为 CM-400 式高抛-俯冲；100 系（AKD-100/YJ-100/YJ-101）阻力改为 `dragCx=0.002`、`CxK=0.15`；二级点火恢复为实测有效的命中前触发（`startTimeMin` + `timeToHitMin=3` + `velocityMin=300` + `targetClosureRateMin=150`）；末端机动加强（50 g 过载、PN5、50 g 过载上限、30° 舵偏）；YJ-100 与 YJ-21E/S 导引头加强（雷达 60/80 km、锁定角 60°/78°、红外 150 km 等），**YJ-101 反辐射导引头保持不变并新增近炸引信（半径 15 m、仅对单位触发、2 s 超时）**；YJ-21E/S 在 J-16 / J-10C 的挂载位置前移 0.6 m。
- **J-35 挂载修正**：AKD-100、YJ-100、YJ-101、云雷-V501（含杀爆/末敏）与云雷-14（含杀爆）在 J-35 的外挂挂载整体前移 0.7 m，避免襟翼最大偏转时与翼面穿模。
- **雷达与隐身**：F-35 的 TWS Full / SRC Full 从 180° 收窄到 90°，F-35/J-35 的 `fastTws` 分别收窄到 90°/100°，其余飞机雷达已排查无同类过宽问题；保留既有 RCS、EOTS 30 km、SRC IR 与短程防空雷达距离调整。
- **挂载**：J-35 新增 4/7 号槽“PL-15 折叠翼 ×2 + PL-10 ×1”预设与 4/5、7/6 槽双向互斥；保留 J-11B 8 号槽 PL-17 与 J-15 腹中线 PL-17 修正。
- **其他**：`mod.jsonc` 兼容版本扩展为 `2.61.0.*` / `2.63.0.*`；J-35 涡扇-21 矢量喷口、垂尾减速联动与机身/外挂 RCS、飞行性能调整保留。

### 1.15.9 主要变化（保留）

- J-35 内置弹舱 6 枚折叠翼霹雳-15 与 4/7 号槽复合挂载、双挂架互斥；10 款战机霹雳-15/17 挂载扩展与挂架修复。
- 新增 YJ-21E/S、AKD-100、YJ-100、YJ-101、云雷-V501、云雷-14；多轮弹道、动力与制导调优。
- 多型 AESA 雷达与发动机/飞行性能调整；J-35/F-35 隐身与 EOTS/SRC IR 调整。

## 验证

- `patches 57/57 ok`、`ALL PACKS OK true`
- 压缩包 SHA-256 见同名 `.sha256` 文件。
