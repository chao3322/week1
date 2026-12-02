# Week1 实验报告

| 项目 | 内容 |
|---|---|
| 姓名 |  晁宇阳 |
| 学号 | 2025010046 |
| 班级 | cs2 |
| 实验日期 | 2026-12-01 |
| 代码仓库 | https://github.com/chao3322/week1.git |

> 说明：本报告使用 Markdown 编写，包含标题、粗体、代码块、图片与列表，符合任务书的格式规范。

---

## 1. 实验任务

### 1.1 课程目标

本周需要完成四件事：

1. 完成 **Windows + Ubuntu 20.04 双系统**安装与启动切换；
2. 安装 **VSCode** 并配置 **C++ 开发环境**；
3. 掌握 **Git** 基本操作（`init / add / commit / push`）；
4. 使用 **Markdown** 编写实验报告。

### 1.2 本次完成情况

| 任务 | 内容 | 状态 |
|---|---|---|
| 任务 1 | Ubuntu 20.04 安装、桌面环境可用 | ✅ 已完成（虚拟机环境，见 2.2 说明） |
| 任务 1 | Windows + Ubuntu 双系统启动菜单 | ✅ 由本地虚拟机运行ubuntu环境 |
| 任务 2 | VSCode 安装、C/C++ 扩展、Hello World | ✅ 已完成 |
| 任务 3 | Markdown 实验报告 | ✅ 本文件 |
| 任务 3 | Git 仓库初始化与推送 | ✅ 已完成（github） |

---

## 2. 实现过程（含主要步骤与截图）

### 2.1 实验环境

| 项目 | 配置 |
|---|---|
| 宿主机系统 | Windows 11 |
| 虚拟机软件 | Oracle VirtualBox 7.2.22 |
| 客户机系统 | Ubuntu 20.04.6 LTS Desktop（64 位） |
| 镜像文件 | `ubuntu-20.04.6-desktop-amd64.iso` |
| 虚拟机配置 | 4 vCPU / 4096 MB 内存 / 25 GB 虚拟硬盘（VDI，动态分配） |
| 虚拟机存放位置 | `D:\VMs`（避免占用系统盘空间） |

### 2.2 Ubuntu 20.04 的安装

> **说明**：本次实验先在 VirtualBox 虚拟机中完成 Ubuntu 20.04 的安装与开发环境搭建。选择虚拟机的原因是：不改变宿主机现有分区与引导，安装失败可直接删除重来，适合反复练习安装流程与后续开发环境配置。

主要步骤：

1. 打开 VirtualBox，点击 **新建**，名称填写 `chao`，类型选择 **Linux → Ubuntu (64-bit)**；
2. 内存分配 **4096 MB**，CPU 分配 **2~4 核**；
3. 创建 **25 GB** 虚拟硬盘，类型 VDI、动态分配，位置选 `D:\VMs`；
4. 在 **设置 → 存储** 中，将光驱指向下载好的 ISO 镜像；
5. 启动虚拟机，进入 Ubuntu 安装界面：
   - 语言选择 **中文（简体）**；
   - 选择 **正常安装**，为避免联网下载失败，取消勾选「安装 Ubuntu 时下载更新」；
   - 安装类型选择 **清除整个磁盘并安装 Ubuntu**（虚拟磁盘，无真实数据）；
   - 时区选择 **Shanghai**；
   - 设置用户名 `chao` 与登录密码；
6. 安装完成后重启，按提示弹出安装介质，进入 Ubuntu 桌面。

![图1 Ubuntu 安装完成](../imgs/01-install-done.png)

![图2 Ubuntu 桌面](../imgs/02-desktop.png)

### 2.3 Ubuntu 换源

Ubuntu 20.04（代号 focal）已结束标准支持，且默认官方源在国内访问速度很慢，因此将软件源更换为**清华镜像**。

先备份原有配置：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```

写入清华源：

```bash
sudo tee /etc/apt/sources.list > /dev/null <<'EOF'
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
EOF
```

刷新软件列表：

```bash
sudo apt update
```

结果：下载 64.8 MB，耗时 12 秒，平均速度约 **5.5 MB/s**，无 404 报错，说明换源成功。

![图3 换源后的 sources.list](../imgs/03-sources-list.png)

![图4 apt update 成功](../imgs/04-apt-update.png)

### 2.4 安装常用工具

```bash
sudo apt install -y git vim curl build-essential
```

验证：

```bash
git --version     # git version 2.25.1
g++ --version     # g++ (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0
```

### 2.5 VSCode 安装与 C++ 环境配置

1. 从 VSCode 官网下载 **Linux Debian/Ubuntu (.deb)** 安装包；
2. 使用 `sudo apt install ./code_*.deb` 安装（`apt install ./` 会自动处理依赖）；
3. 安装中文语言包 **Chinese (Simplified) Language Pack**，通过命令面板 `Configure Display Language` 切换为中文；
4. 安装 **C/C++** 扩展（Microsoft 官方，版本 1.35.6），提供语法高亮、智能提示与调试支持。

![图5 VSCode 与 C/C++ 扩展](../imgs/05-vscode-extension.png)

编写第一个 C++ 程序 `hello.cpp`：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World" << std::endl;
    return 0;
}
```

