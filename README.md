# CBCT Suite

CBCT（锥形束 CT）采集、影像查看与配套服务一体化 Linux 发布包与使用指引。

本仓库用于发布 **CBCT Suite** 预编译包（托管在阿里云服务器）并提供下载与使用说明；项目源码分布在以下三个 GitHub 仓库：

| 项目 | 说明 | 仓库地址 |
|---|---|---|
| **cbct_client** | CBCT 采集与三视图查看客户端（Qt5 + VTK9 + DICOM） | https://github.com/szg125333/cbct_client |
| **plc_server** | PLC 旋转轴 Modbus TCP 模拟器（供客户端模拟采集） | https://github.com/szg125333/plc_server |
| **ois_server** | OIS 影像存储与传输服务（epoll 多进程网络服务） | https://github.com/szg125333/ois_server |

---

## 下载

### Linux x86_64 v0.1.0 一体包

- **下载地址**：<http://47.100.193.91:8081/cbct_suite_linux_x86_64_v0.1.0.zip>
- **大小**：约 2.4 GB
- **适用系统**：Ubuntu 24.04 (Noble) x86_64（或兼容 glibc / Qt5 / VTK9 的发行版）

> 下载链接指向阿里云 ECS 上的临时文件服务。下载完成后请核对文件大小；如链接无法访问，请检查网络或联系仓库维护者。

---

## 包内结构

解压后目录结构：

```
cbct_suite_linux_x86_64_v0.1.0/
├── cbct_client/               # 客户端可执行程序及动态库
│   ├── cbct_client
│   ├── libcbct_core.so.0 -> libcbct_core.so.0.1.0
│   └── libcbct_core.so.0.1.0
├── plc_server/                # PLC Modbus TCP 模拟器
│   ├── plc_server
│   └── config/plc_server.conf
├── ois_server/                # OIS 影像服务
│   ├── ois_server
│   └── conf/ois.conf
├── data/
│   ├── catphan/               # 720 帧模拟投影数据（.his，约 2.8GB）
│   ├── ois_downloads/         # 示例 DICOM 序列
│   └── acquisitions/          # 客户端采集落盘目录（运行时生成）
├── install_deps.sh            # 系统运行依赖安装脚本（Ubuntu 24.04）
├── run_client.sh              # 启动客户端（自动设置环境变量和库路径）
├── run_plc_server.sh          # 启动本地 PLC 模拟器
├── run_ois_server.sh          # 启动本地 OIS 服务
├── start_all.sh               # 一键启动 plc_server + ois_server + cbct_client
└── README.md                  # 包内说明
```

---

## 快速开始

> 以下命令均在解压后的包根目录执行。

### 1. 解压

```bash
unzip cbct_suite_linux_x86_64_v0.1.0.zip
cd cbct_suite_linux_x86_64_v0.1.0
```

如果系统 `unzip` 不支持 ZIP64 大文件，可使用 `7z x cbct_suite_linux_x86_64_v0.1.0.zip`。

### 2. 安装运行依赖

```bash
chmod +x *.sh
./install_deps.sh
```

脚本会通过 apt 安装 Qt5、VTK9、DCMTK/GDCM、OpenGL、liburing2 等运行库（需要 sudo 权限，首次运行需联网）。

### 3. 启动

**方式 A：一键启动本地服务与客户端**

```bash
./start_all.sh
```

（`start_all.sh` 会启动本地 `plc_server` 和 `ois_server` 并打开客户端；客户端默认仍连接云端 `47.100.193.91`，如需使用本地服务请按下方方式设置 `CBCT_PLC_HOST=127.0.0.1`、`OIS_HOST=127.0.0.1`。）

**方式 B：分别启动（推荐）**

```bash
# 终端 1：启动 PLC 模拟器（监听 0.0.0.0:1502）
./run_plc_server.sh

# 终端 2：可选，启动本地 OIS 服务（监听 0.0.0.0:8080）
./run_ois_server.sh

# 终端 3：启动客户端
./run_client.sh
```

客户端默认已配置为连接云端服务：

- PLC 模拟器：`47.100.193.91:1502`
- OIS 服务：`47.100.193.91:8080`

因此如果云端服务正常，**只需执行 `./run_client.sh` 启动客户端即可**，无需在本地启动 `plc_server` / `ois_server`。

如需改用本地服务：

```bash
CBCT_PLC_HOST=127.0.0.1 ./run_client.sh
# 或同时在本地启动 OIS 并使用本地 OIS：
OIS_HOST=127.0.0.1 ./run_ois_server.sh   # 终端 2
OIS_HOST=127.0.0.1 CBCT_PLC_HOST=127.0.0.1 ./run_client.sh
```

---

## 使用说明

### 模拟采集

1. 打开客户端后默认显示三视图页面，左侧为采集面板。
2. 在「配方」下拉框选择扫描配方（如「成人头部 CBCT」720 帧、0°~360°、18°/s）。
3. 确认设备状态就绪（PLC 已连接并回零），点击 **开始采集**。
4. 客户端将自动完成：参数写入 PLC → 落盘空间/带宽预检 → 平板按节拍出帧 → 2D 画面实时显示 → 在线分析 → 实时落盘。
5. 采集结束后右侧自动切回三视图，左侧「检测记录」新增一条成功/失败记录。
6. 采集产物位于 `data/acquisitions/<时间戳>_<短ID>/`：
   - `image_rawA_00000.his` … 逐帧投影数据
   - `AcquisitionManifest.json` 采集清单（配方、帧数、帧角度、时间戳、分析结果、故障信息）

