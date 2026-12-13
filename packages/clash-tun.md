# Clash Nyanpasu 的 TUN 排查

2026-12-01 在 Omarchy 上排查本地安装的 Clash Nyanpasu 2.0.1：TUN 开关已打开，但最初内核没有权限配置虚拟网卡；修复权限后，流量进入 TUN，却因全局代理组选择 `DIRECT` 而直连。两者需要分别检查。

## 开关已打开，但 TUN 网卡没有创建

当时普通用户运行的 `/usr/bin/mihomo` 在核心日志中报错：

```text
Start TUN listening error: configure tun interface: operation not permitted
```

`ip addr` 没有 TUN 网卡，`getcap /usr/bin/mihomo` 为空，服务模式也未安装或启用。显式使用 `127.0.0.1:7890` 测试代理得到 HTTP 204，说明当时本地代理和所选节点可用，但不代表透明代理已生效。

可先检查：

```bash
ip addr
ip rule
ip route show table all
getcap /usr/bin/mihomo
nyanpasu-service status
```

查看 Clash Nyanpasu 核心日志中的 TUN 报错；服务模式下当时日志位于 `/var/lib/nyanpasu-service/core-runtime/logs/`，非服务模式位于 `~/.config/clash-nyanpasu/runtime/control/logs/`。日志位置和网卡名称随版本及配置变化。

### 让内核获得权限

当时提出两种方式，任选其一；先确认实际使用的内核路径及版本。

- **直接给内核可执行文件授予网络能力**：

  ```bash
  sudo setcap 'cap_net_admin,cap_net_raw,cap_net_bind_service=+ep' /usr/bin/mihomo
  getcap /usr/bin/mihomo
  ```

  随后重启内核并检查 TUN。此权限授予该文件的所有执行者；重新安装或升级覆盖文件后可能需要重新设置。撤销可用 `sudo setcap -r /usr/bin/mihomo`。

- **安装并启用官方服务模式**：当时最终使用了服务模式。下面的路径适用于当时的安装，可根据实际用户和目录调整：

  ```bash
  sudo nyanpasu-service install \
    --user "$USER" \
    --nyanpasu-data-dir "$HOME/.local/share/clash-nyanpasu" \
    --nyanpasu-config-dir "$HOME/.config/clash-nyanpasu" \
    --nyanpasu-app-dir /usr/bin \
    --local-ipc-policy prefer
  sudo nyanpasu-service start
  nyanpasu-service status
  ```

  然后在 Clash Nyanpasu 设置中启用 Service Mode、重启内核并检查网卡和日志。服务模式涉及特权服务；命令参数以所安装版本的 `nyanpasu-service install --help` 为准。当时 Hyprland 没有图形化 polkit 认证代理，GUI 安装可能无法弹出认证窗口，因此使用终端安装。

## TUN 已生效，但访问仍失败

当时 TUN 网卡 `Meta`（`198.18.0.1`）已经出现，直接执行 `curl https://google.com -v` 却在 TLS 握手时报 `unexpected eof while reading`。核心日志显示连接进入 TUN 后走了 `GLOBAL`，而 `GLOBAL` 代理组选的是 `DIRECT`，因此请求实际直连；日志中也出现对应的直连超时。

用户把代理模式从 **GLOBAL** 切回 **Rule** 后，日志显示连接命中 `RuleSet(proxy)` 并走自动选择的节点；随后直接执行 `curl -I https://google.com` 得到 HTTP/2 301。排查过程中没有由助手修改配置。

再次遇到类似情况时：

1. 先用 `ip addr` 和核心日志确认 TUN 网卡创建成功，排除权限错误。
2. 查看核心日志中目标连接命中的模式、规则和代理组；在代理界面检查该组实际选中的出口。
3. 使用规则模式时确认目标命中了预期规则；使用全局模式时确认 `GLOBAL` 组选择了节点，而不是 `DIRECT`。
4. 在不指定显式代理的情况下用 `curl -I https://google.com` 验证，并结合日志确认流量路径。TLS EOF 也可能有其他原因，不能单凭错误文本断定是代理组问题。

当时系统还使用局域网 DNS，配置采用 `redir-host` 与 DNS 劫持；如果权限和规则正确后仍有域名解析或分流问题，再结合实际路由和 DNS 设置排查，不必预先修改 DNS。
