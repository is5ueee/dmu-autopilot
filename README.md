# DmuAutoPilot 插件源

本仓库是 **DmuAutoPilot** 的 Dalamud 自定义插件源（充当 `pluginmaster.json` 与发行版资产的托管处）。

本仓库**不存放插件源码**，只放：

- `pluginmaster.json` —— 插件索引，供卫月 / Dalamud 读取
- Release 里的 `DmuAutoPilot.zip` —— 插件本体（DLL + 清单）

## 在卫月里添加这个源

1. 游戏内按 `ESC` → **卫月设置**
2. 切到 **测试版**（Experimental）页
3. 找到 **自定义插件仓库**，粘贴下面这条 URL：

```
https://raw.githubusercontent.com/is5ueee/dmu-autopilot/main/pluginmaster.json
```

> 原 Gitee 地址（`https://gitee.com/is5ue/dmu-autopilot/raw/master/pluginmaster.json`）因仓库外链（RAW）限制已 403，请勿再使用。

4. 点右侧 **+**，再点右下角 **保存**
5. 打开 **插件安装器** → 全部插件 → 搜 `DmuAutoPilot` → 安装

## 依赖

- vnavmesh（寻路网格必须就绪）
- AEAssist4 或同类输出循环插件（本插件只管机制走位、面向/背对、强制位移与坦克 LB）

## 当前状态

首个版本尚未发布，`pluginmaster.json` 暂为空数组（`[]`）。等 GUI 冒烟与最终回归通过后，会发布第一个 Release 并填充索引。
