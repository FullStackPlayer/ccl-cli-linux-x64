# ccl-cli-linux-x64

适用于 linux-x64 架构的 ccl-cli 包,安装后可以使用 `ccl-linux-x64` 命令。

**注意**

一般情况下不建议您直接安装此包，最好全局安装 `ccl-cli-installer` 包，这样安装后还可以直接使用 `ccl` 命令。

## 描述

此软件包为 Linux 上的 x64 架构专门编译的 ccl 命令行工具。

## 安装

### 使用 npm 安装（推荐）

```bash
npm install -g ccl-cli-linux-x64
```

## 使用方法

安装完成后，您可以使用 `ccl-linux-x64` 命令：

```bash
# 显示版本
ccl-linux-x64 --version

# 显示帮助信息
ccl-linux-x64 --help
```

注意：命令名称是 `ccl-linux-x64`，而不是 `ccl`，这样可以明确表示此二进制文件是为特定架构编译的。如果你想要直接使用 `ccl` 命令，请全局安装 `ccl-cli-installer` 包。

## 架构

此软件包专门为以下架构构建：
- 操作系统：linux
- CPU：x64

它将无法在其他架构或操作系统上工作。

## 许可证

MIT