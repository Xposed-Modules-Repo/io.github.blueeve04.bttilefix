# BT 磁贴修复（BtTileFix）

## 简介

HyperOS 3/4 系统界面组件（`miui.systemui.plugin`）的二级详情面板里，`DetailPanelTilesDelegate.createTiles()` 会硬编码创建一张 `"bt"` 小磁贴，导致面板展开动画异常。本模块用**静态类替换**的方式把该小磁贴的 spec 改为 `"hotspot"`，`createTiles` / `createTile` 没有任何运行时 hook，动画恢复正常。

## 原理

模块内置只含修改后 `DetailPanelTilesDelegate` 的 `patch.dex`，在系统界面创建插件 ClassLoader 时注入到 `DexPathList` 最前面，让插件直接加载修改后的字节码。

## 适用环境

- HyperOS 3/4，系统界面组件 18.3.x
- 移动数据样式（`supportMobileTilesStyle() == true`）的设备
- LSPosed 2.x（libxposed API 101）

## 使用

1. 安装 APK
2. 在 LSPosed 中启用「BT 磁贴修复」（作用域已静态声明：`com.android.systemui` / `miui.systemui.plugin`）
3. 重启系统界面（或重启手机）

## 版本

- 2.0.5（versionCode 12）：开启 R8 混淆 + 资源压缩，APK 从 23.7MB 降到约 2.1MB；移除未使用的 miuix-icons。
- 2.0.4（versionCode 11）：增加致谢（Mari0us / 酷安贴文）与“隐藏桌面图标”开关。
- 2.0.3（versionCode 10）：界面增加作者信息（BlueEve + GitHub 主页 + 头像）；图标调整（蓝牙缩小、右下角笔形标记）。
- 2.0.2（versionCode 9）：包名改为 `io.github.blueeve04.bttilefix`；静态类替换；修复 ART 拒绝加载可写 dex 的问题。
- 2.0.1（versionCode 8）：静态类替换首次可用版本。
- 
## 作者

<table>
  <tr>
    <td width="80" valign="middle">
      <img src="https://github.com/BlueEve04.png" width="80" height="80" alt="BlueEve" />
    </td>
    <td valign="middle">
      <strong>BlueEve</strong><br/>
      <a href="https://github.com/BlueEve04">https://github.com/BlueEve04</a>
    </td>
  </tr>
</table>

## 致谢

<table>
  <tr>
    <td width="80" valign="middle">
      <img src="https://github.com/BlueEve04/fix-miui-bt-bigtiles/raw/main/Mari0us.jpg" width="80" height="80" alt="Mari0us" />
    </td>
    <td valign="middle">
      感谢 <strong>Mari0us</strong> 的反馈与建议：<br/>
      <a href="https://www.coolapk.com/feed/68806312?s=OTAyYTQwMWIxYTI1MDJlZzZiMGFiN2Vlega1661">https://www.coolapk.com/feed/68806312</a>
    </td>
  </tr>
</table>

**BlueEve** · <https://github.com/BlueEve04>

## 源码

https://github.com/BlueEve04/fix-miui-bt-bigtiles
