# Codex Cursors

[English](./README.md) &nbsp; · &nbsp; [Русский](./README.ru.md) &nbsp; · &nbsp; **简体中文**

这是一套免费鼠标指针，设计灵感来自 OpenAI Codex 的 Computer Use 功能。每个下载包都包含浅色和深色两套桌面指针主题。

**[在浏览器中试用全部 17 款指针](https://silencen0va.github.io/codex-cursors/)** &nbsp; · &nbsp; [下载 Windows、macOS 或 Linux 版](#下载)

![浅色背景上是白边黑色指针，深色背景上是黑边白色指针。每行最后两个指针分别展示“后台运行”和“忙”的动画效果。](./previews/Cursor-Preview.png)

[预览深色主题](./previews/Dark-Preview.png) &nbsp; · &nbsp; [预览浅色主题](./previews/Light-Preview.png)

## 下载

| 操作系统 | 下载 | 包含内容 | 安装指南 |
| --- | --- | --- | --- |
| Windows 10、11 | [下载 ZIP](https://github.com/silencen0va/codex-cursors/releases/latest/download/Codex-Cursors-Windows-10-11.zip) | 每套主题 17 款指针 | [安装](#windows) |
| Windows 7、8、8.1 | [下载 ZIP](https://github.com/silencen0va/codex-cursors/releases/latest/download/Codex-Cursors-Windows-7-to-8.1.zip) | 每套主题 15 款指针 | [安装](#windows) |
| macOS | [下载 ZIP](https://github.com/silencen0va/codex-cursors/releases/latest/download/Codex-Cursors-macOS.zip) | Mousecape 主题，含 1× 和 2× 两种规格 | [安装](#macos) |
| Linux | [下载 TAR.GZ](https://github.com/silencen0va/codex-cursors/releases/latest/download/Codex-Cursors-Linux.tar.gz) | Xcursor 主题，尺寸为 24 到 96 像素 | [安装](#linux) |

[查看最新版本](https://github.com/silencen0va/codex-cursors/releases/latest)

## 许可证

[Codex Cursors 许可证](./LICENSE) 适用于指针图像、动画、主题包和网站的原创代码。你可以直接使用和修改这些内容，无需事先征得许可。分发原版或修改版时，必须免费提供并注明 **Codex Cursors by silencen0va**。保留压缩包内的 `LICENSE.txt` 即可满足署名要求。

可以将指针打包到免费应用中。不得出售指针，也不得将其纳入付费应用、付费套装或订阅服务。

上述条款适用于 [v1.0.1 版本](https://github.com/silencen0va/codex-cursors/releases/tag/v1.0.1)。如果你此前已按 MIT-0 许可证获得副本，你仍保留该许可证授予的权利。

网站使用的 Inter 字体遵循 [SIL Open Font License 1.1](./docs/assets/Inter-LICENSE.txt)。

## Windows

1. 完整解压 ZIP 文件。要使用黑色指针，请打开 **Dark** 文件夹。要使用白色指针，请打开 **Light** 文件夹。Windows 7、8 和 8.1 版的文件夹名称中还带有 `Legacy`。
2. 右键单击 `Install.inf`，选择 **安装**。在 Windows 11 上，你可能需要先选择 **显示更多选项**。
3. 按 <kbd>Win</kbd> + <kbd>R</kbd>，输入 `main.cpl`，然后按 <kbd>Enter</kbd>。
4. 切换到 **指针** 选项卡，在 **方案** 下拉列表中选择刚安装的方案，然后单击 **应用**。

如果想同时安装两套方案，在另一个文件夹中重复第 2 步即可。你可以在 **指针** 选项卡中切换这两套方案，也可以恢复之前的方案。

## macOS

1. 安装与你的 Mac 兼容的 [Mousecape](https://github.com/alexzielenski/Mousecape/releases) 版本。
2. 解压 ZIP 文件，用 Mousecape 打开 `Computer Use Dark.cape` 或 `Computer Use Light.cape`。
3. 在 Mousecape 的主题库中，右键单击导入的主题，选择 **Apply**（应用）。

两套主题都包含了 [macOS 26 新增的指针名称](https://github.com/alexzielenski/Mousecape/issues/287)。实际支持情况取决于 Mousecape 的构建版本和 macOS 版本。部分应用会自行绘制指针。

## Linux

请在 X11 环境或支持 Xcursor 主题的 Wayland 桌面环境中使用 [Xcursor](https://xorg.freedesktop.org/releases/X11R7.5/doc/man/man3/Xcursor.3.html) 软件包。在保存压缩包的目录中运行以下命令。

```sh
mkdir -p "$HOME/.icons"
tar -xzf Codex-Cursors-Linux.tar.gz -C "$HOME/.icons"
```

在桌面环境的指针设置中选择 **Computer Use Dark** 或 **Computer Use Light**。如果使用 GNOME，请在 GNOME 优化（Tweaks）中打开 **外观**。如果使用 KDE Plasma，请在系统设置中搜索 [光标](https://docs.kde.org/stable_kf6/en/plasma-workspace/kcontrol/cursortheme/)。如果某个应用仍显示旧指针，请重启该应用。

如果你使用的合成器通过目录名识别主题，请将 `XCURSOR_THEME` 设为 `Computer-Use-Dark` 或 `Computer-Use-Light`。

## 兼容性测试

在 Windows 11 上，两个 Windows 安装包中的指针均可正常加载，动画帧也能正常显示。macOS 和 Linux 版已通过文件和动画帧检查。在 macOS、Linux 和早期版本的 Windows 上，实际安装情况仍有待测试。
