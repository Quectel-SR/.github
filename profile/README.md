# Quectel-SR

**Linux SDK and BSP for Quectel modules based on NXP i.MX processors**

Quectel-SR hosts the public software for Quectel i.MX modules. It gives developers the source needed to build, flash, and customize a Yocto-based Linux system: the manifest that fetches the source, the Quectel platform layer that supports the modules, and the user guides. The source is built on the official NXP i.MX Linux BSP, so developers can keep using NXP documentation and tools.

**基于 NXP i.MX 处理器的 Quectel 模组 Linux SDK 与 BSP**

Quectel-SR 用于发布 Quectel i.MX 模组的公开软件，为开发者提供编译、烧录和定制 Yocto Linux 系统所需的源码，包括获取源码的 manifest、支持模组的 Quectel 平台层，以及用户指南。源码基于 NXP 官方 i.MX Linux BSP，开发者可以继续使用 NXP 的文档和工具。

### Main Repositories | 主要仓库

| Repository | Description | 说明 |
|---|---|---|
| [quectel-manifest](https://github.com/Quectel-SR/quectel-manifest) | Entry point. Fetches the NXP baseline and the Quectel platform layer with `repo` | 源码入口，通过 `repo` 获取 NXP 基线和 Quectel 平台层 |
| [imx-document](https://github.com/Quectel-SR/imx-document) | User guides in English and Chinese | 中英文用户指南 |

### Supported Modules | 支持的模组

| Module \| 模组 | Processor \| 处理器 | Software baseline \| 软件基线 |
|---|---|---|
| SRG091X / SRG091XW | NXP i.MX 91 | Linux 6.6.52-2.2.1, Yocto 5.0 Scarthgap |
| SRG093X / SRG093XW | NXP i.MX 93 | Linux 6.6.52-2.2.1, Yocto 5.0 Scarthgap |

### Quick Start | 快速开始

All i.MX platforms use the same workflow: fetch the source with the manifest, then build the image with the script in the platform layer. Replace the parameters in angle brackets with the values for your platform. See the user guide in [imx-document](https://github.com/Quectel-SR/imx-document) for host setup and flashing.

所有 i.MX 平台使用相同的流程：先通过 manifest 获取源码，再用平台层中的脚本编译镜像。请将尖括号中的参数替换为所用平台的值。主机环境配置和烧录方法请参阅 [imx-document](https://github.com/Quectel-SR/imx-document) 中的用户指南。

```bash
# 1. Fetch the source | 获取源码
repo init -u https://github.com/Quectel-SR/quectel-manifest -b <branch> -m <manifest>
repo sync -j4

# 2. Configure the SDK and build the image | 配置 SDK 并编译镜像
sources/meta-quectel-<platform>/scripts/build.sh <module> -j 8
```

| Parameter \| 参数 | Description | 说明 | i.MX 93 example \| i.MX 93 示例 |
|---|---|---|---|
| `<branch>` | Manifest branch | manifest 分支 | `imx-linux-scarthgap` |
| `<manifest>` | Manifest file | manifest 文件 | `qct-imx93-6.6.52-2.2.1.xml` |
| `<platform>` | i.MX platform | i.MX 平台 | `imx93` |
| `<module>` | Quectel module | Quectel 模组 | `srg093x` / `srg093xw` |

### Community and Support | 社区与支持

Visit the [Quectel i.MX Developer Zone](https://forumschinese.quectel.com/c/97-category/97) on the Quectel Forums to discuss SDK usage, system build and flashing, and driver and peripheral debugging, or to share feedback on products and documentation.

- **Technical support:** Contact your Quectel FAE or email [support@quectel.com](mailto:support@quectel.com).
- **Business inquiries:** Contact us through the [Quectel website](https://www.quectel.com.cn/contact).

欢迎访问移远官方社区的 [Quectel i.MX 开发专区](https://forumschinese.quectel.com/c/97-category/97)，交流 SDK 使用、系统编译烧录、驱动与外设调试等技术问题，或反馈对产品和文档的建议。

- **技术支持：** 请联系 Quectel FAE，或发送邮件至 [support@quectel.com](mailto:support@quectel.com)。
- **商务需求：** 请通过[移远官网](https://www.quectel.com.cn/contact)与我们联系。

## Project Highlight

### i.MX 91
The Quectel SRG091X and SRG091XW projects are modules based on the NXP i.MX 91 processor platform. They come with a Linux Board Support Package (BSP) built on NXP i.MX Linux BSP 6.6.52-2.2.1 (Yocto Project 5.0 Scarthgap).
The Quectel platform layer adds U-Boot and Linux kernel board support, device trees, peripheral drivers, image recipes, and build scripts on top of the NXP baseline. It also supports system updates with SWUpdate.
For host setup, build, and flashing instructions, see the [i.MX 91 User Guide](https://github.com/Quectel-SR/imx-document/blob/main/imx91/Quectel_i.MX91_Series_User_Guide_EN.md).

Quectel SRG091X 和 SRG091XW 项目为基于 NXP i.MX 91 芯片平台的模组，配套提供 Linux 板级支持包（Board Support Package，BSP），软件基线为 NXP i.MX Linux BSP 6.6.52-2.2.1（Yocto Project 5.0 Scarthgap）。
Quectel 平台层在 NXP 基线之上增加 U-Boot 和 Linux 内核的板级支持、设备树、外设驱动、镜像配方和编译脚本，并支持 SWUpdate 系统升级。
有关编译环境配置、镜像编译和烧录的说明，请参阅 [i.MX 91 用户指南](https://github.com/Quectel-SR/imx-document/blob/main/imx91/Quectel_i.MX91_Series_User_Guide_CN.md)。

### i.MX 93
The Quectel SRG093X and SRG093XW projects are modules based on the NXP i.MX 93 processor platform. They come with a Linux Board Support Package (BSP) built on NXP i.MX Linux BSP 6.6.52-2.2.1 (Yocto Project 5.0 Scarthgap).
The Quectel platform layer adds U-Boot and Linux kernel board support, device trees, peripheral drivers, image recipes, and build scripts on top of the NXP baseline. It also supports system updates with SWUpdate and optional secure boot.
For host setup, build, and flashing instructions, see the [i.MX 93 User Guide](https://github.com/Quectel-SR/imx-document/blob/main/imx93/Quectel_i.MX93_Series_User_Guide_EN.md).

Quectel SRG093X 和 SRG093XW 项目为基于 NXP i.MX 93 芯片平台的模组，配套提供 Linux 板级支持包（Board Support Package，BSP），软件基线为 NXP i.MX Linux BSP 6.6.52-2.2.1（Yocto Project 5.0 Scarthgap）。
Quectel 平台层在 NXP 基线之上增加 U-Boot 和 Linux 内核的板级支持、设备树、外设驱动、镜像配方和编译脚本，并支持 SWUpdate 系统升级和可选的安全启动。
有关编译环境配置、镜像编译和烧录的说明，请参阅 [i.MX 93 用户指南](https://github.com/Quectel-SR/imx-document/blob/main/imx93/Quectel_i.MX93_Series_User_Guide_CN.md)。

## Software Architecture | 软件架构

### Linux Software Stack and Service Scope | Linux 软件架构与服务范围

The diagram covers the i.MX series. Available hardware units and firmware components vary by SoC.

![Linux software stack and service scope of Quectel i.MX modules](./images/imx-software-architecture-en.png)

此图适用于 i.MX 系列，具体硬件单元和固件组件因芯片型号而异。

![Quectel i.MX 模组 Linux 软件架构与服务范围](./images/imx-software-architecture-cn.png)

### SDK Layered Architecture | SDK 分层架构

The SDK is split into three layers so that NXP, Quectel, and customer changes stay separate. Quectel changes are kept in its own platform layer, and NXP source repositories are not modified directly.

![SDK layered architecture of Quectel i.MX modules: three decoupled layers](./images/imx-sdk-layers-en.png)

SDK 分为三层，使 NXP、Quectel 和客户的改动互相分离。Quectel 的改动集中在自有平台层，不直接修改 NXP 源码仓库。

![Quectel i.MX 模组 SDK 分层架构：三层解耦](./images/imx-sdk-layers-cn.png)

## Disclaimer

The software, source code, and SDK packages in the repositories in this organization are provided by Quectel on an "AS IS" basis, without warranties of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, and non-infringement, unless otherwise expressly agreed in a separate written agreement with Quectel. NXP and i.MX are trademarks of NXP B.V. The repositories in this organization have no affiliation with NXP; these marks are referenced for identification purposes only. Users are responsible for evaluating the content's suitability and for ensuring that any use, modification, or redistribution of the content, including combination with third-party components, complies with all applicable licenses and laws. To the fullest extent permitted by law, Quectel disclaims all liability for any loss or damage arising from the use of the repositories in this organization.
