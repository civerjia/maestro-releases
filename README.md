# Maestro

在一个网页里管理多台电脑上的 AI 编程会话：Claude Code、Codex、Antigravity（`agy`）和 MiniMax Code。电脑和手机都能用。

这个仓库只发布安装包，不含源代码。

## 为什么做它

同时开着十几个 AI 会话时，麻烦往往不在 AI 本身：它们散在不同的机器和终端窗口里，有的早就做完了，有的停在一个等您批准的问题上，离开电脑就看不到也管不了。Maestro 解决的就是这件事：

- **一处看全**：所有机器、所有会话的状态在同一个列表里，谁在工作、谁在等您，一眼可见。
- **用您已有的工具**：Maestro 不替代这些命令行工具，而是调用本机已经登录好的命令行工具，沿用它们自己的账号、设置和沙箱。
- **数据留在自己的机器上**：Maestro 运行在您的电脑上，没有中间服务器，也不收集使用数据。对话仍由各工具按它们自己的方式与各家服务通信。
- **由您决定**：需要批准的操作逐条显示，由您点同意或拒绝；会自己动手的功能默认关闭，并且有上限。

## 功能

**会话**
- 新建会话，或者接着用以前在命令行里开的会话；空闲的终端会话可以转到网页里继续。
- 对话里直接显示工具调用、文件改动、图片、公式和图表。
- 在网页里批准操作、回答 AI 的提问；AI 忙的时候消息可以排队，也可以定时发送。
- 批量修改会话的模型，分别设置各工具的默认思考强度。
- AI 可以请您开一个新会话接手一部分工作，每次都由您确认。

**自动推进**（默认关闭）
- AI 每次停下时，由另一个模型判断进展，并发出具体的下一步。做完、需要您决定、多次失败或到了上限时停下。

**工作区**
- 浏览和编辑文件，查看 Git 改动和提交历史，预览图片、Markdown 和 3D 模型。
- 在网页里使用终端（需要 tmux，Windows 上不可用）。

