# Cloudn 开发指南

## 修改位置

- 网盘解析与转存、视频解析、下载引擎、GitHub 和种子处理分别位于 `CloudnKit/Sources/CloudnKit/` 下的 `Share`、`Video`、`Download`、`GitHub` 和 `Torrent`。通用网络与加密工具在 `Support`。保持核心包可在 Linux 上编译，Apple 平台专属代码放在应用层或使用条件编译。
- SwiftUI 页面在 `Cloudn/Views`，全局状态在 `Cloudn/App`，应用服务在 `Cloudn/Services`。修改分享入口或实时活动的数据结构时，同时检查 `CloudnShare` 或 `CloudnWidget` 的读写端。
- Xcode 工程使用同步文件夹。新增源码通常只需放入对应目录，变更目标归属或构建设置时再检查工程配置。

## 验证改动

从仓库根目录运行以下命令。修改核心逻辑时，在 `CloudnKit/Tests/CloudnKitTests` 补充对应的回归用例。优先用本地测试服务器复现网络问题，避免在测试、日志或提交中暴露真实 Cookie、令牌和私有链接。

### 核心包（Linux 或 macOS，Bash）

```bash
(
  cd CloudnKit || exit 1
  python3 Tests/Server/test_server.py 8765 &
  server_pid=$!
  trap 'kill "$server_pid" 2>/dev/null || true' EXIT
  sleep 1
  kill -0 "$server_pid" || exit 1
  CLOUDN_TEST_SERVER=http://127.0.0.1:8765 swift test
)
```

### 应用与扩展（macOS，Xcode）

```bash
xcodebuild -project Cloudn.xcodeproj -scheme Cloudn -configuration Debug \
  -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

涉及界面交互时，在模拟器或真机上复现改动路径。构建成功只能确认编译通过。缺少工具链时，说明已完成的检查和未验证的行为。CI 命令以 `.github/workflows/ci.yml` 为准。
