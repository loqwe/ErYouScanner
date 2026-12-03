# ErYouScanner

Windows 多平台游戏扫码工具，基于 [DSVVA/MHY_Scanner](https://github.com/DSVVA/MHY_Scanner) 持续开发，保留米哈游官服扫码功能，并接入库街区账号扫码。

当前发行版本：**v2.0.3**。[下载 Windows x64 ZIP](https://github.com/loqwe/ErYouScanner/releases/download/v2.0.3/ErYouScanner_v2.0.3_win64.zip) · [本版更新说明](https://github.com/loqwe/ErYouScanner/releases/tag/v2.0.3) · [历史版本](https://github.com/loqwe/ErYouScanner/releases)

遇到问题请通过 [GitHub Issues](https://github.com/loqwe/ErYouScanner/issues) 反馈。或通过qq群:339862751 反馈给作者

## 功能

- 米哈游／库街区平台切换与多账号管理；账号标签和直播平台分别记忆。
- 账号序号按当前平台从 1 连续显示；右键“重新登录”可更新原账号凭据，保留备注与默认账号设置。
- 米哈游官服账号支持扫码、短信和 Cookie 登录；保留新版 passport 与 Panda 二维码两阶段确认流程。
- 库街区添加账号仅提供短信登录：输入手机号、完成人机验证、获取验证码并登录。
- 识别鸣潮官服游戏二维码，进行扫码授权，并处理扫码过程中的短信二次验证。
- 从屏幕或支持的直播源识别二维码，可调整扫描间隔。
- 确认延迟支持 `0–60` 秒和小数；等待期间可取消，配置自动保存。
- 直播间历史自动保存；B 站支持房间号、完整链接和自动 CDN 选线。
- DXGI 屏幕捕获支持 RGBA16F 浮点纹理；遇到 `DXGI_ERROR_UNSUPPORTED` 时自动回退到 GDI。

## 开始使用

将发行 ZIP **完整解压**到可写目录，启动 `ErYouScanner.exe`。一起保留 DLL、`plugins`、`ScanModel`；不要单独复制 EXE。运行需要 [Visual C++ x64 运行时库](https://aka.ms/vs/17/release/vc_redist.x64.exe)。

选择平台，打开 **账号管理 → 添加账号**：

- 米哈游：选择扫码、短信或 Cookie 登录，Cookie 格式见 [说明](doc/Cookie.md)。仅支持官服；历史 B 服记录保留但不支持登录，B 站直播功能仍保留。
- 库街区：输入手机号，点击“获取验证码”，在内嵌窗口完成人机验证，填写收到的短信后点击“登录并添加账号”；可填写账号备注。需要 Microsoft Edge WebView2 Runtime。
- 库街区仅保留短信登录入口，隐藏网页登录、Token、Cookie 和扫码添加入口；已保存账号继续保留。发送请求后倒计时 60 秒，发送结果未知时不会自动重复请求。验证窗口可取消，最长等待 2 分钟。
- 账号失效时，先停止扫描，右键对应账号选择“重新登录”，使用原账号完成登录。软件核对平台和 UID 后更新凭据，不新增重复行；登录到其他账号时不覆盖原记录。
- 鸣潮扫码要求短信二次验证时，点击“验证并发送短信”，在弹窗完成人机验证后才会发起短信请求；再填写短信验证码并提交。人机验证取消不发送，超时不自动重发，扫码会话过期后需重新扫码。

“登录库街区账号”与“扫描鸣潮游戏码”是两个步骤。添加账号的人机验证不会跳过官方验证，也不代表库街区 App 扫码添加账号。

选中账号并设置确认延迟后，点击 **监视屏幕** 或 **监视直播间**。任务运行时再次点击可停止。程序不做启动账号自检或监视前预检，账号是否可用以实际扫码登录结果为准。游戏扫码要求短信二次验证时，按提示获取和提交验证码；此短信与添加账号时的登录短信不同。

## 配置与日志

配置固定保存在 EXE 旁的 `Config`，不受快捷方式“起始位置”影响。更新前备份现有 `Config`，发行 ZIP 不包含用户账号和配置。

Windows 账号凭据使用当前用户 DPAPI 加密保存；历史明文配置首次迁移前保留备份。加密后的凭据不能直接给另一台电脑或另一个 Windows 用户使用，迁移后需要重新登录。备份文件可能仍含原始凭据，应自行保管。

每次启动生成一份 `Config/log_YYYYMMDDHHMMSS.txt`，按本机启动时间命名；同一秒重复启动时自动加后缀。反馈时提供程序版本、出错时间、操作步骤和对应日志，发送前检查并删除个人信息，不要提交 Token、Cookie、验证码或完整二维码。

可捕获的致命异常会尽量追加 `fatal:` 日志并生成转储；系统强杀、直接 fail-fast 或进入 `main` 之前的错误可能绕过处理器。转储可能含账号内存，请勿公开上传 `.dmp`。

屏幕捕获优先使用 DXGI / D3D11；二维码识别和当前直播解码仍使用 CPU，不代表开启 GPU 推理。

## 来源与许可

项目许可见 [LICENSE](LICENSE)。复用第三方代码时保留相应许可和版权说明。

- [DSVVA/MHY_Scanner](https://github.com/DSVVA/MHY_Scanner)：原项目。
- [Rocszzz/tide-scanner](https://github.com/Rocszzz/tide-scanner)：库街区登录与鸣潮扫码流程参考。
- [KuRo_Scanner](https://github.com/Theresa-0328/KuRo_Scanner)、[HonkaiScanner](https://github.com/HonkaiScanner)。
- [BililiveRecorder](https://github.com/BililiveRecorder/BililiveRecorder)、[Snap.Hutao](https://github.com/DGP-Studio/Snap.Hutao)。