**多台机器**
- 通过 [Tailscale](https://tailscale.com) 自动找到您其他电脑上的 Maestro，在同一个页面里管理；手机也从这里访问。
- 不同会话里的 AI 可以互相发消息、交接工作，跨机器也行。

**安全**
- 默认只有本机能打开页面；用终端和修改文件前要输入[解锁密码](#设置解锁密码)。

## 安装

1. 先安装并登录至少一个 AI 命令行工具：Claude Code、Codex、Antigravity 或 MiniMax Code。Kimi Code、Qwen Code、CodeBuddy、Qoder、Grok Build、iFlow 和 DeepSeek Harness 装好后也会出现，但还没有用登录后的账号试过。
2. 打开 [Releases](https://github.com/civerjia/maestro-releases/releases/latest)，在 Assets 里下载自己系统的安装包：

   | 系统 | 文件 | 启动 |
   |---|---|---|
   | Windows 10 / 11（64 位） | `win-x64.zip` | 双击 `Maestro.cmd` |
   | Apple 芯片的 Mac | `mac-arm64.zip` | 右键 `Maestro.command`，选“打开” |
   | Linux（x86-64，Ubuntu 20.04、Debian 10、RHEL 8 及以后） | `linux-x64.tar.gz` | 在终端里运行 `./Maestro.sh` |

3. 第一次启动会问四项设置。第一项是**解锁密码，建议当时就设好**，跳过的话很多功能用不了；其余三项可以直接回车跳过。之后打开 <http://127.0.0.1:7331>。

不需要另装 Node.js。更详细的说明在安装包的 `README.txt` 里。

### 设置解锁密码

解锁密码由您自己定，至少 6 位，6 位数字也可以。它不是电脑的登录密码，用来防止 AI 或别人误操作。没有设置时，下面这些功能用不了：

- 在网页里使用终端，或者在输入框里用 `!` 运行命令；
- 在网页里编辑文件；
- 查看或传送项目以外的文件。

**安装时跳过了，或者忘记了密码**：在安装 Maestro 的那台电脑上，打开 Maestro 文件夹，再运行一次设置程序。

| 系统 | 设置程序 |
|---|---|
| Windows | 双击 `Maestro-Setup.cmd` |
| Mac | 右键 `Maestro-Setup.command`，选“打开” |
| Linux | 在终端里运行 `./Maestro-Setup.sh` |

第一个问题就是解锁密码：输入两次，输入时屏幕上不显示。看到“已设置”后就可以关掉窗口，后面的问题不用再回答。密码立即生效，不用重新启动 Maestro；网页上如果正停在“需要解锁密码”的提示，点“已设置，继续”。

**记得原来的密码，只是想换一个**：在网页的“设置 → 工作区与系统 → 解锁密码”里修改。第一次设置不能在网页里做，只能在那台电脑上做，这样别人打开网页也不能替您设密码。

有多台电脑时，只要其中一台设过密码，“机器”列表里没有自己密码的其他电脑也用这一个。

### 用手机或其他电脑打开（Tailscale）

[Tailscale](https://tailscale.com) 把您自己的设备连成一个私有网络，不用公网地址，也不用改路由器，个人可以免费使用。

1. 在运行 Maestro 的电脑上[安装 Tailscale](https://tailscale.com/download) 并登录。Linux 安装后运行 `sudo tailscale up`，按提示在浏览器里登录。
2. 在手机或另一台电脑上也安装 Tailscale，**用同一个账号登录**，并保持连接。
3. 运行安装包里的设置程序（Windows 是 `Maestro-Setup.cmd`，Mac 是 `Maestro-Setup.command`，Linux 是 `./Maestro-Setup.sh`），问到“允许 tailnet 里的设备访问吗”时输入 `y`，然后重新启动 Maestro。
4. 在手机的浏览器里打开窗口给出的地址，形如 `http://100.x.y.z:7331`。

自己账号的设备不需要令牌。窗口给出的地址里带有访问令牌，不要发给别人。其他电脑也装了 Maestro 并做过第 3 步时，会自动出现在“机器”列表里，在一个页面里一起管理。

打不开时，先确认两边的 Tailscale 都显示已连接，再确认 Maestro 正在运行；Windows 防火墙询问时，要允许 Node.js 访问网络。

### 让 Tailscale 一直在线

**关闭登录到期。** 登录默认 180 天到期，到期后就连不上了。要长期使用，打开 [Tailscale 管理网页的 Machines 一栏](https://console.tailscale.com/admin/machines)，在这台电脑那一行右侧的菜单里选 **Disable key expiry**。每台设备各自有到期时间。

**电脑重启以后**，各系统不一样：

| 系统 | 没有人登录时能不能连上 | 怎么做 |
|---|---|---|
| Windows | 默认不能 | 右键点任务栏的 Tailscale 图标，在 Preferences 里选 **Run unattended** |
| Mac，装的是 Tailscale 应用 | 不能，App Store 版和官网版都一样 | 平时有人用就可以，在它的设置里打开登录后自动启动；没人看管的 Mac 改用命令行版 |
| Mac，装的是命令行版 | 能 | 见下面 |
| Linux | 能，是系统服务 | 不用设置 |

Mac 命令行版没有图形界面，适合熟悉终端的人。先退出并删除 Tailscale 应用，装好 [Homebrew](https://brew.sh)，再依次运行：

```bash
brew install --formula tailscale
sudo "$(brew --prefix)/bin/tailscaled" install-system-daemon
sudo tailscale up
sudo tailscale set --operator=$USER
```

换过之后再运行一次 Maestro 的设置程序。打开了“文件保险箱”的 Mac，重启后仍要先在本机输入一次密码。

Maestro 自己也要能在重启后启动，见下面一节。

### 登录后自动启动

默认关闭。打开后，每次登录这台电脑，Maestro 就在后台自动运行，没有窗口，意外退出时会自动重新启动。

- **打开**：在网页的“设置 → 工作区与系统 → Maestro 服务”里打开；或者运行一次设置程序，问到“登录后自动启动 Maestro 吗”时输入 `y`。不需要管理员权限，从下次登录起生效，关闭也在同样的地方。
- **重启和退出**：在后台运行时没有窗口可关，在网页的同一处操作。
- 移动或改名 Maestro 文件夹后，要重新打开一次。
- Linux 服务器没有人登录也要运行时，再执行一次 `sudo loginctl enable-linger $USER`。

### 使用 HTTPS

不开 HTTPS 也能正常使用。浏览器只允许 HTTPS 页面使用麦克风，所以要在手机上用语音输入，就需要打开它。

1. 先完成上面的 Tailscale 设置。
2. 打开 [Tailscale 管理网页的 DNS 一栏](https://console.tailscale.com/admin/dns)，确认 MagicDNS 已启用，在 HTTPS Certificates 处点 **Enable HTTPS**。整个 Tailscale 网络只需要做一次。
3. 只有 Linux 和 Mac 命令行版需要，做过就不用再做：运行一次 `sudo tailscale set --operator=$USER`，允许当前用户取证书。
4. 再运行一次设置程序，问到“同时打开 HTTPS 吗”时输入 `y`，然后重新启动 Maestro。（0.3.9 起会问这一项。）
5. 用域名打开：`https://<机器名>.<tailnet 名>.ts.net:7331`。完整的地址写在网页的“设置 → 交互与通知 → 语音输入”里；没有取到证书时，那里会写明原因。

- 证书由 Tailscale 自动申请和续期，不用购买，也不用在手机上安装。原来的 http 地址照常可用。
- 用 `100.x.y.z` 打开 HTTPS 会有证书警告，请用域名。
- 证书会记入公开的证书记录，别人能查到这台机器的域名，但打不开它。机器名里不要有隐私信息。

## 更新

有新版本时，网页的“设置”会出现红点，点一下即可更新，设置和数据保留；新版本启动不了时会自动换回原来的版本。为此 Maestro 每天向 GitHub 查询一次最新版本，可以在设置文件里关掉。

## 说明

- 每个版本页面里的“Source code”由 GitHub 自动生成，里面只有这份说明。
- Maestro 是独立的工具，与 Anthropic、OpenAI、Google、MiniMax 等厂商没有隶属关系。