在终端中编译并运行：

```bash
cd ~/vscode
g++ hello.cpp -o hello && ./hello
```

输出：

```text
Hello World
```

![图6 Hello World 运行结果](../imgs/06-hello-world.png)

**编译过程理解**：`g++` 把 `hello.cpp` 依次经过 **预处理**（展开 `#include`、宏替换）、**编译**（生成汇编）、**汇编**（生成目标文件 `.o`）、**链接**（链接 C++ 标准库，生成可执行文件 `hello`）四个阶段；`-o hello` 指定输出文件名，`&&` 表示前一条命令成功后再执行下一条。

### 2.6 Git 版本管理

**配置身份**（提交记录中的作者信息）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

**初始化仓库并提交**：

```bash
cd ~/vscode
git init
git add .
git commit -m "week1 submit"
git branch -M main
git remote add origin https://gitee.com/chaozhou-light/week1
git push -u origin main
```

**查看提交记录**：

```bash
git log --oneline
```

> 说明：因先前GitHub 账号无法正常使用，先改用 **Gitee** 完成代码托管，Git 的操作流程（工作区 → 暂存区 → 本地仓库 → 远程仓库）与课程要求完全一致，后通过更换网络和电脑，已改回使用 **GitHub**

![图7 git log 提交记录](../imgs/07-git-log.png)

![图8 github 仓库页面](../imgs/08-github-repo.png)

### 2.7 Markdown 报告编写

本报告使用 VSCode 编写 Markdown，用到以下语法：

- **标题**：`#` ~ `######`
- **粗体**：`**强调内容**`
- **代码块**：三个反引号包裹，标注语言
- **列表**：`-` 无序列表、`1.` 有序列表
- **图片**：`![说明](路径)`
- **表格**：`| 列1 | 列2 |`

---

## 3. 遇到的问题与解决方法

### 问题 1：启动虚拟机提示 `No bootable medium found!`

- **现象**：开机后黑屏，提示找不到可启动介质。
- **原因**：虚拟机的光驱中没有挂载 ISO 镜像，BIOS 找不到启动设备。
- **尝试**：检查虚拟机的「存储」设置，发现光驱为空。
- **解决**：在 **设置 → 存储 → 光驱** 中重新选择 `ubuntu-20.04.6-desktop-amd64.iso`，再次启动即可进入安装界面。

### 问题 2：安装界面变成英文

- **现象**：第一次进入时是中文，重启虚拟机后安装器从头开始，界面变成英文。
- **原因**：Ubuntu 安装器不记忆语言选择，每次启动都从语言页开始，默认英文。
- **尝试**：在安装界面点击「Back」返回上一页。
- **解决**：退回语言选择页，选择「中文（简体）」后重新安装；若已装成英文，也可在系统内安装语言包并执行 `sudo dpkg-reconfigure locales` 切换。

### 问题 3：安装器底部按钮看不见

- **现象**：安装向导的「继续」「现在安装」按钮看不到，无法进行下一步。
- **原因**：虚拟机默认分辨率较低（800×600），而安装器窗口大于屏幕，底部被裁掉。
- **尝试**：最大化窗口、按 `Tab` 键切换焦点。
- **解决**：在虚拟机内按 `Alt + F7` 进入窗口移动模式，用方向键把窗口上移，露出底部按钮；同时调整虚拟机显存与分辨率设置，避免再次出现。

### 问题 4：`sudo` 提示「mkdir：未找到命令」

- **现象**：执行 `sudo mkdir -p /mnt/cdrom` 报找不到命令，但普通用户下 `mkdir` 可用。
- **原因**：`sudo` 使用的 `PATH` 环境变量异常，导致无法在默认路径中定位到 `mkdir`。
- **尝试**：改用绝对路径执行。
- **解决**：使用 `sudo /bin/mkdir -p /mnt/cdrom`，命令正常执行；后续涉及 `sudo` 的命令均注意使用绝对路径或确认 `PATH`。

### 问题 5：`g++` 报 `cc1plus: fatal error: hello.cpp: 没有那个文件或目录`

- **现象**：终端中执行 `g++ hello.cpp -o hello` 编译失败，提示源文件不存在。
- **原因**：保存代码时误建了名为 `hello.cpp` 的**文件夹**，真正的代码文件被命名为 `#include <iostream>.cpp` 并放在该文件夹内，导致当前目录下并不存在 `hello.cpp`。
- **尝试**：用 `ls -lb` 查看目录内容，确认了实际文件名。
- **解决**：将内层文件移动并重命名为 `hello.cpp`，删除空文件夹，再次编译运行成功。此后按「先打开文件夹、再新建文件并明确指定文件名」的方式管理代码。

