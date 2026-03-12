# ScreenshotBOFPlus

ScreenshotBOFPlus 是一个用于 Cobalt Strike 的 BOF（Beacon Object File），用于在不注入其他进程的情况下抓取当前桌面并回传截图数据。

相比原始版本，本项目主要特性是：
- 无需进程注入的桌面截图。
- 通过 `DESKTOPHORZRES/DESKTOPVERTRES` 处理 DPI/全局缩放，尽量获取完整桌面分辨率。
- 新增在 **SYSTEM 权限** 场景下，自动切换到当前活动交互会话桌面再截图（会话 0 下尝试定位活动用户会话并模拟该用户上下文）。

## 代码实现概览
核心逻辑在 `ScreenshotBOFPlus/main.c`：
1. 获取当前进程 Session。
2. 如果在 Session 0（常见于 SYSTEM），尝试：
   - 查找活动控制台会话 ID。
   - 使用 `WTSQueryUserToken` 获取活动用户令牌并 `ImpersonateLoggedOnUser`。
   - 切换到 `winsta0` 和输入桌面（`OpenInputDesktop` + `SetThreadDesktop`）。
3. 使用 GDI：
   - `GetDC(NULL)` 获取屏幕 DC。
   - `BitBlt` 抓取整屏到位图。
4. 使用 WIC 将位图编码为 JPEG 到内存流。
5. 通过 `BeaconOutput(CALLBACK_SCREENSHOT, ...)` 回传给 Beacon。

## Self Compilation
1. `git clone` 本仓库。
2. 用 Visual Studio 打开 `ScreenshotBOFPlus.sln`。
3. 编译 BOF 工程。

## Usage
1. 将对应的 `.cna` 脚本导入 Cobalt Strike。
2. 在 Beacon 中执行：

```text
beacon> screenshot_plus
[*] Running screenshot without injection
```

3. 成功后可在 Cobalt Strike 的截图视图中看到结果（View -> Screenshots）。

## 注意事项
- 若目标主机无活动交互用户会话（例如锁屏/无人登录），SYSTEM 场景下可能无法得到用户桌面。
- 某些受限桌面（如 Winlogon/UAC Secure Desktop）默认不可直接抓取。

## Credits
- https://github.com/CodeXTF2/ScreenshotBOF
- https://github.com/qwqdanchun/ScreenShot-BOF

## Disclaimer
usual disclaimer here, I am not responsible for any crimes against humanity you may commit or nuclear war you may cause using this piece of poorly written code.
