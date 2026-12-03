# Airoha-Firmware

Airoha-Firmware 是一个面向络达（Airoha）方案 TWS 真无线耳机及头戴式耳机的固件归档库与 Python 工具集。项目按芯片型号归档经过校验的固件文件，支持自动拉取 FOTA 固件、计算与比对 SHA-256 校验和，并通过 GitHub Actions 定期同步上游固件更新。

## 功能特性

- **固件自动下载与本地复用**：支持多版本固件下载；若目标版本已存在于 `firmware/fota/` 本地归档中，将直接复制到 `downloads/` 目录，避免重复下载。
- **自动校验与完整性验证**：自动计算下载文件的 SHA-256 校验和，并与已验证的可用固件基准（`data/checksums.json` 及各版本目录下的 `checksums.txt`）进行比对。
- **文件系统镜像支持**：遍历服务端发现的每个固件版本时，自动检测并按需下载文件系统镜像，同时兼容 `FileSystemPackage.bin` 和 `FileSystemImage.bin` 两种命名格式（例如 `S30_cc pro_AB1562A_V130.6.30.191_FileSystemImage.bin`）。
- **多形态固件包兼容**：支持带 `platform` 字段的平台机型（如 AB157x 平台），此类机型采用单个合并包 `<version>_fota.bin` 及 `fota` 校验字段，而非拆分的 `left`、`right` 与 `filesystem`。
- **更新日志自动抓取**：自动从 `<codename>/<chipset>/update_info` 获取更新日志，在各备份版本目录中保存为 `changelogs.txt`；再次请求对应构建版本时会自动刷新并展示可用日志。
- **FOTA 元数据本地缓存与镜像**：在 `data/fota-cache/` 中保存 `fota` 和 `update_info` 原始元数据；内容变更时自动更新，官方服务器不可达时自动回退使用本地缓存。该目录结构可直接作为 Web 根目录用于自建镜像服务。
- **新版本自动发现与归档**：默认开启自动发现；当服务端发布未记录的新版本时，自动下载备份并更新 `data/checksums.json`（支持通过 `--sync-all` 实现无人值守全量同步）。
- **预置离线固件库与友好终端界面**：内置按芯片型号分类的 `firmware/fota/` 预下载固件与非 FOTA 第三方固件归档 `firmware/other-vendors/`，并提供带色彩提示与进度条的控制台交互体验。

## 演示

![Demo](static/Demo.gif)

## 环境要求与安装

### 环境要求

- Python 3.x
- 依赖库（见 `requirements.txt`）：
  - `requests`
  - `tqdm`
  - `colorama`

### 安装步骤

1. 克隆本仓库：
   ```bash
   git clone https://github.com/3899/Airoha-Firmware.git
   ```
2. 进入项目目录：
   ```bash
   cd Airoha-Firmware
   ```
3. 安装依赖库：
   ```bash
   pip install -r requirements.txt
   ```

## 使用指南

### 运行脚本与命令行参数

运行主程序启动交互式下载：

```bash
python airoha_fw.py
```

常用命令行选项：

| 参数 | 说明 |
| :--- | :--- |
| `--discover` | 显式开启新版本自动备份与 `data/checksums.json` 更新（默认开启） |
| `--no-discover` / `-n` | 跳过自动备份新发现版本及校验文件更新 |
| `--sync-all` | 非交互式检查所有受支持机型并同步上游新发布的固件版本（由 `.github/workflows/sync-firmware.yml` 每周定时调用） |

### 交互式操作流程

1. **选择耳机型号**：脚本按 **AirPods**、**AirPods Pro**、**AirPods Max** 和 **Miscellaneous**（杂项）分组展示支持列表；未定义 `name` 的杂项条目将直接显示其代号（codename）与芯片型号（chipset）。
2. **获取版本与元数据**：脚本会从以下地址查询可用固件版本与更新日志：
   - TWS 固件列表：`http://twsfota.198509.xyz/tws_fota_bin/<codename>/<chipset>/fota`
   - TWS 更新日志：`http://twsfota.198509.xyz/tws_fota_bin/<codename>/<chipset>/update_info`
   - 头戴式耳机（headset）机型将路径中的 `tws_fota_bin` 替换为 `headset_fota_bin`
   - 带 `platform` 字段的平台机型会在路径中包含平台名：`http://twsfota.198509.xyz/tws_fota_bin/<platform>/<codename>/<chipset>/...`
   - 两个原始元数据文件都会保存在 `data/fota-cache/` 下，并在服务器无法访问时自动启用本地缓存；未记录在 `data/checksums.json` 中的版本会自动下载到 `firmware/fota/`、生成校验和并写入 `changelogs.txt`。
