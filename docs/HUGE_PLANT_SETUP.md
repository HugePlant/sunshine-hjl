# 本机专用构建（HugePlant / hjl-msi）

这个仓库是 `AlkaidLab/foundation-sunshine` 的个人构建副本，只为一台机器服务。

## 目标机器

| 项目 | 值 |
| --- | --- |
| CPU | AMD Ryzen 7 9700X（8C/16T，Zen 5） |
| 主板 | MSI MPG B850 EDGE TI WIFI |
| 内存 | 32 GB |
| 显卡 | AMD Radeon RX 7700 XT 12 GB（RDNA3，支持 AV1 编码）+ 核显 |
| 系统 | Windows 11 26H2（build 26300） |
| 主屏 | 5120×2160（5K2X），逻辑分辨率 3413×1440（150% 缩放） |
| 角色 | 只做串流主机（服务端），完全无头运行 |

## 相对上游的改动

只动了一个文件：`src/config.cpp`。

1. `vdd_keep_enabled` 默认 `false → true`
   - 串流结束后保留 Zako 虚拟显示器，无头机器不会因为显示器消失而回到「无显示」状态。
2. `vdd_headless_create_enabled` 默认 `false → true`
   - 串流结束且系统没有任何显示器时，自动创建 Zako 虚拟屏。这是「完全无头」的关键开关。
3. `vdd_reuse` 默认 `false → true`
   - 所有客户端共用一个 `shared_vdd`，避免多个客户端各建一块屏。
4. `supported resolutions` 增加 `5120x2160`
   - 让客户端可以直接请求这块 5K2X 面板的原生分辨率（像素精确，不做缩放）。

编码器保持默认的自动探测：`nvenc → vulkan → quicksync → amdvce → software`。本机没有 NVIDIA/Intel，探测会落到 `amdvce`（原生 AMF 实现，`src/amf/amf_d3d11.cpp`）。AV1 的 `av1_mode` 保持 `0`（按编码器能力自动声明），RX 7700 XT 的 AMF 支持 AV1 时会自动对客户端声明。

## 构建

GitHub Actions 负责构建（本机没有 Visual Studio，且上游只支持 MSYS2 UCRT64 + Clang，不支持 MSVC）：

- 工作流：`.github/workflows/main.yml`
- 触发：push 到 `master`、每日定时、手动 `workflow_dispatch`
- Windows 作业在 `windows-latest` 上用 MSYS2/Clang 编译，Inno Setup 打包
- 产物通过 `actions/upload-artifact` 上传；只有仓库变量 `AUTO_PRERELEASE=true` 时才会自动发预发布 Release

## 仓库设置要求

`LizardByte/setup-release-action` 要求仓库的合并策略**只开 squash**：

- `allow_squash_merge = true`
- `allow_merge_commit = false`
- `allow_rebase_merge = false`

设置改动后必须等**新的 commit** 再触发工作流，不能直接 re-run 旧的失败任务。

## 回退到上游默认行为

把 `src/config.cpp` 里上面三行的值改回 `false`，并删掉 `5120x2160` 那一行即可。
