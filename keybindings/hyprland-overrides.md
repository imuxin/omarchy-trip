# Hyprland 快捷键覆盖（Cmd/Ctrl 与截图）

配置文件：`~/.config/hypr/bindings.lua`

> 说明：在 Omarchy 中，`SUPER` 对应 Mac 键盘布局下的 `Cmd` 键。个人快捷键覆盖统一放在 `~/.config/hypr/bindings.lua`，先 `hl.unbind(...)` 解除默认绑定，再 `o.bind(...)` 重新绑定。

## 1. 互换 `Cmd/Super + Space` 与 `Ctrl + Space`

### Omarchy 默认行为
- `SUPER + SPACE`：打开 Omarchy 菜单 / 启动器。
- `CTRL + SPACE`：用于终端复用器前缀或直通输入法（参见 `/usr/share/omarchy/default/hypr/bindings/input-method.lua`）。

### 自定义覆盖
为了贴合 macOS 使用习惯（`Cmd + Space` 切换输入法，`Ctrl + Space` 呼出 Omarchy 菜单）：

```lua
-- Swap Cmd/Super+Space (Omarchy menu) and Ctrl+Space (input method).
hl.unbind("SUPER + SPACE")
hl.unbind("CTRL + SPACE")
o.bind("SUPER + SPACE", "Toggle input method", "fcitx5-remote -t")
o.bind("CTRL + SPACE", "Omarchy menu", "omarchy-menu toggle")
```

## 2. 释放 `Cmd/Super + K`（将快捷键速查移至 `Ctrl + K`）

### Omarchy 默认行为
- `/usr/share/omarchy/default/hypr/bindings/utilities.lua` 默认将 `SUPER + K` 绑定到 `omarchy-menu-keybindings`（快捷键速查面板）。

### 自定义覆盖
为让终端应用（如 Foot）能够接收到 `Cmd + K` 来清除终端上下文/屏幕，将 Hyprland 的快捷键速查改为 `Ctrl + K`：

```lua
-- Move the keybindings menu from Cmd/Super+K to Ctrl+K.
hl.unbind("SUPER + K")
hl.unbind("CTRL + K")
o.bind("CTRL + K", "Keybindings", "omarchy-menu-keybindings")
```

## 3. 截图：复制或保存

Omarchy 默认使用 `PRINT` 和 `SUPER + CTRL + ALT + C` 截图；本机的 `omasnap` 默认会保存并复制截图。下面的覆盖用 `PRINT` 或 `SUPER + SHIFT + 2` 只复制截图，用 `SUPER + SHIFT + 3` 保存截图。`copy` 和 `save` 模式均不打开截图后的预览或标注界面。

```lua
hl.unbind("PRINT")
hl.unbind("SUPER + CTRL + ALT + C")
hl.unbind("SUPER + SHIFT + 2")
hl.unbind("SUPER + SHIFT + code:11")
hl.unbind("SUPER + SHIFT + 3")
hl.unbind("SUPER + SHIFT + code:12")
o.bind("PRINT", "Copy screenshot", "omarchy-capture-screenshot copy")
o.bind("SUPER + SHIFT + 2", "Copy screenshot", "omarchy-capture-screenshot copy")
o.bind("SUPER + SHIFT + 3", "Save screenshot", "omarchy-capture-screenshot save")
```

默认的 `SUPER + SHIFT + 2/3` 用于将窗口移到工作区 2/3，底层分别以物理按键 `code:11/12` 绑定，因此也要解除这些绑定；改成截图后，原窗口移动快捷键不再生效。取消这些个人覆盖并重新加载，即可恢复 Omarchy 默认绑定。

## 生效与排查

修改后运行 `hyprctl reload` 重新加载配置。

- 查看当前生效的快捷键列表：

  ```bash
  omarchy menu keybindings --print
  ```

- 终端侧对 `Cmd + K` 的清屏映射见：[Foot 终端配置](terminal-foot.md)。
