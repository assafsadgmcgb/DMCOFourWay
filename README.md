# DMCO 四向闪避

适用于 **Skyrim Special Edition 1.5.97** 的 Dodge MCO-DXP 扩展。使用原来的闪避键，按移动输入选择前、后、左、右四个方向，也可以在一次闪避途中主动换向接闪。

[下载 1.4.1（MO2 安装包）](https://github.com/assafsadgmcgb/DMCOFourWay/releases/tag/v1.4.1)

## 演示视频

https://github.com/user-attachments/assets/6b3fbaea-ad6a-4901-be8e-0bd6dcb53bcc

## 功能

- **四向闪避**。读取 Skyrim 当前绑定的移动键或手柄左摇杆。斜向输入取幅度较大的轴，两轴等幅时优先前后。默认键位下，`W+D` 前闪，`S+A` 后闪。无方向输入时默认后闪。
- **换向接闪**。闪避途中按住方向并再次按下原闪避键，可借助 Total Attack Cancel 提前接入下一次闪避。只切换方向会继续播放当前动作。
- **TDM 锁定适配**。第三人称锁定目标时，按相对目标的输入方向选择最接近的四向动作。无方向输入时优先远离目标。
- 沿用 DMCO 的动作、热键、体力和无敌帧逻辑。已能正常工作的 DMCO 行为无需为本扩展重新生成。

## 前置与版本

| 前置 | 版本或要求 |
| --- | --- |
| Skyrim Special Edition | **1.5.97**。此版 DLL 针对该运行时构建。 |
| [Skyrim Script Extender](https://skse.silverlock.org/) | **2.0.20**，对应 1.5.97。 |
| [Address Library for SKSE Plugins](https://www.nexusmods.com/skyrimspecialedition/mods/32444) | 选择支持 1.5.97 的 Special Edition 文件。 |
| [Dodge MCO-DXP](https://www.nexusmods.com/skyrimspecialedition/mods/175129) | **2.1.21**。先按原模组说明安装并确认闪避正常。 |
| [DMCO Plugin Fixes and Improvements](https://www.nexusmods.com/skyrimspecialedition/mods/181083) | **v1**。使用与 1.5.97 匹配的 `DodgeFramework.dll`。 |
| [Total Attack Cancel for DMCO v2](https://www.nexusmods.com/skyrimspecialedition/mods/168121) | 使用适配 DMCO 2.1.21 的版本，提供提前接闪所用的行为文件。 |
| [Payload Interpreter](https://www.nexusmods.com/skyrimspecialedition/mods/65089) | 使用兼容 1.5.97 的版本，供动画事件使用。 |
| [True Directional Movement](https://www.nexusmods.com/skyrimspecialedition/mods/51614) | **2.2.7**，用于万向移动与目标锁定方向适配。 |

## MO2 安装与检查

1. 从 Releases 下载 `DMCOFourWay-1.4.1-Skyrim-1.5.97.zip`，在 MO2 中从压缩文件安装并启用。升级时替换旧版 DMCOFourWay。
2. 在 MO2 的文件冲突中确认 `SKSE/Plugins/DodgeFramework.dll` 由 **DMCO Plugin Fixes** 提供，`meshes/actors/character/behaviors/DMCO_Dodge.hkx` 由 **Total Attack Cancel** 提供。
3. 从 MO2 启动 SKSE，使用现有的 DMCO 闪避键。停用 DMCOFourWay 即可卸载扩展。

日志位于 `文档/My Games/Skyrim Special Edition/SKSE/DMCOFourWay.log`。看到 `1.4.1: active; 4 directions` 表示插件已激活。若出现 `unsupported`，先核对 MO2 中实际生效的 `DodgeFramework.dll`。

1.4.1 已在游戏内验证键盘四向、居中后闪和前闪转左闪。真实手柄和 TDM 实际锁定仍待游戏内验证，相关方向逻辑已通过离线检查。