### 问题 6：GitHub 账号无法正常使用

- **现象**：GitHub 账号被限制，无法正常创建仓库与推送代码。
- **原因**：账号状态异常（非本地环境问题）。
- **解决**：改用 **Gitee** 完成托管。Git 的本地操作（`init`、`add`、`commit`、`branch`）与远程操作（`remote`、`push`）流程一致，仅远程地址不同。

### 问题 7： 不可使用`Gitee`账号

- **现象**：在每次登陆GitHub时显示尝试次数过多，登陆上先前的账号依然显示封禁
- **原因**：此为 `GitHub` 的风控限流,共享 IP 最容易触发，包括 VPN、加速器、校园网、公司网和公共 WiFi
- **尝试**：借用他人的电脑并不连接校园网后成功创建新账号，并重新创建账户和代码推送
---


## 4. 总结与心得

### 4.1 模块理解（知识点总结）

**（1）虚拟机与双系统**

- **虚拟机**：通过 VirtualBox 等软件模拟一套完整硬件，客户机系统运行在宿主机的一个进程中，磁盘是宿主机上的虚拟磁盘文件，安装失败可直接删除重建，适合练习与隔离实验；缺点是无法完全发挥硬件性能，也无法体现真实的多系统引导过程。
- **双系统**：在真实硬盘上划分独立分区安装第二个系统，通过 UEFI/BIOS 的启动项或 GRUB 菜单选择进入哪个系统；两套系统各自独占硬件，性能好，但分区操作不可逆、风险高，需要提前备份。

**（2）BIOS / UEFI 与启动流程**

UEFI 取代传统 BIOS 后，引导过程为：加电自检 → 读取 EFI 系统分区（ESP）中的引导程序 → 加载操作系统。双系统安装时需要注意启动模式一致（UEFI 与 UEFI 对应），否则会出现装完看不到引导菜单的情况。

**（3）Linux 分区**

- **EFI 系统分区（ESP）**：FAT32 格式，存放引导程序，一般 200~512 MB；
- **SWAP 交换分区**：内存不足时作为虚拟内存使用，传统建议为内存的 1~2 倍；
- **EXT4 根分区**：挂载到 `/`，存放系统与用户数据。

**（4）apt 与软件源**

`apt` 从软件源（repository）下载并安装软件，源地址配置在 `/etc/apt/sources.list` 中。更换为国内镜像可显著提升下载速度；`apt update` 只刷新软件索引，`apt install` 才真正安装。

**（5）C++ 编译流程**

`g++ hello.cpp -o hello` 依次完成预处理、编译、汇编、链接，最终生成可执行文件。理解这一流程有助于定位「找不到头文件」「链接错误」等问题。

**（6）Git 的核心概念**

Git 分为**工作区**、**暂存区**、**本地仓库**、**远程仓库**四层：`git add` 将改动放入暂存区，`git commit` 生成一次快照提交到本地仓库，`git push` 推送到远程仓库。`git branch -M main` 将默认分支重命名为 `main`，与主流托管平台保持一致。

### 4.2 心得

本次实验从零完成了一套 Linux 开发环境的搭建，收获主要有三点：

1. **安装系统不只是点「下一步」**：从光驱挂载、分区方案到引导方式，每一步都有坑。遇到 `No bootable medium` 时学会了先看虚拟机的存储配置，而不是盲目重装；
2. **报错信息要逐字读**：`cc1plus: fatal error: hello.cpp: 没有那个文件或目录` 看着像编译器坏了，实际只是文件名错了；`sudo mkdir` 找不到命令，也不是没装 coreutils，而是 `PATH` 的问题。定位问题时先确认「文件在不在、命令是什么、环境变量对不对」，比反复重试有效；
3. **工具链要形成闭环**：装系统 → 换源 → 装工具 → 写代码 → 用 Git 管理 → 用 Markdown 记录，这条链路跑通之后，后续课程的学习成本会低很多。

后续计划：如果课程要求真机双系统，将在备份数据后按「压缩卷 → U 盘启动盘 → 手动分区 → 安装 GRUB」的流程在物理机上再完成一次，并补充引导菜单截图。

---

## 附录 A：截图清单

| 编号 | 内容 | 状态 |
|---|---|---|
| 01 | Ubuntu 安装完成 |✅  |
| 02 | Ubuntu 桌面 | ✅  |
| 03 | 换源后的 sources.list | ✅  |
| 04 | apt update 成功 | ✅  |
| 05 | VSCode 与 C/C++ 扩展 | ✅  |
| 06 | Hello World 运行结果 | ✅  |
| 07 | git log 提交记录 | ✅  |
| 08 | GitHub 仓库页面 | ✅  |


## 附录 B：提交信息

- 初稿：`team_晁宇阳_week1_draft.md`（周五提交）
- 终稿：`team_晁宇阳_week1_final.md`（周日提交）
- 截图统一放在 `week1/imgs/` 目录下，文件名与正文引用保持一致