3. **输入目标版本号**：输入完整固件版本号（例如 `V310.6.505.153`），或直接按 `Enter` 列出 FOTA 服务端返回的全部版本。同时也支持仅输入末尾构建号（如 `153`）或 FOTA 源版本字符串；对于已从 FOTA 列表下架的旧版本，也可手动输入完整版本号或构建号，脚本同样会按标准流程归档并写入 `data/checksums.json`。
4. **下载与校验输出**：脚本会将左/右耳固件包（或平台机型的单个 `fota` 固件包）下载或复制到 `downloads/<version>/` 目录，并在终端输出 SHA-256 校验结果。

## 固件归档与校验说明

### 归档目录说明

- `firmware/fota/`：存放已预下载的受支持 FOTA 机型 `.bin` 固件文件、对应校验文件（`checksums.txt`）及更新日志（`changelogs.txt`）。
- `firmware/other-vendors/`：存放非 FOTA 第三方厂商（如非 Tiger 方案的 ACL、HR 等）的离线 `.bin` 固件归档及 `checksums.txt`。

### 手动校验固件步骤

每个归档版本目录内均附带包含预期 SHA-256 哈希值的 `checksums.txt`，刷机前建议再次核对文件完整性：

1. 打开任意 SHA-256 校验工具，例如在线工具 [SHA256 Checksum](https://emn178.github.io/online-tools/sha256_checksum.html)，或使用系统命令（macOS 下使用 `shasum -a 256`，Linux 下使用 `sha256sum`，Windows 下可使用 `Get-FileHash` 或 `certutil -hashfile <文件> SHA256`）。
2. 对下载的 `.bin` 固件文件计算 SHA-256 哈希值。
3. 打开对应版本目录中的 `checksums.txt` 文件并复制预期哈希值。
4. 比对计算结果与 `checksums.txt` 中的记录是否完全一致；一致则说明固件文件完整可用。

## 目录结构

```text
Airoha-Firmware/
├── .github/
│   └── workflows/
│       └── sync-firmware.yml    # 每周一自动运行 --sync-all 同步上游固件并提交更新
├── data/
│   ├── checksums.json           # 按机型代号（如 S523_cc pro）和版本号记录的 SHA-256 校验基准
│   └── fota-cache/              # 与服务端路径一致的 fota / update_info 原始元数据镜像
├── firmware/
│   ├── fota/                    # FOTA 固件备份，按 <chipset>/<codename>_<model>/<version> 组织
│   └── other-vendors/           # 非 FOTA 第三方厂商离线固件，按 <chipset>/<vendor>/<version> 组织
├── downloads/                   # 运行脚本下载或拷贝固件时的本地输出目录（已加入 .gitignore）
├── static/                      # 文档演示动图等静态资源
├── airoha_fw.py                 # 主程序脚本
├── requirements.txt             # Python 依赖清单
├── LICENSE                      # MIT 开源协议
└── README.md                    # 项目说明文档
```

各核心数据目录说明：
- `data/checksums.json`：按机型代号（如 `S523_cc pro`）和完整版本号（如 `V310.6.505.153`）索引，包含 `left`/`right` 校验和、可选 `filesystem`（对应 `FileSystemPackage.bin`）校验和，或平台机型的单一 `fota` 校验和。
- `data/fota-cache/`：镜像服务端目录结构（例如 `tws_fota_bin/S523/AB1563E/fota`），直接将其作为 Web 服务器根目录即可对外提供 `/tws_fota_bin/...` 与 `/headset_fota_bin/...` 接口。
- `firmware/fota/`：目录层级示例为 `AB1563E/S523_cc pro/V31.6.523.5`。

## 注意事项

- 从官方 FOTA 源拉取固件时，请确保网络连接稳定。
- 每次下载或提取的固件都会在 `downloads/` 下按版本号单独建立子目录存放。
- 平台机型的固件下载地址格式示例：`http://twsfota.198509.xyz/tws_fota_bin/AB157x/S705/AB1571AM/V310.1.705.59_fota/V310.1.705.59_fota.bin`。
- 出于刷机安全考虑，刷写前务必核对固件的 SHA-256 校验和与 `checksums.txt` 是否一致。

## 致谢

本项目 Fork 自 [rcky844/AirFirmwareDL](https://github.com/rcky844/AirFirmwareDL)，原始项目由 [Gostrdr1337/AirFirmwareDL](https://github.com/Gostrdr1337/AirFirmwareDL) 创建。

## 开源协议与反馈

- 本项目基于 **MIT License** 开源，详情请参阅 [LICENSE](LICENSE) 文件。
- 如有问题或建议，欢迎在本仓库提交 [Issue](https://github.com/3899/Airoha-Firmware/issues)。
