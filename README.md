# DmuAutoPilot 插件源

本仓库是 **DmuAutoPilot** 的 Dalamud 自定义插件源（充当 `pluginmaster.json` 与发行版资产的托管处）。

本仓库**不存放插件源码**，只放：

- `pluginmaster.json` —— 插件索引，供卫月 / Dalamud 读取
- `triggers/V7a_AutoPilot.xml` —— Triggernometry 触发器（异闻商客奇谭 4 人自动处理，52 条）
- `triggers/version.json` —— 触发器版本清单（版本号、SHA256、条数）
- Release 里的 `DmuAutoPilot.zip` —— 插件本体（DLL + 清单）

## 地址一览（三个文件都从这里取）

| 用途 | 主用（GitHub Pages） | 回退（jsDelivr） | 最后（raw） |
| --- | --- | --- | --- |
| 插件索引 | `https://is5ueee.github.io/dmu-autopilot/pluginmaster.json` | `https://cdn.jsdelivr.net/gh/is5ueee/dmu-autopilot@main/pluginmaster.json` | `https://raw.githubusercontent.com/is5ueee/dmu-autopilot/main/pluginmaster.json` |
| 触发器 XML | `https://is5ueee.github.io/dmu-autopilot/triggers/V7a_AutoPilot.xml` | `https://cdn.jsdelivr.net/gh/is5ueee/dmu-autopilot@main/triggers/V7a_AutoPilot.xml` | `https://raw.githubusercontent.com/is5ueee/dmu-autopilot/main/triggers/V7a_AutoPilot.xml` |
| 版本清单 | `https://is5ueee.github.io/dmu-autopilot/triggers/version.json` | `https://cdn.jsdelivr.net/gh/is5ueee/dmu-autopilot@main/triggers/version.json` | `https://raw.githubusercontent.com/is5ueee/dmu-autopilot/main/triggers/version.json` |

> 优先用 Pages（本机实测最稳）；Pages 打不开再换 jsDelivr；jsDelivr 也不通才用 raw（raw 在部分网络下会间歇超时，单个文件建议重试一次）。
> 原 Gitee 地址（`https://gitee.com/is5ue/dmu-autopilot/raw/master/pluginmaster.json`）因仓库外链（RAW）限制已 403，请勿再使用。

## 一、在卫月里添加插件源

1. 游戏内按 `ESC` → **卫月设置**
2. 切到 **测试版**（Experimental）页
3. 找到 **自定义插件仓库**，粘贴主用地址：

```
https://is5ueee.github.io/dmu-autopilot/pluginmaster.json
```

4. 点右侧 **+**，再点右下角 **保存**
5. 打开 **插件安装器** → 全部插件 → 搜 `DmuAutoPilot` → 安装

## 二、在 Triggernometry 里添加远程触发器

1. 打开 Triggernometry 配置窗口 → **设置（Settings）**
2. 切到 **远程触发器（Remote triggers）** 页
3. 点 **添加（Add）**，填两项：
   - 名称：`DmuAutoPilot V7a`
   - 地址（主用）：

```
https://is5ueee.github.io/dmu-autopilot/triggers/V7a_AutoPilot.xml
```

4. 确定后回到 **触发器（Triggers）** 页，应能看到远程文件夹 `异闻商客奇谭 4 人自动处理（V7a-Auto v0.6.0 …）`，确认它是启用状态
5. 想核对是否同一版，比对版本清单里的 `sha256` 与 `triggerCount`：

```
https://is5ueee.github.io/dmu-autopilot/triggers/version.json
```

当前版本清单应为 `version: 0.6.97`、`triggerCount: 52`、`sha256` 以 `ef5c7ac0` 开头。

## 三、重要：先禁用本地 V7a，避免双触发

远程源与本地同一份 V7a 同时启用时，两个文件夹会各触发一次，导致 `/dmuauto on|off|move|v7a …` 指令重复下发、插件状态互相覆盖。

添加远程源之后，**先把本地的 V7a 文件夹禁用**：

