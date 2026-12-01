# RoundedShortcut 1.2.0

Windows 快捷方式批量圆角工具，纯本地运行，处理前自动备份。

## 效果示例

<img width="112" height="112" alt="屏幕截图 2026-11-27 230030" src="https://github.com/user-attachments/assets/0bbe24e1-b921-416b-b003-d6b8df6b9aec" />
<img width="112" height="112" alt="屏幕截图 2026-12-01 144125" src="https://github.com/user-attachments/assets/fd96a5b0-f711-4427-aaa5-727a937092af" />

## 本次更新

<img width="1493" height="1022" alt="screenshot" src="https://github.com/user-attachments/assets/8228f1c6-5534-4c34-bffe-2f73f9f29a88" />


### 透明图标背景

- 自动识别只有透明底和前景图案的图标。
- 可为透明图标添加纯色背景，再应用圆角。
- 背景颜色支持预设色和自定义颜色。
- 图标在背景中的尺寸支持 30%–100% 调节。
- 背景设置只作用于透明图标，普通方形图标保持原流程。

### 管理员权限交接修复

- 修复点击“以管理员身份重新打开”后误报“已在运行”的问题。
- 提权后的新实例不再被旧实例的互斥锁挡住。
- 提权重开时沿用原数据目录，备份和图标不会落到其他用户目录。

## 下载

- `RoundedShortcut-1.2.0-win.zip`：便携版程序、说明和许可证。
- `RoundedShortcut-1.2.0-source.zip`：完整源码和构建脚本。

## 系统要求

- Windows 10 / Windows 11
- .NET Framework 4.8 或更高版本（Windows 11 已自带）

## 使用

解压 `RoundedShortcut-1.2.0-win.zip`，运行 `RoundedShortcut.exe`，选择快捷方式所在文件夹并扫描。详细说明见包内 `README.md`。

## 说明

- 仅支持 `.lnk` 快捷方式，不支持 `.url`。
- 普通用户目录通常不需要管理员权限；公共桌面或受保护位置会提示提权。
- 本程序未签名，Windows SmartScreen 可能显示“未知发布者”。
- 备份位置：`%LOCALAPPDATA%\RoundedShortcutIcons\Backups`。

## 许可证

MIT License。
