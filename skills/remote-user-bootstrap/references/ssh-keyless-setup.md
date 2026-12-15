# 本机免密登录与 SSH 配置（客户端命令参考）

按 SKILL.md 的执行模式和实际客户端选择对应分支。优先复用已核实的客户端密钥。生成密钥或配置别名前检查冲突，禁止覆盖已有密钥或重复追加同名 Host。代理执行时只读取所需公钥，私钥留在原客户端。首次连接须通过可信渠道核对主机指纹，保留主机密钥校验。

## 1. Windows 本机（PowerShell）

### 关键注意点

- Windows 自带 OpenSSH 客户端，但**没有 `ssh-copy-id` 命令**。
- **PowerShell 5.1 编码陷阱**：不要用 `echo ... >> ~/.ssh/config` 或 `> ~/.ssh/config`，Windows PowerShell 5.1 默认写入 UTF-16LE（带 BOM），会导致 OpenSSH 解析配置失败。使用 `Add-Content -Encoding utf8` 或 `[System.IO.File]::AppendAllText`（UTF-8 无 BOM）。
- 尽量使用 `ed25519` 密钥，若目标旧系统不支持再回退 `rsa -b 4096`。

### 准备 SSH 密钥并读取公钥

```powershell
# 1) 检查 OpenSSH 客户端与现有密钥
ssh -V
Get-ChildItem "$env:USERPROFILE\.ssh" -ErrorAction SilentlyContinue

# 2) 如无可用密钥，生成新密钥（建议按需加 -f 指定独立文件名）
ssh-keygen -t ed25519 -C "<备注，如 username@windows>" -f "$env:USERPROFILE\.ssh\id_ed25519"

# 3) 打印公钥整行内容（复制后粘贴到远端 root 命令的 PUB_KEY 中）
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

按[远端公钥配置](remote-user-setup.md)将这一行公钥写入已核实的普通用户授权文件。

### 写入 Windows `~/.ssh/config`（UTF-8 无 BOM）

```powershell
$sshDir = Join-Path $env:USERPROFILE ".ssh"
New-Item -ItemType Directory -Force -Path $sshDir | Out-Null
$configPath = Join-Path $sshDir "config"

$entry = @"

Host <SSH_ALIAS>
    HostName <HOST>
    Port <PORT>
    User <USERNAME>
    IdentityFile ~/.ssh/<KEY_NAME>
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
"@
# 如需跳板机，在上面块内追加：    ProxyJump <BASTION_ALIAS_OR_USER_HOST>

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
[System.IO.File]::AppendAllText($configPath, $entry.Replace("`r`n", "`n"), $utf8NoBom)
```

### 私钥权限异常修复（仅在 SSH 提示 `UNPROTECTED PRIVATE KEY FILE` 时使用）

```powershell
$keyPath = "$env:USERPROFILE\.ssh\<KEY_NAME>"
icacls $keyPath /inheritance:r
icacls $keyPath /grant:r "$($env:USERNAME):(R)"
```

---

## 2. WSL（以及 Windows + WSL 双端共用）

### 关键注意点

- **绝对不要直接把 SSH 私钥指向 `/mnt/c/Users/<WinUser>/.ssh/...`**：WSL 挂载的 Windows 分区默认权限常为 `0777`，OpenSSH 会直接报错 `Permissions 0777 ... are too open` 并拒绝使用该私钥。
- 正确做法是把密钥保存在 WSL 内部的 Linux 文件系统 `~/.ssh/` 下，并设 `700` / `600` 权限。
- 如果用户 **Windows 和 WSL 两端都需要免密登录**，默认分别使用两端密钥。
  - 用户明确要求共用现有 Windows 密钥时，由用户按下文在自己的两个本机环境间处理。
  - **两端独立密钥**：Windows 与 WSL 各自生成一对密钥，将两份 `.pub` 公钥都追加到远端 `$USER_HOME/.ssh/authorized_keys`。

### 情况 2A：在 WSL 内新生成密钥

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "<备注，如 username@wsl>" -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

### 情况 2B：在 WSL 内复用 Windows 已有密钥（复制并修权限）

```bash
WIN_USER='<Windows用户名>'
KEY_NAME='<密钥文件名，如 id_ed25519>'