1. Triggernometry → **触发器（Triggers）** 页
2. 在左侧目录树里找到本地的 `异闻商客奇谭 4 人自动处理（V7a-Auto …）` 文件夹
3. 右键 → **禁用（Disable）**（保留文件夹以便回退，不要删除）
4. 只保留远程那一份处于启用状态

回退方法：禁用远程源、重新启用本地文件夹即可。

## 依赖

- vnavmesh（寻路网格必须就绪）
- AEAssist4 或同类输出循环插件（本插件只管机制走位、面向/背对、强制位移与坦克 LB）

## 当前状态

已发布 **0.6.97 正式版**（实机两局 0 失误，用户确认达标发布；trace `version=0.6.97`，R1 20:11:08 / R2 20:16:42 自然结束）。

| 项目 | 值 |
| --- | --- |
| 插件版本 | `0.6.97`（`DmuAutoPilot.dll`，436,224 B，SHA256 `BCFC8F0C912DD277D19282B0FF82FD71D9920DE1D8019213EC83D27AE2576AA3`） |
| 插件包 | [DmuAutoPilot-0.6.97.zip](https://github.com/is5ueee/dmu-autopilot/releases/download/0.6.97/DmuAutoPilot-0.6.97.zip)，168,279 B，SHA256 `7F5E87C6AC0357DAE5A2E7A7C98BF99DFF38CCFA69C24D1F1AA875E7A57A4A15` |
| 触发器 | `V7a_AutoPilot.xml` 52 条，31,174 B，SHA256 `ef5c7ac0dcf6fbe0fd18e3223e7400e612a8721835e676a35a24708ae1a7d9a4` |
| 配套仿生石 | sim 0.75 `Simulant.dll`，6,422,528 B，SHA256 `08B6ED696A84F9B8994045AAF02DB84D6007EAD604FCDC3EDF41376459E8FF14` |
| 一键部署包 | [DmuAutoPilot_0.6.97_sim0.75_XML52.zip](https://github.com/is5ueee/dmu-autopilot/releases/download/0.6.97/DmuAutoPilot_0.6.97_sim0.75_XML52.zip)，2,610,274 B，SHA256 `5A0FA65D4D22C7583288DB4CC1EB84764BE81D1181623FA6F71627E618E924C4` |

### 0.6.97 相对 0.6.59 的变化

- 触发器 49 → **52 条**，新增 `V7A_PILLARWAVE`（火柱逐波格）、`V7A_GEMJUDGE`（辉石判定几何）、`V7A_CURSEGRID`（火灵诅咒组安全格）；原有 49 条逐字未改。
- 插件 0.6.59 → 0.6.97 配套上述三条机制；仿生石 sim 0.60 → 0.75。

### 已知 P1（不阻塞发布）

1. **role 预判目标偏差**：按 role 预判的落点会在 **344ms 后纠偏**，首帧站位可能先偏一次再拉回。
2. **火灵诅咒 debuff 缺 T 属性**：属 **sim 回放包数据缺口**，实机 debuff 数据正常。
3. **辉石 band inside=1 路径未覆盖**：该分支尚无样本，属未验证而非已知失败。

### 校验方式

```powershell
Get-FileHash .\DmuAutoPilot-0.6.97.zip -Algorithm SHA256
Get-FileHash .\triggers\V7a_AutoPilot.xml -Algorithm SHA256
Get-FileHash .\sim\Simulant.dll -Algorithm SHA256
```

一键部署包内附 `SHA256SUMS.txt` 与 `安装说明.txt`。

### 读日志时的两点说明

1. **`verdict summary` 里的 `samples` 不是 sim 的采样数**：它是插件自己的进块计数（插件内部累加的判块次数），与仿生石 sim 日志里的 `208` 等数字不同源，两者不能互相校验、也不该拿来对账。
2. **`session start` 的 `id=<tag>-N` 里的 `N` 不严格递增**：该序号只用于同一会话内标识不同个体，计数器在某些重入/分支路径下可能回退或跳号，看到 `-3` 出现在 `-5` 之后属正常现象，不要当成丢数据。