> 一次 720 帧采集约占用 **2.8~3GB** 磁盘空间（`data/acquisitions/`），调试后请及时清理。也可通过 `CBCT_ACQ_DIR=<目录>` 指定落盘位置（需保证磁盘有足够空间和写入带宽）。

### DICOM 查看与测量

- **文件 → 打开 DICOM 目录 / DICOM 文件**：加载 CT 序列到三视图（轴状/矢状/冠状），支持自动选择最大序列。
- **文件 → 打开 RTSTRUCT 轮廓**：叠加放疗轮廓（`CLOSED_PLANAR`），可在「视图 → 轮廓列表」中控制显隐。
- **文件 → 打开叠加图像（CBCT）** 与 **视图 → 混合比例**：实现 CT 与 CBCT 图像融合对比。
- 工具栏支持：布局切换（1×1/1×2/2×1/2×2/3×1）、窗宽窗位预设（骨窗/软组织/肺窗/腹部）、平移/缩放/像素探测/十字线/切片滚动、距离/角度/矩形 ROI/手绘 ROI 测量、清除标注、轮廓开关、边缘增强、隐藏边框。
- 工具栏 **保存** 按钮可将测量记录和 ROI 统计导出为 CSV。
- **视图 → 3D 视图**：体绘制显示，支持骨窗/软组织窗预设以及旋转/平移/缩放交互。

### 从 OIS 下载

1. 在采集页点击 **从 OIS 下载**，客户端连接 OIS 服务查询检查与序列。
2. 选择序列下载，切片保存到 `data/ois_downloads/`（或用 `CBCT_OIS_DOWNLOAD_DIR` 覆盖）。
3. 可直接用客户端 `文件 → 打开 DICOM 目录` 加载下载的序列。

---

## 环境变量

`run_client.sh` 会自动设置数据目录相关变量；如需覆盖可提前 export：

| 变量 | 作用 | 默认值 |
|---|---|---|
| `CBCT_PLC_HOST` | PLC 模拟器地址 | `47.100.193.91` |
| `CBCT_PLC_PORT` | PLC Modbus TCP 端口 | `1502` |
| `CBCT_SIM_PROJ_DIR` | 模拟投影 `.his` 目录 | 包内 `data/catphan`（经 `run_client.sh`） |
| `CBCT_OIS_DOWNLOAD_DIR` | OIS 下载目录 | 包内 `data/ois_downloads`（经 `run_client.sh`） |
| `CBCT_ACQ_DIR` | 采集落盘目录 | 包内 `data/acquisitions`（经 `run_client.sh`） |
| `OIS_HOST` / `OIS_PORT` | OIS 服务地址 | `47.100.193.91` / `8080` |
| `CBCT_LOG_LEVEL` | 日志级别（trace/debug/info/warn/error） | `info` |

> 请务必通过 `run_client.sh` 启动客户端（而非直接运行 `cbct_client/cbct_client`），脚本会设置 `LD_LIBRARY_PATH` 及包内数据目录路径。

---

## 云端服务

当前演示环境部署在阿里云 ECS `47.100.193.91`：

| 服务 | 地址 | 协议 |
|---|---|---|
| PLC 模拟器（plc_server） | `47.100.193.91:1502` | Modbus TCP（FC03/FC04/FC16） |
| OIS 服务（ois_server） | `47.100.193.91:8080` | 自定义 JSON/二进制切片流 + HTTP `/api/*` |

> 安全提示：Modbus 与 OIS 服务当前均无鉴权，请勿对全网无限制开放端口；建议通过安全组限制来源 IP，或使用 SSH 隧道访问。

---

## 从源码构建

各组件源码与构建说明见对应仓库 README：

- 客户端：[https://github.com/szg125333/cbct_client](https://github.com/szg125333/cbct_client)
- PLC 模拟器：[https://github.com/szg125333/plc_server](https://github.com/szg125333/plc_server)
- OIS 服务：[https://github.com/szg125333/ois_server](https://github.com/szg125333/ois_server)

---

## 常见问题

| 现象 | 处理 |
|---|---|
| 启动报缺少 `libvtk*.so` / `libQt5*.so` / `liburing.so` | 执行 `./install_deps.sh` |
| 提示找不到 `libcbct_core.so.0` | 使用 `./run_client.sh` 启动，不要直接运行二进制 |
| 客户端连不上 PLC | 确认云端 `47.100.193.91:1502` 可达（安全组已放行）；或改用本地 `./run_plc_server.sh` 并设置 `CBCT_PLC_HOST=127.0.0.1` |
| 扫描故障 22「落盘不可用」 | 检查 `data/acquisitions` 所在磁盘剩余空间（720 帧约需 3.6GB 可用空间）和磁盘写入性能；清理历史采集目录 |
| 界面 OpenGL/显示异常 | 安装 `libgl1-mesa-dri`，并在真实桌面环境（X11/Wayland）运行 |
| 下载链接打不开 | 确认阿里云安全组放行了 8081 端口且下载服务正在运行 |