mkdir -p ~/.ssh && chmod 700 ~/.ssh
cp -n "/mnt/c/Users/${WIN_USER}/.ssh/${KEY_NAME}" "$HOME/.ssh/${KEY_NAME}"
cp -n "/mnt/c/Users/${WIN_USER}/.ssh/${KEY_NAME}.pub" "$HOME/.ssh/${KEY_NAME}.pub"
chmod 600 "$HOME/.ssh/${KEY_NAME}"
chmod 644 "$HOME/.ssh/${KEY_NAME}.pub"
cat "$HOME/.ssh/${KEY_NAME}.pub"
```

### 写入 WSL `~/.ssh/config`

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
touch ~/.ssh/config && chmod 600 ~/.ssh/config

cat <<'EOF' >> ~/.ssh/config

Host <SSH_ALIAS>
    HostName <HOST>
    Port <PORT>
    User <USERNAME>
    IdentityFile ~/.ssh/<KEY_NAME>
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
EOF
# 如需跳板机，在上面块内追加：    ProxyJump <BASTION_ALIAS_OR_USER_HOST>
```

---

## 3. 原生 Linux / macOS / Windows Git Bash

```bash
# 1) 检查或生成密钥
ls -la ~/.ssh 2>/dev/null || true
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "<备注>" -f ~/.ssh/id_ed25519

# 2) 打印公钥整行内容（写入目标普通用户授权文件）
cat ~/.ssh/id_ed25519.pub
```

写入 `~/.ssh/config` 与上面 WSL 段落一致（macOS 若希望把密钥口令托管到钥匙串，可按需在对应 `Host` 块中增加 `AddKeysToAgent yes` 与 `UseKeychain yes`）。

---

## 4. 从本机验证普通用户免密登录

结束 root 初始化会话后，以普通用户从实际客户端重新直连。下例将 `<TARGET>` 换成 `<普通用户名>@<已核实的主机或别名>`，按需增加端口、指定密钥和跳板选项。Windows PowerShell 下每条 SSH 命令保持为一行。

```bash
ssh -S none -o BatchMode=yes -o PreferredAuthentications=publickey -o StrictHostKeyChecking=yes -o ConnectTimeout=10 <TARGET> 'test "$(id -u)" -ne 0 && id && id -nG && pwd && test -w "$HOME"'
```

核对成功退出、用户名、非零 UID、实际家目录和新会话中的 `sudo`（或已确认的等效组）、`docker`、各设备组。组名以当前会话的 `id -nG` 为准。任一项不符，停止该机后续操作并排查。核对通过后用同一普通用户入口做只读验证。

```bash
ssh -S none -o BatchMode=yes -o PreferredAuthentications=publickey -o StrictHostKeyChecking=yes <TARGET> 'test "$(id -u)" -ne 0 && docker info >/dev/null'
ssh -S none -o BatchMode=yes -o PreferredAuthentications=publickey -o StrictHostKeyChecking=yes <TARGET> 'test "$(id -u)" -ne 0 && npu-smi info'
```

非 NPU 场景仅验证已请求的权限。要求 Windows 和 WSL 双端登录时，两端分别验证。记录各项结果，禁止因校验失败改用 root 或 sudo 访问设备。

## 5. 常见失败快速排查

| 现象 | 优先检查项（给用户的诊断命令） |
| --- | --- |
| `Permission denied (publickey)` | 本机执行 `ssh -vvv <TARGET>` 看是否发送了正确公钥；远端 root 查 `journalctl -u sshd -n 50`（或 `ssh` / `/var/log/auth.log` / `/var/log/secure`） |
| 非 `/home` 家目录公钥被拒 | 远端 root 执行 `namei -l "<USER_HOME>/.ssh/authorized_keys"` 确认各级祖先目录无 `777`/组可写；再查 `getenforce` 看是否为 SELinux 上下文问题 |
| `sshd` 提示账号不可登录 | 远端 root 查 `passwd -S "<USERNAME>"`（确认非锁定态）与 `sshd -T \| grep -Ei 'allowusers\|allowgroups\|pubkey'` |
| WSL 报 `Permissions 0777 ... are too open` | 确认 `IdentityFile` 指向 WSL 内部 `~/.ssh/` 而非 `/mnt/c/...`，并执行 `chmod 600 ~/.ssh/<KEY_NAME>` |
| Windows 报 `Bad configuration option` 或乱码 | 检查 `%USERPROFILE%\.ssh\config` 是否被 PowerShell 写成 UTF-16LE；改用 UTF-8 无 BOM 重写 |
| 首次连接提示主机指纹确认 | 核对服务器真实指纹后再确认写入 `known_hosts`，不要关闭 `StrictHostKeyChecking` |
