# outfit_modify

基于 Cabbird 的 AppearanceTools（外观与角色试用）v1.5.1 独立出来的第三方插件，拥有独立 ID `outfit.modify`，可在官方 Cabbird 宿主上加载。

- 功能：自选衣柜、角色皮肤、奇波皮肤、宿舍外观、本地角色试用及属性设置
- 原插件 ID：`cabbird.appearance-tools`（官方 1.6 起拒绝加载），此处已改为 `outfit.modify`
- 原作者：Cabbird / CarolBicsi / DayDreamerDD
- 许可：AGPL-3.0-only（见 LICENSE）

## 本地构建

需要 Windows x64、Visual Studio 2022 C++ 工具链、CMake 3.22+ 和 PowerShell 7。

```powershell
# 下载 Cabbird v1.8.0 的 SDK 和工具
New-Item -ItemType Directory -Force .temp/dependencies | Out-Null
gh release download v1.8.0 --repo CabbirdAP/Cabbird `
  --pattern Cabbird-1.8.0-sdk.zip --pattern Cabbird-1.8.0-tools.zip --dir .temp/dependencies
Expand-Archive .temp/dependencies/Cabbird-1.8.0-sdk.zip .temp/dependencies/sdk
Expand-Archive .temp/dependencies/Cabbird-1.8.0-tools.zip .temp/dependencies/tools

# 配置、构建、打包（打包脚本会自动生成 dist/pluginmaster.json）
cmake --preset windows-vs2022 "-DCabbirdSDK_DIR=$PWD/.temp/dependencies/sdk/lib/cmake/CabbirdSDK"
cmake --build --preset windows-relwithdebinfo --target outfit_modify
./tools/package.ps1 -Repository sAmyAox/outfit_modify
```

本地也可用任意 `CabbirdSDK_DIR` 指向已安装的 Cabbird SDK。首次配置会通过 FetchContent 拉取 nlohmann/json 3.11.3；离线环境可加 `-DFETCHCONTENT_SOURCE_DIR_NLOHMANN_JSON=<已下载的 json 源码目录>`。

产物在 `dist/`：`outfit.modify-<版本>.zip` 与 `pluginmaster.json`。手动安装时把 ZIP 解压到运行包的 `Cabbird\plugins\outfit_modify\`，再在插件管理器里加载。

## 发布到 GitHub 并生成库链

1. 在 GitHub 新建仓库（公开或私有均可，库链需可被本机访问），把本目录全部内容推到 `main`。
2. 确认 `plugins/outfit_modify/manifest.json` 的 `version`（当前 `1.1.1`），推送同名标签：
   ```powershell
   git tag v1.1.1
   git push origin v1.1.1
   ```
3. 仓库内的 GitHub Actions（`.github/workflows/plugin.yml`）会在标签推送后自动：
   - 下载 Cabbird SDK/Tools 并校验本地化
   - 编译 `outfit_modify` 插件
   - 用官方 `cabbird-plugin validate` 验证并打包 ZIP
   - 发布 GitHub Release，包含 `outfit.modify-<版本>.zip` 和 `pluginmaster.json`
4. 回到 Cabbird 启动器的 **插件 → 第三方插件**，添加库链（HTTPS 直链，返回 JSON 数组）：
   ```
   https://github.com/sAmyAox/outfit_modify/releases/latest/download/pluginmaster.json
   ```
   启用并刷新目录后即可安装/更新 `outfit_modify`。

注意：
- 库链不能填 GitHub 仓库首页；标签名必须是 `v<manifest.version>`。
- `tools/package.ps1` 会根据 GitHub 仓库自动写入下载地址。
- 宿主的手动映射要求插件使用动态 CRT（/MD），本工程不要设置 `CMAKE_MSVC_RUNTIME_LIBRARY` 为静态 CRT。
- 换用其他版本 SDK 时同时调整 `.github/workflows/plugin.yml` 的 `CABBIRD_SDK_TAG` 和 README 的构建命令。
- 本插件在官方宿主上不受 `cabbird.appearance-tools` 的拒绝策略影响，因为插件 ID 已更换；请保持 ID 与 DLL 描述符一致（已由 manifest 生成）。
