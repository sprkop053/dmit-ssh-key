# SSH Key 登录 DMIT VPS 完整教程——告别密码，一次配置永久省心

如果你刚买了 DMIT 的 VPS，还在用密码 SSH 登录——停一下。密码登录不是不能用，但每次输密码、担心暴力破解、日志里一堆失败尝试……这些都可以一次性解决。配好 SSH Key，之后登录就是一条命令的事。

我自己第一次配的时候踩了个坑：Key 上传完发现还是要输密码，折腾了半小时才发现是 `authorized_keys` 权限没设对。下面把完整流程写清楚，包括这个坑。

---

## 为什么要用 SSH Key 而不是密码

密码登录最大的问题不是麻烦，是暴露面太大。只要你的 VPS 有公网 IP，每天都会有自动化脚本在扫 22 端口、尝试常见密码组合。Key 认证直接把这条路堵死——没有私钥，连尝试的机会都没有。

另一个原因是效率。配好之后，`ssh root@你的IP` 直接进，不用记密码，不用担心密码泄露，团队协作时也可以把公钥分发给不同成员而不用共享密码。

---

## 第一步：生成 SSH Key 对

### Windows 用户

Windows 10/11 自带 OpenSSH，直接在 PowerShell 或命令提示符里跑：

bash
ssh-keygen -t ed25519 -C "your_email@example.com"


`ed25519` 是目前推荐的算法，比 RSA 4096 更短、更快、安全性相当。如果你的系统比较老不支持 ed25519，换成：

bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"


运行后会问你保存路径，直接回车用默认路径（`C:\Users\你的用户名\.ssh\id_ed25519`）就行。然后会让你设 passphrase——可以设也可以留空，留空的话登录时完全不用输任何东西。

生成完会有两个文件：
- `id_ed25519`：私钥，**绝对不要给任何人**
- `id_ed25519.pub`：公钥，这个要上传到服务器

### macOS / Linux 用户

终端直接跑同样的命令：

bash
ssh-keygen -t ed25519 -C "your_email@example.com"


默认保存在 `~/.ssh/id_ed25519`。

---

## 第二步：把公钥上传到 DMIT VPS

### 方法一：用 ssh-copy-id（最省事）

macOS 和 Linux 直接用这个命令，一步到位：

bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@你的VPS_IP


输一次密码，公钥就写进去了。之后再 `ssh root@你的VPS_IP` 就不用密码了。

### 方法二：手动上传（Windows 或 ssh-copy-id 不可用时）

先用密码登录 VPS，然后：

bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys


把你本地 `id_ed25519.pub` 的内容粘贴进去，保存退出（Ctrl+X → Y → Enter）。

然后设权限——这一步很多人漏掉，漏掉了 Key 认证就是不生效：

bash
chmod 600 ~/.ssh/authorized_keys


### 方法三：通过 DMIT 控制面板

DMIT 的客户端后台支持在开机时注入 SSH 公钥。进后台 → 对应 VPS 的管理页面 → 找到「SSH Keys」或「重装系统」选项，可以在重装时直接把公钥写入。适合刚买机器还没配置过的情况。

