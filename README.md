# Aseprite Builder for Linux

[![Build Aseprite for Linux](https://github.com/woruo03/aseprite-builder/actions/workflows/aseprite-build-deploy.yml/badge.svg)](https://github.com/woruo03/aseprite-builder/actions/workflows/aseprite-build-deploy.yml)

## 项目概述

通过 GitHub Actions 自动拉取 [Aseprite](https://www.aseprite.org/) 像素艺术编辑器的上游最新源码并编译打包，生成 Linux 下的 tar.xz、deb、rpm 和 pkg.tar.zst 安装包，无需本地构建。所有安装包均内置官方社区的简体中文语言包，全新安装默认显示简体中文，切换或字体说明见[简体中文支持](#简体中文支持)。

## ⚠️ 重要法律声明

**本项目仅供个人使用**。为尊重 Aseprite 的商业许可：

- **禁止公开发布**：构建的二进制文件只能保持为 GitHub Releases 草稿，不可发布
- **仅限个人使用**：不得分发、共享或用于商业目的
- **必须 Fork**：用户需 Fork 到自己账户后再构建
- **遵守 EULA**：使用前需阅读 [Aseprite EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt)

本项目代码遵循 MIT 许可证。

## 快速开始

```
1. Fork 本仓库到你的账户
2. 进入 Actions → Build Aseprite for Linux
3. 点击 Run workflow → Run workflow
4. 等待完成后在 Releases 下载草稿中的产物
```

构建默认使用上游最新的 Aseprite 版本。

## 安装与使用

构建完成后，在 GitHub Releases 下载以下文件之一：

| 文件格式                      | 适用系统      | 优点                   |
| ----------------------------- | ------------- | ---------------------- |
| `aseprite-*-linux-x64.tar.xz` | 所有Linux     | 无需root，便携式，通用 |
| `aseprite_*.deb`              | Debian/Ubuntu | 系统集成，自动依赖     |
| `aseprite-*.x86_64.rpm`       | Fedora/RHEL   | RPM原生格式            |
| `aseprite-bin-*.pkg.tar.zst`  | Arch Linux    | Arch原生格式           |

**注意**：仅支持 amd64 (x86_64) 架构。

### 安装方式

**tar.xz 归档**：

```bash
tar -xJf aseprite-*.tar.xz
./aseprite-*/aseprite
```

**deb 包**（Debian/Ubuntu）：

```bash
sudo dpkg -i aseprite_*.deb
sudo apt-get install -f   # 若有缺失依赖则自动补全
aseprite
```

**rpm 包**（Fedora/RHEL）：

```bash
sudo dnf install ./aseprite-*.x86_64.rpm
aseprite
```

**pkg.tar.zst 包**（Arch）：

```bash
sudo pacman -U aseprite-bin-*.pkg.tar.zst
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
- deb 包通过 `dpkg-shlibdeps` 动态解析运行时依赖
- rpm 包在 `fedora:latest` 容器中构建，Arch 包在 `archlinux:base-devel` 容器中构建
- 集成桌面快捷方式和菜单（Desktop Entry 与图标）
- tar.xz 内附 `aseprite.desktop` 桌面文件
- 产物以 Release 草稿形式保存，防止意外公开发布

## GitHub Actions工作流

### 触发方式

- **手动触发**：在 Actions 界面点击 Run workflow，可按需勾选打包格式
- **标签触发**：推送任意标签时自动运行，并构建全部四种格式

### 工作流参数（仅手动触发时生效）

| 参数              | 说明                                              | 默认值 |
| ----------------- | ------------------------------------------------- | ------ |
| `aseprite_tag`    | Aseprite版本（如v1.3.2，留空使用上游最新release） | 空     |
| `package_tarball` | 是否将tar.xz加入Release草稿                       | true   |
| `package_deb`     | 是否构建deb包                                     | true   |
| `package_arch`    | 是否构建Arch包                                    | true   |
| `package_rpm`     | 是否构建RPM包                                     | true   |

### 构建流程

工作流由 5 个串行与并行的 job 组成：

1. **build-aseprite**：解析上游 Aseprite 与 Skia（`m124`）版本元数据，按缓存命中情况复用或下载预编译 Skia 库并拉取源码；获取官方 `aseprite/strings` 中的 `zh_Hans.ini` 放入 `data/strings/`，并将 `data/pref.xml` 默认语言设为 `zh_Hans`；随后启用 `ccache` 并使用 Clang（libstdc++）+ CMake + Ninja 完成编译，strip 后复制 `data/`、`LICENSE` 和 `aseprite.desktop` 生成发布目录，最终打包为 `aseprite-<tag>-linux-x64.tar.xz`（同时作为后续打包任务的输入）
2. **package-deb**：基于 tar.xz，使用 `dpkg-shlibdeps` 解析运行时依赖并通过 `dpkg-deb` 生成 `.deb`
3. **package-arch**（在 `archlinux:base-devel` 容器中）：基于 tar.xz 生成 `PKGBUILD` 并执行 `makepkg` 产出 `.pkg.tar.zst`
4. **package-rpm**（在 `fedora:latest` 容器中）：基于 tar.xz 生成 `.spec` 并执行 `rpmbuild` 产出 `.rpm`
5. **publish-draft-release**：汇总所有构建产物，创建 GitHub Releases 草稿（不公开、非 latest）；当 `package_tarball=false` 时不上传 tar.xz

> **提示**：Actions 中间产物（Artifacts）仅保留 1 天（`retention-days: 1`），请从 Releases 草稿下载构建产物。

### 发布命名

- Release tag: `aseprite-<aseprite_tag>-linux-x64`
- Release name: `Aseprite <aseprite_tag> for Linux (x64)`
- 始终以草稿形式创建，不会自动发布或标记为 latest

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
./aseprite --version                     # 二进制版本
dpkg -I ./aseprite_*.deb                 # deb包信息
rpm -qip ./aseprite-*.x86_64.rpm         # RPM包信息
pacman -Qip ./aseprite-bin-*.pkg.tar.zst # Arch包信息
```

### Q: 如何自动化构建（如每周）？

修改 `.github/workflows/aseprite-build-deploy.yml`，在 `on:` 下增加 `schedule`：

```yaml
on:
  push:
    tags:
      - "*"
  schedule:
    - cron: "0 0 * * 0" # 每周日0点
  workflow_dispatch:
```

注意：`schedule` 触发时不会传入 `workflow_dispatch` 的 inputs，工作流会按默认行为构建全部四种格式。

## 相关链接

- [Aseprite 官方网站](https://www.aseprite.org/)
- [Aseprite GitHub 仓库](https://github.com/aseprite/aseprite)
- [Skia 图形库](https://github.com/aseprite/skia)
- [GitHub Actions 文档](https://docs.github.com/en/actions)
- [Aseprite EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt)

---

_最后更新: 2026-11-27_
_请严格遵守使用限制，尊重软件版权和许可条款_
