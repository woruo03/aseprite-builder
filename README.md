# Aseprite Builder for Linux

[![Build Aseprite for Linux](https://github.com/woruo03/aseprite-builder/actions/workflows/aseprite-build-deploy.yml/badge.svg)](https://github.com/woruo03/aseprite-builder/actions/workflows/aseprite-build-deploy.yml)

## 项目概述

通过 GitHub Actions 自动拉取 [Aseprite](https://www.aseprite.org/) 像素艺术编辑器的上游最新源码并编译打包，生成 Linux 下的 tar.xz、deb、rpm 和 pkg.tar.zst 安装包，无需本地构建。所有安装包均内置官方社区的简体中文语言包，全新安装默认显示简体中文，切换或字体说明见[简体中文支持](#简体中文支持)。

## ⚠️ 重要法律声明

**本项目为非官方社区构建脚本，与 Aseprite 开发商 Igara Studio S.A. 无任何关联，仅供个人使用**。为严格遵守 [Aseprite EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt)（第 2(b) 条禁止向第三方分发副本、第 2(g) 条仅允许出于个人目的或贡献代码来编译源码）：

- **禁止公开发布**：构建的二进制文件只能保持为 GitHub Releases 草稿（Draft），严禁点击发布或对外分享下载链接
- **仅限个人使用**：不得分发、转售、共享或用于违反 EULA 的用途
- **自行构建**：请 Fork（或导入至私有仓库）到自己账户后再运行构建，本仓库不对外提供任何预编译安装包
- **许可证边界**：本仓库的构建工作流脚本与文档采用 [MIT 许可证](LICENSE)；构建时拉取的 Aseprite 源码及生成的二进制产物**不适用 MIT**，始终完全受 [Aseprite EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt) 约束

## 快速开始

```
1. Fork 本仓库到你的账户
2. 进入 Actions → Build Aseprite for Linux
3. 点击 Run workflow → Run workflow
4. 等待完成后在 Releases 下载草稿（Draft）中的产物，切勿点击 Publish release
```

> **更推荐的私有仓库用法**：GitHub 不允许将公开仓库直接 Fork 为私有仓库。虽然本工作流已彻底移除 Actions Artifacts 暴露，但公开 Fork 仍存在手滑误点 “Publish release” 的风险。建议通过 GitHub 的 **Import repository** 或本地 `git clone` 推送至你自己的**私有仓库**后再运行构建（GitHub Free 账户每月自带 2000 分钟私有 Actions 免费额度），从物理上杜绝公开泄露。

构建默认使用上游最新的 Aseprite 版本。

## 安装与使用

构建完成后，在 GitHub Releases 下载以下文件之一：

| 文件格式                           | 适用系统      | 优点                   |
| ---------------------------------- | ------------- | ---------------------- |
| `aseprite-*-linux-x64.tar.xz`      | 所有Linux     | 无需root，便携式，通用 |
| `aseprite-*-linux-x64.deb`         | Debian/Ubuntu | 系统集成，自动依赖     |
| `aseprite-*-linux-x64.rpm`         | Fedora/RHEL   | RPM原生格式            |
| `aseprite-*-linux-x64.pkg.tar.zst` | Arch Linux    | Arch原生格式           |

**注意**：仅支持 amd64 (x86_64) 架构。

### 安装方式

**tar.xz 归档**：

```bash
tar -xJf aseprite-*-linux-x64.tar.xz
./aseprite-*-linux-x64/aseprite
```

**deb 包**（Debian/Ubuntu）：

```bash
sudo dpkg -i aseprite-*-linux-x64.deb
sudo apt-get install -f   # 若有缺失依赖则自动补全
aseprite
```

**rpm 包**（Fedora/RHEL）：

```bash
sudo dnf install ./aseprite-*-linux-x64.rpm
aseprite
```

**pkg.tar.zst 包**（Arch）：

```bash
sudo pacman -U aseprite-*-linux-x64.pkg.tar.zst
aseprite
```

### 桌面环境支持

- **X11**：完全支持（GNOME、KDE、XFCE、MATE 等）
- **Wayland**：需 XWayland 支持
  ```bash
  sudo apt install xorg-xwayland        # Debian/Ubuntu
  sudo dnf install xorg-x11-server-Xwayland  # Fedora/RHEL
  sudo pacman -S xorg-xwayland          # Arch
  ```

## 功能特性

- 自动检测 Aseprite 最新版本，无需手动指定
- 内置官方简体中文语言包（构建时自动拉取 `aseprite/strings`），全新安装默认简体中文
- 使用预编译的 `m124` 分支 Skia 图形库
- 支持 `ccache` 编译缓存与 Skia 预编译库缓存，加速重复构建与版本升级编译
- 使用 Clang + libstdc++ 工具链编译
- 支持 tar.xz、deb、rpm、pkg.tar.zst 四种打包格式
- 单 Job（`ubuntu-latest`）完成全部编译与打包：deb 包在宿主机通过 `dpkg-shlibdeps` 动态解析运行时依赖，Arch 与 RPM 包分别通过 `docker run` 在 `archlinux:base-devel` 与 `fedora:latest` 容器中构建
- **零 Actions Artifacts 暴露**：全程不调用 `actions/upload-artifact`，彻底消除公开仓库构建时的中间产物下载窗口
- 集成桌面快捷方式和菜单（Desktop Entry 与图标），tar.xz 内附 `aseprite.desktop`
- 产物仅以 Release 草稿（Draft）形式保存，草稿正文内置 EULA 防误发警示，并拒绝覆盖同名已公开 Release

## GitHub Actions工作流

### 触发方式

- **手动触发（`workflow_dispatch`）**：在 Actions 界面点击 Run workflow，可按需勾选打包格式（已移除 `push: tags` 触发，避免因误发布 Release 创建 Tag 或给脚本打 Tag 而意外触发编译）

### 工作流参数（仅手动触发时生效）

| 参数              | 说明                                              | 默认值 |
| ----------------- | ------------------------------------------------- | ------ |
| `aseprite_tag`    | Aseprite版本（如v1.3.2，留空使用上游最新release） | 空     |
| `package_tarball` | 是否将tar.xz加入Release草稿                       | true   |
| `package_deb`     | 是否构建deb包                                     | true   |
| `package_arch`    | 是否构建Arch包                                    | true   |
| `package_rpm`     | 是否构建RPM包                                     | true   |

### 构建流程

工作流采用单 Job（`build-and-package`，运行于 `ubuntu-latest`），全程在 Runner 本地磁盘完成编译与多格式打包，**不上传任何 Actions Artifacts**：

1. **前置校验与元数据解析**：校验至少启用了一种打包格式，解析上游 Aseprite 与 Skia（`m124`）版本元数据，并提前检查目标 Tag 不存在已公开（非草稿）Release
2. **源码编译与简体中文内置**：按缓存命中情况复用或下载预编译 Skia 库并拉取源码；获取官方 `aseprite/strings` 中的 `zh_Hans.ini` 放入 `data/strings/`，并将 `data/pref.xml` 默认语言设为 `zh_Hans`；随后启用 `ccache` 并使用 Clang（libstdc++）+ CMake + Ninja 完成编译，strip 后复制 `data/`、`LICENSE` 和 `aseprite.desktop` 生成 `aseprite-<tag>-linux-x64.tar.xz`
3. **多格式本地/容器打包**：
   - `.deb`：在宿主机基于 tar.xz 使用 `dpkg-shlibdeps` 解析运行时依赖并通过 `dpkg-deb` 生成
   - `.pkg.tar.zst`：通过 `docker run` 在 `archlinux:base-devel` 容器中生成 `PKGBUILD` 并执行 `makepkg`
   - `.rpm`：通过 `docker run` 在 `fedora:latest` 容器中生成 `.spec` 并执行 `rpmbuild`
4. **二次校验与草稿发布**：按 `package_tarball` 决定是否包含 tar.xz，再次确认目标 Tag 无已公开 Release，随后直接将本地产物上传至 GitHub Releases 草稿（不公开、非 latest）

> **隐私与合规说明**：为遵守 Aseprite EULA，本工作流不产生任何 Actions Artifacts（0 秒公开暴露窗口），请直接前往你仓库的 **Releases** 页面下载草稿（Draft）产物。

### 发布命名

- Release tag: `aseprite-<aseprite_tag>-linux-x64`
- Release name: `Aseprite <aseprite_tag> for Linux (x64)`
- 始终以草稿（Draft）形式创建并附带中英文 EULA 防误发警示，不会自动发布或标记为 latest；若同名已公开 Release 已存在，工作流将直接中止报错

## 简体中文支持

所有格式的安装包（`tar.xz`、`.deb`、`.rpm`、`.pkg.tar.zst`）在构建时都会从 [aseprite/strings](https://github.com/aseprite/strings) 拉取官方社区的 `zh_Hans.ini` 放入 `data/strings/`，并将全新安装的默认语言设为简体中文。

### 切换语言或老用户升级

- **首次安装**：直接启动 Aseprite 就是简体中文界面。
- **已有配置的老用户 / 切换回英文**：若系统已存在 `~/.config/aseprite/aseprite.ini`，升级后会保留原有的语言偏好。随时可以通过以下步骤切换：
  1. 打开 Aseprite，按 `Ctrl + K` 打开首选项
  2. 选择 General（常规）→ Language（语言）
  3. 选择 中文（简体） (zh_Hans) 或 English (en)
  4. 点击 Apply 后重启（或直接生效）

### 清理旧版手动汉化扩展

如果此前按旧版指南创建过 `~/.config/aseprite/extensions/zh-hans`，由于旧版 `package.json` 使用了带连字符的 `"zh-Hans"`，而官方内置 ID 为下划线 `"zh_Hans"`，两者共存会让语言下拉列表中出现两个中文选项。建议升级后删除旧扩展目录：

```bash
rm -rf ~/.config/aseprite/extensions/zh-hans
```

### 中文字体显示说明

在 Linux 下，Aseprite 默认通过系统字体 `NotoSansCJK-Regular.ttc` 回退渲染中文。如果界面中文显示为方块，请安装系统的 Noto CJK 字体包，或在“首选项 → 主题（Theme）”中手动指定中文字体：

```bash
sudo apt install fonts-noto-cjk                 # Debian/Ubuntu
sudo dnf install google-noto-sans-cjk-ttc-fonts # Fedora/RHEL
sudo pacman -S noto-fonts-cjk                   # Arch Linux
```

### 手动覆盖最新翻译（可选）

如果想在下次构建前先用上 [Weblate 翻译平台](https://hosted.weblate.org/projects/aseprite/-/zh_Hans/) 的最新译文，可以下载解压出 `zh_Hans.ini`，按用户级扩展的方式放入配置目录以覆盖内置翻译：

```bash
mkdir -p ~/.config/aseprite/extensions/zh-hans
cp ~/Downloads/zh_Hans.ini ~/.config/aseprite/extensions/zh-hans/
cat > ~/.config/aseprite/extensions/zh-hans/package.json << 'EOF'
{
  "name": "zh-hans",
  "version": "1.0",
  "displayName": "中文（简体）",
  "categories": [ "Languages" ],
  "contributes": {
    "languages": [
      { "id": "zh_Hans", "displayName": "中文（简体）", "path": "./zh_Hans.ini" }
    ]
  }
}
EOF
```

## 常见问题

### Q: 如何选择安装格式？

| 系统          | 推荐        | 备选   |
| ------------- | ----------- | ------ |
| Debian/Ubuntu | deb         | tar.xz |
| Fedora/RHEL   | rpm         | tar.xz |
| Arch          | pkg.tar.zst | tar.xz |
| 其他/便携式   | tar.xz      | -      |

### Q: 构建失败怎么办？

1. 检查 GitHub Actions 日志中的错误信息
2. 确保 fork 时 GitHub Actions 已启用
3. 查看依赖解析或编译错误
4. 在 Issues 中报告问题

### Q: Wayland无法启动Aseprite？

安装 XWayland 后在终端运行测试：

```bash
sudo apt install xorg-xwayland                   # Debian/Ubuntu
sudo dnf install xorg-x11-server-Xwayland         # Fedora/RHEL
sudo pacman -S xorg-xwayland                      # Arch
aseprite --version
```

### Q: 如何查看版本信息？

```bash
./aseprite --version                             # 二进制版本
dpkg -I ./aseprite-*-linux-x64.deb               # deb包信息
rpm -qip ./aseprite-*-linux-x64.rpm              # RPM包信息
pacman -Qip ./aseprite-*-linux-x64.pkg.tar.zst   # Arch包信息
```

### Q: 如何自动化构建（如每周）？

修改 `.github/workflows/aseprite-build-deploy.yml`，在 `on:` 下增加 `schedule`：

```yaml
on:
  schedule:
    - cron: "0 0 * * 0" # 每周日0点
  workflow_dispatch:
```

注意：`schedule` 触发时不会传入 `workflow_dispatch` 的 inputs，工作流会按默认行为构建全部四种格式。

## 相关链接

- [Aseprite 官方网站](https://www.aseprite.org/)
- [Aseprite GitHub 仓库](https://github.com/aseprite/aseprite)
- [Aseprite 官方构建指南 (INSTALL.md)](https://github.com/aseprite/aseprite/blob/main/INSTALL.md)
- [Skia 图形库](https://github.com/aseprite/skia)
- [GitHub Actions 文档](https://docs.github.com/en/actions)
- [Aseprite EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt)

---

_最后更新: 2026-12-07_
_请严格遵守使用限制，尊重软件版权和许可条款_
