# 在 Omarchy 本地编译安装 Clash Nyanpasu

2026-11-25 在 Omarchy x86_64 上从 `/home/muxin/Work/clash-nyanpasu` 当前检出构建了 Clash Nyanpasu 2.0.1，并将生成的 Deb 内容重新打包为 pacman 可管理的 `clash-nyanpasu-local`。桌面程序和配套 CLI 从源码编译；代理核心由项目准备脚本下载，并非全部从源码编译。

## 构建

下面是当时使用的流程；工具链版本、子模块、系统依赖和构建脚本以后可能变化，先以所检出版本的项目说明、`rust-toolchain.toml` 和 `package.json` 为准。

1. 准备项目指定的 Node.js、pnpm 和 Rust 工具链，以及项目要求的 Linux 构建工具和 GTK/WebKit 开发库。当时使用 pnpm 12.23.0、Rust `nightly-2026-11-25`，并补装了 `cmake`、`patchelf`、`xdotool`；图形依赖包括 `gtk3`、`webkit2gtk-4.1` 和 `libayatana-appindicator`。确保 `cargo` 和项目指定版本的 `pnpm` 在 PATH 中。
2. 在仓库根目录初始化构建所需子模块、安装依赖并准备资源：

   ```bash
   git submodule update --init --recursive
   pnpm install --frozen-lockfile
   pnpm run prepare:check
   pnpm run generate:credits
   ```

   `prepare:check` 会准备代理核心、服务程序和配套 CLI；生成许可清单还需要项目指定版本的 `cargo-about`。首次下载和编译耗时较长。当时 Linux 构建只需要相关运行时子模块，完整递归初始化还会下载较大的 Windows 依赖。
3. 生成 Deb 包：

   ```bash
   pnpm run tauri build --bundles deb --config '{"bundle":{"createUpdaterArtifacts":false}}'
   ```

   当时产物为 `backend/target/release/bundle/deb/Clash Nyanpasu_2.0.1_amd64.deb`。发布版启用链接时优化，最终链接可能长时间没有新输出。

## 转为 Arch 包并安装

这是针对当时 2.0.1 Deb 内容的本地封装，并非通用的源码 PKGBUILD。新版本需先检查 Deb 文件布局、依赖、桌面入口和可能的文件冲突，调整版本和路径后再使用。

```bash
mkdir -p /tmp/nyanpasu-local-package
bsdtar -xf 'backend/target/release/bundle/deb/Clash Nyanpasu_2.0.1_amd64.deb' -C /tmp/nyanpasu-local-package
bsdtar -tf /tmp/nyanpasu-local-package/data.tar.gz
```

在 `/tmp/nyanpasu-local-package/PKGBUILD` 中写入：

```bash
pkgname=clash-nyanpasu-local
pkgver=2.0.1
pkgrel=1
pkgdesc='Clash Nyanpasu desktop client (locally built)'
arch=('x86_64')
url='https://github.com/libnyanpasu/clash-nyanpasu'
license=('GPL-3.0-only')
depends=('gtk3' 'webkit2gtk-4.1' 'libayatana-appindicator')
options=('!strip')

package() {
  bsdtar -xf "$startdir/data.tar.gz" -C "$pkgdir"
  local size
  for size in '32x32' '128x128' '256x256@2'; do
    mv "$pkgdir/usr/share/icons/hicolor/$size/apps/Clash Nyanpasu.png" \
      "$pkgdir/usr/share/icons/hicolor/$size/apps/clash-nyanpasu.png"
  done
  sed -i 's/^Icon=Clash Nyanpasu$/Icon=clash-nyanpasu/' \
    "$pkgdir/usr/share/applications/Clash Nyanpasu.desktop"
}
```

重命名图标并同步桌面入口，方便桌面环境按图标名查找。然后构建和安装：

```bash
makepkg --dir /tmp/nyanpasu-local-package --nodeps --noconfirm
sudo pacman -U /tmp/nyanpasu-local-package/clash-nyanpasu-local-2.0.1-1-x86_64.pkg.tar.zst
pacman -Qk clash-nyanpasu-local
```

`--nodeps` 跳过构包时依赖检查，安装前应自行确认依赖已安装。卸载使用 `sudo pacman -R clash-nyanpasu-local`。当时包另存于源码树的 `backend/target/release/bundle/arch/`；Hyprland 检测到应用窗口，`pacman -Qk` 检查的 54 个文件均完整。该次安装验证未覆盖订阅和代理连接。

TUN 需要另行配置权限，参见 [Clash TUN 排查](clash-tun.md)。
