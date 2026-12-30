# Codex 远程控制

用 iPhone 上的 ChatGPT 操作 Linux 服务器里的 Codex。服务器负责运行任务，手机可以查看进度、追加指令和审批操作。

## 重启 Linux 服务器

先确认运行中的任务可以中断，再通过 SSH 登录服务器。把 `my-server` 换成自己的 SSH 别名。

```bash
ssh my-server
sudo systemctl reboot
```

重启会断开 SSH。等服务器恢复后，重新执行 `ssh my-server`。后续命令都在服务器上用运行 Codex 的同一账号执行。

如果只需要重启 Codex，直接跳到[重启 Codex 服务](#restart-codex)。

## 使用服务器上的代理

如果服务器需要代理才能访问 OpenAI，先确认已有代理在重启后恢复运行。下面假设本机 HTTP 代理监听 7890 端口，请按实际配置修改。

```bash
export http_proxy=http://127.0.0.1:7890
export https_proxy="$http_proxy"
export no_proxy=localhost,127.0.0.1,::1
export HTTP_PROXY="$http_proxy" HTTPS_PROXY="$https_proxy" NO_PROXY="$no_proxy"
curl -IsS --max-time 10 https://chatgpt.com/
```

查看最后一条 HTTP 状态行。超时或连接被拒绝时，先检查代理进程和端口。403 表示访问受限，还需通过下面的登录和配对确认服务可用。

## 登录 ChatGPT

```bash
codex login status
```

首次登录或需要切换到手机使用的 ChatGPT 账号时，在服务器执行：

```bash
codex login --device-auth
```

在手机或电脑浏览器打开终端显示的网址，用目标账号登录并输入设备码。回到终端执行 `codex login status`，确认已通过 ChatGPT 登录。

## 重启 Codex 服务 :id=restart-codex

如果 Codex 由 systemd 用户服务管理，先把当前 SSH 会话的代理变量传给服务管理器。该设置也会影响随后启动的其他用户服务，服务器重启后需重新设置。

```bash
systemctl --user import-environment http_proxy https_proxy no_proxy HTTP_PROXY HTTPS_PROXY NO_PROXY
```

已有持久代理配置时，可直接执行：

```bash
codex app-server daemon restart
codex app-server daemon version
```

检查输出中运行中的 app-server 版本。如果 SSH 退出后服务就停止，可用 `loginctl show-user "$USER" -p Linger` 检查用户服务是否允许在退出后继续运行。

## 开启远程控制

```bash
codex app-server daemon enable-remote-control
codex remote-control pair
```

第一条命令为当前服务和以后启动的服务开启远程控制。第二条生成短时有效的配对码。只在自己的设备上输入，过期后重新执行第二条即可。

## 用 iPhone 连接

1. 更新并打开 ChatGPT App，登录与服务器相同的账号，选择同一工作区。
2. 从侧边栏进入 Codex，打开主机选择菜单。若服务器已在线，直接选中它。
3. 若界面提供手动配对，选择添加计算机并输入刚生成的配对码。登录时的设备码只用于账号授权。
4. 选择服务器上的项目，发送「运行 `pwd` 并返回结果」，核对路径是否为预期的项目目录。

远程控制仍是实验性功能。若手机没有配对入口，先检查工作区是否开放远程连接。官方移动端指南目前列出的电脑平台为 macOS 和 Windows，Linux CLI 能生成配对码也不能保证当前 App 支持连接。

需要关闭远程控制时，在服务器执行：

```bash
codex app-server daemon disable-remote-control
```

参考：[Codex 移动端指南](https://learn.chatgpt.com/docs/mobile) · [CLI 登录方式](https://developers.openai.com/codex/auth)