[👉 登录 DMIT 后台管理你的 VPS 和 SSH Key设置](https://www.dmit.io/aff.php?aff=13832)

---

## 第三步：验证 Key 登录是否生效

新开一个终端窗口（不要关掉当前已登录的窗口，万一出问题还能补救），测试：

bash
ssh -i ~/.ssh/id_ed25519 root@你的VPS_IP


如果直接进去了，没有要求输密码——成了。

如果还是要输密码，大概率是这几个原因：

1. `authorized_keys` 权限不对（回去检查 `chmod 600`）
2. `~/.ssh` 目录权限不对（应该是 `chmod 700`）
3. 公钥粘贴时换行了或者格式乱了（重新粘贴，确保是一整行）
4. SELinux 或 AppArmor 限制（比较少见，CentOS 系统上偶尔遇到）

---

## 第四步：禁用密码登录（可选但推荐）

确认 Key 登录没问题之后，可以把密码登录关掉，彻底堵死暴力破解：

bash
nano /etc/ssh/sshd_config


找到这几行，改成：


PasswordAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys


保存后重启 SSH 服务：

bash
# Debian/Ubuntu
systemctl restart ssh

# CentOS/Rocky
systemctl restart sshd


**重要**：改完之前不要关掉当前的 SSH 连接，先用新窗口测试能不能登进去，确认没问题再关。不然把自己锁在外面就只能用 DMIT 的 VNC 控制台救场了。

---

## 第五步：多台设备或多个 Key 的管理

如果你有多台电脑需要登录同一台 VPS，把每台电脑的公钥都追加到 `authorized_keys` 里就行，每个公钥占一行：

bash
echo "第二台电脑的公钥内容" >> ~/.ssh/authorized_keys


如果你管理多台 VPS，本地可以用 `~/.ssh/config` 文件简化登录：


Host dmit-hk
    HostName 你的VPS_IP
    User root
    IdentityFile ~/.ssh/id_ed25519
    Port 22


配好之后直接 `ssh dmit-hk` 就能登录，不用每次输 IP 和指定 Key 文件。

---

## DMIT 当前在售套餐一览

DMIT 主要面向需要优质线路的用户，CN2 GIA、软银、CMIN2 等线路都有覆盖，节点集中在香港、洛杉矶、东京等地。以下是当前主要套餐方向：

| 套餐系列 | 核心定位 | 线路特点 | 起步价格 | 行动按钮 |
| ------ | --------- | --------- | --- | --- |
| PVM.HKG（香港） | 香港节点，低延迟 | CN2 GIA / 软银 Premium | 按配置浮动 | [ 查看香港套餐当前配置与价格](https://www.dmit.io/aff.php?aff=13832) |
| PVM.LAX（洛杉矶） | 美西节点，大带宽 | CN2 GIA / CMIN2 | 按配置浮动 | [ 查看洛杉矶套餐当前配置与价格](https://www.dmit.io/aff.php?aff=13832) |
| PVM.TYO（东京） | 日本节点，低延迟 | 软银 Premium | 按配置浮动 | [ 查看东京套餐当前配置与价格](https://www.dmit.io/aff.php?aff=13832) |
| Eyeball 系列 | 入门价位，家宽混合 | 普通线路 | 较低 | [ 查看 Eyeball 系列入门套餐](https://www.dmit.io/aff.php?aff=13832) |
| Premium 系列 | 高端线路，稳定优先 | CN2 GIA / 软银顶级 | 较高 | [ 查看 Premium 系列全部方案](https://www.dmit.io/aff.php?aff=13832) |

具体配置（CPU 核数、内存、硬盘、月流量）和实时价格以官网为准，DMIT 会定期调整套餐，直接进官网看最准确。

[👉 进 DMIT 官网看全部在售套餐和实时报价](https://www.dmit.io/aff.php?aff=13832)

---

## 常见问题

### SSH Key 上传后还是要输密码，怎么排查？

先检查权限：`~/.ssh` 目录必须是 700，`authorized_keys` 文件必须是 600，所有者必须是你登录的用户。然后看 `/etc/ssh/sshd_config` 里 `PubkeyAuthentication` 是不是 `yes`。还不行的话跑 `ssh -v root@IP` 看详细日志，错误信息会告诉你卡在哪一步。

### ed25519 和 RSA 选哪个？

新机器直接用 ed25519，密钥更短、生成更快、安全性不比 RSA 4096 差。只有在对接一些老旧系统（比如某些网络设备或老版本 OpenSSH）时才需要退回 RSA。

### DMIT VPS 默认开放 22 端口吗？

默认开放。如果你改了 SSH 端口（比如改成 2222），记得在 `~/.ssh/config` 里加 `Port 2222`，或者登录时用 `ssh -p 2222 root@IP`。

### 私钥丢了怎么办？

私钥丢了就只能用 DMIT 控制台的 VNC 功能登进去，手动删掉 `authorized_keys` 里对应的公钥，重新生成一对新的 Key 再上传。所以私钥要备份好，放在密码管理器或加密存储里。

### 可以给不同用户设置不同的 SSH Key 吗？

可以。每个系统用户都有自己的 `~/.ssh/authorized_keys`，往对应用户的文件里写公钥就行。root 用户的在`/root/.ssh/authorized_keys`，普通用户的在 `/home/用户名/.ssh/authorized_keys`。

### DMIT 支持哪些操作系统镜像？

Debian、Ubuntu、CentOS、Rocky Linux 这些主流发行版都有，部分节点还提供 Windows。具体可选镜像在购买或重装时的下拉菜单里看。

---

配好 SSH Key 这件事，前后大概 10 分钟。之后每次登录都是秒进，再也不用担心密码被爆破，日志也干净很多。如果你还没有 DMIT 的机器，香港 CN2 GIA 和洛杉矶 CMIN2 是目前性价比比较高的两个方向，具体选哪档看你的流量需求和预算。

[👉 直接进 DMIT 官网选套餐，当前价格和库存实时更新](https://www.dmit.io/aff.php?aff=13832)
