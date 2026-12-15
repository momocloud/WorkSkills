# 远端用户与权限配置（root 终端命令参考）

按 SKILL.md 确定执行模式。仅在账号初始化范围内选用下列步骤。先核实取自清单的用户名、目录和组名，禁止把未经校验的值拼入远端 Shell。

## 1. 前置只读探查命令

当用户尚未确认磁盘空间、发行版、现有用户/组或 SSH 策略时，按需使用以下只读检查命令：

```bash
# 查看各挂载点可用空间（用于决定非 /home 的家目录落点）
df -hT

# 查看系统发行版
cat /etc/os-release

# 检查目标用户名与候选目录是否已存在（按需替换）
getent passwd "<USERNAME>"
ls -ld "<USER_HOME>"

# 查看管理组、docker 组和设备节点的属组元数据，不运行设备命令
getent group sudo
getent group wheel
getent group docker || echo "docker 组不存在"
ls -l /var/run/docker.sock 2>/dev/null || true
ls -l /dev/davinci* /dev/davinci_manager /dev/devmm_svm /dev/hisi_hdc 2>/dev/null || true

# 检查 sshd 关键限制项与 SELinux 状态
sshd -T 2>/dev/null | grep -E '^(pubkeyauthentication|authorizedkeysfile|allowusers|allowgroups|denyusers|denygroups|strictmodes|usepam) ' || \
  grep -Ein '^(PubkeyAuthentication|AuthorizedKeysFile|AllowUsers|AllowGroups|DenyUsers|DenyGroups|StrictModes)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null || true
command -v getenforce >/dev/null && getenforce || echo "SELinux 未启用"
```

## 2. 创建普通用户与自定义家目录

### 关键注意点

- 统一优先使用 `useradd`，避免 `adduser` 在 Debian/Ubuntu 与 RHEL/openEuler 之间参数不兼容。
- 当家目录不在 `/home` 下（例如 `/data/users/alice`）：
  1. 必须先 `mkdir -p "$(dirname "$USER_HOME")"`，否则 `useradd -m -d` 会因父目录不存在而失败。
  2. **OpenSSH `StrictModes` 权限陷阱**：`sshd` 要求从 `/` 到 `$USER_HOME` 的各级祖先目录对目标用户可穿越（有 `x` 权限），且**不能是 group/other 可写（例如 `777`）**，否则即使 `~/.ssh` 为 `700`、公钥文件为 `600`，免密登录仍会被静默拒绝。
  3. **账号已存在或目录已存在时**：不盲目重复创建，也不对未知已有目录执行 `chown -R`（避免破坏他人数据或共享目录归属）。
- 新建账号按主机现有公钥登录策略处理。若公钥认证被拒，检查账号状态和 PAM 限制。不得为实现免密 SSH 重置既有密码、删除密码或修改全局认证策略。

### 命令模板

```bash
USERNAME='<确认的用户名>'
USER_HOME='<确认的绝对家目录路径，如 /data/users/alice>'
USER_SHELL='<确认的Shell，如 /bin/bash>'

# 1) 检查账号是否已存在；已存在则停止，避免误覆盖
if id "$USERNAME" >/dev/null 2>&1; then
  echo "账号 $USERNAME 已存在，请先核对："
  getent passwd "$USERNAME"
else
  # 2) 确认账号不存在、父路径安全且目标家目录无冲突后执行
  if [ -e "$USER_HOME" ] || [ -L "$USER_HOME" ]; then
    echo "目标家目录已存在，请先核对归属" >&2
    exit 1
  fi
  mkdir -p "$(dirname "$USER_HOME")" || exit 1

  # 3) 创建用户并初始化自定义家目录
  useradd -m -d "$USER_HOME" -s "$USER_SHELL" "$USERNAME" || exit 1

  # 仅调整刚创建的家目录
  chmod 750 "$USER_HOME"
fi

# 4) 核对账号信息及从根目录到家目录的各级权限（确认无 777/他人可写目录）
getent passwd "$USERNAME"
namei -l "$USER_HOME"
```

## 3. NPU 机器的三类附加组

以现有 sudo 授权策略和设备节点实际属组为准。优先使用 `sudo`，系统通过 `wheel` 授权时可用该组。设备组可有多个，不硬编码为 `HwHiAiUser`。组不存在、设备仅属 root 或授权方式不清楚时先核实，不把用户加入 root 组，不创建无实际权限的同名组，不改 sudoers、不安装 Docker。Docker 组权限很高，仅用于指定账号和目标机。

