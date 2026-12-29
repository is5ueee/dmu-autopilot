# DmuAutoPilot 插件源

本仓库是 **DmuAutoPilot** 的 Dalamud 自定义插件源（充当 `pluginmaster.json` 与发行版资产的托管处）。

本仓库**不存放插件源码**，只放：

- `pluginmaster.json` —— 插件索引，供卫月 / Dalamud 读取
- `triggers/V7a_AutoPilot.xml` —— Triggernometry 触发器（异闻商客奇谭 4 人自动处理，45 条）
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

当前版本清单应为 `version: 0.6.0`、`triggerCount: 45`、`sha256` 以 `3326d5c8` 开头。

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

首个版本尚未发布，`pluginmaster.json` 暂为空数组（`[]`）。等 GUI 冒烟与最终回归通过后，会发布第一个 Release 并填充索引。