```bash
# Bash 示例。仅在确认目标普通账号归属和所需组后执行。
ADMIN_GROUP='<核实过的 sudo 管理组>'
DEVICE_GROUPS=('<核实过的设备组>')  # 多组时逐个列出
required_groups=("$ADMIN_GROUP" docker "${DEVICE_GROUPS[@]}")
(
  set -e
  test "$(id -u "$USERNAME")" -ne 0
  test "${#DEVICE_GROUPS[@]}" -gt 0
  current_groups=$(id -nG "$USERNAME")
  missing_groups=()
  for group in "${required_groups[@]}"; do
    entry=$(getent group "$group")
    test "${entry%%:*}" = "$group"
    test "$(printf '%s\n' "$entry" | cut -d: -f3)" -ne 0
    if [[ " $current_groups " != *" $group "* ]]; then
      missing_groups+=("$group")
    fi
  done
  if (( ${#missing_groups[@]} )); then
    group_list=$(IFS=,; printf '%s' "${missing_groups[*]}")
    usermod -aG "$group_list" "$USERNAME"
  fi
  id "$USERNAME"
)
```

保留已有附加组，权限已齐全则跳过修改。以上任一步失败须查明原因。管理员侧的 `id "$USERNAME"` 不能代替普通用户新会话的 `id`。

### 额外数据 / 工作目录授权（仅限另行指定的非 NPU 场景）

```bash
WORK_DIR='<确认的额外工作目录绝对路径>'
USER_GROUP="$(id -gn "$USERNAME")"
mkdir -p "$WORK_DIR"
chown "$USERNAME:$USER_GROUP" "$WORK_DIR"
ls -ld "$WORK_DIR"
```

## 4. 配置 SSH 公钥（`authorized_keys`）与登录限制核查

### 写入公钥（幂等、防重复、剔除 Windows `\r`）

先核实授权文件实际路径、属主和目录安全性，遇到符号链接、异常硬链接或归属不明的路径时停止写入。仅使用已核实的单行公钥。以下模板适用于默认授权路径。

```bash
PUB_KEY='<粘贴本机公钥整行内容，例如 ssh-ed25519 AAAA... comment>'
(
  set -eu
  umask 077
  USER_GROUP="$(id -gn "$USERNAME")"
  test "$(id -u "$USERNAME")" -ne 0
  test "$USER_HOME" = "$(getent passwd "$USERNAME" | cut -d: -f6)"
  AUTH_KEYS="$USER_HOME/.ssh/authorized_keys"
  test ! -L "$USER_HOME/.ssh"
  test ! -L "$AUTH_KEYS"
  CLEAN_KEY="${PUB_KEY%$'\r'}"
  [[ "$CLEAN_KEY" != *$'\n'* && "$CLEAN_KEY" != *$'\r'* ]]
  printf '%s\n' "$CLEAN_KEY" | ssh-keygen -lf - >/dev/null
  install -d -m 700 -o "$USERNAME" -g "$USER_GROUP" "$USER_HOME/.ssh"
  if [ -e "$AUTH_KEYS" ]; then
    test -f "$AUTH_KEYS"
    test "$(stat -c %h "$AUTH_KEYS")" = 1
    if grep -qxF -- "$CLEAN_KEY" "$AUTH_KEYS"; then
      chown "$USERNAME:$USER_GROUP" "$AUTH_KEYS"
      chmod 600 "$AUTH_KEYS"
      exit 0
    fi
    # 同一密钥已有其他注释或限制选项时先人工核实，避免绕过已有授权限制。
    key_blob=$(printf '%s\n' "$CLEAN_KEY" | awk '{print $2}')
    test -n "$key_blob"
    if grep -qF -- "$key_blob" "$AUTH_KEYS"; then exit 1; fi
    cp -a "$AUTH_KEYS" "${AUTH_KEYS}.bak.$(date +%s%N)"
    if [ -n "$(tail -c 1 "$AUTH_KEYS")" ]; then printf '\n' >> "$AUTH_KEYS"; fi
  fi
  printf '%s\n' "$CLEAN_KEY" >> "$AUTH_KEYS"
  chown "$USERNAME:$USER_GROUP" "$AUTH_KEYS"
  chmod 600 "$AUTH_KEYS"
)
```

> 若用户有多端（例如 Windows 和 WSL 使用不同密钥），重复上述 `PUB_KEY` 追加片段即可把多把公钥都写入同一个 `authorized_keys`。

### 登录限制

遇到 SELinux 上下文、集中认证或 sshd 白名单限制时，记录具体原因并交由管理员处理，不为账号初始化变更全局策略。完成后关闭 root 会话，按[客户端验证步骤](ssh-keyless-setup.md)以普通用户新建连接。
