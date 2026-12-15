# 普通用户的管理员初始化

用户委托实际准备或使用指定 NPU 机器且只给出 root 登录方式时，agent 负责在该机初始化普通用户，无需让用户手动执行或再次确认已指定的权限。只提供机器清单或只要求给出命令时，不连接机器。先按[连接与排查](connection.md)核实主机身份，保留主机密钥校验。

优先使用清单或本项目已确认的普通用户名、家目录和客户端公钥。可复用已核实归属的账号，不向归属不明的同名账号追加密钥或提权。若已委托代选，按目标机命名约定和磁盘空间确定无冲突的账号和目录。仅询问确实无法确定的必要参数。多机逐台核实，不把一个节点的登录结果套用到其他节点。

## 仅在 root 初始化会话中配置账号

以下示例在目标机器的管理员终端执行，适用于提供 `useradd` 的 Linux 系统；先替换占位符，不与普通用户任务脚本混用：

```bash
account_name='<确认的普通用户名>'
account_home='<确认的绝对 Home 路径>'
getent passwd "$account_name"
# 仅在确认账号不存在、目标目录没有归属冲突后执行下一条。
useradd --create-home --home-dir "$account_home" --shell /bin/bash "$account_name"
```

- 账号已存在时核对 UID/GID、Home、Shell 和目录归属，不重复创建或递归更改已有目录所有者。不要固定复用旧机器的 UID/GID；若保留磁盘或共享存储，先核对原文件属主，避免 UID 冲突。
- 优先复用已核实的客户端密钥，缺少时在本机新路径生成独立密钥，不覆盖已有文件。只传输公钥。核实实际 SSH 授权文件路径。若已安装 `remote-user-bootstrap`，优先用其完整配置步骤。独立使用本技能时，先核实路径与归属，排除符号链接及异常硬链接，备份现有授权文件。确认同一密钥没有其他限制条目。以下示例适用于默认路径和已校验的单行公钥：

  ```bash
  # 继续在管理员终端执行；账号与 Home 已核实。
  account_group=$(id -gn "$account_name")
  install -d -m 700 -o "$account_name" -g "$account_group" "$account_home/.ssh"
  umask 077
  touch "$account_home/.ssh/authorized_keys"
  # client_pubkey 为已核实的单行客户端公钥，保留已有内容并避免重复。
  if ! grep -qxF -- "$client_pubkey" "$account_home/.ssh/authorized_keys"; then
    printf '\n%s\n' "$client_pubkey" >> "$account_home/.ssh/authorized_keys"
  fi
  chown "$account_name:$account_group" "$account_home/.ssh/authorized_keys"
  chmod 600 "$account_home/.ssh/authorized_keys"
  ```

  集中认证、自定义 AuthorizedKeysFile 或 SELinux 由管理员按实际配置处理，不为登录方便关闭安全机制。
- 核对 `getent group sudo`、`getent group docker`、现有 sudo 管理组策略和设备节点的属组元数据。只为确定授权组读取 `/dev/davinci*`、`/dev/devmm_svm`、`/dev/hisi_hdc` 等的权限，禁止以 root 执行设备命令。系统实际使用 `wheel` 时核实后替代 `sudo`。缺组、属组为 root 或设备组不明时先核实管理员配置，禁止把用户加入 root 组、盲建同名空组、开放设备权限或自行改 sudoers。
- 按实际确认的组名执行 `usermod -aG "$admin_group,docker,$device_groups" "$account_name"`。其中 `device_groups` 为逗号分隔的必要设备组名，保留原有附加组。仅补齐缺项，已有正确配置时不重复修改。不配置 `NOPASSWD`。完成后退出 root 会话。
- 没有管理员入口时，向用户提供缺失项和操作说明，不绕过权限。驱动、系统包或 SSH 服务缺失也交由管理员处理，不扩大账号初始化的授权范围。

## 从客户端新建普通用户免密会话

使用目标普通用户、已核实的端口、客户端密钥及必要的跳板配置。禁用连接复用，防止沿用管理员或加组前的旧连接。以下为本机 Bash 示例，按实际参数替换。

```bash
ssh -S none -o BatchMode=yes -o PreferredAuthentications=publickey \
  -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes \
  -p "$port" -i "$identity_file" "$account_name@$host" \
  'test "$(id -u)" -ne 0 && id && id -nG && printf "%s\n" "$HOME" && test -w "$HOME"'
```

逐项比对返回的用户名、会话实际组和 Home。核对通过后，才通过该普通用户免密入口执行 `docker info` 和 `npu-smi info` 等只读验证。将账号、入口、已核实的组和结果按机记录，不保存凭据。失败时按原因修复账号配置或报告阻塞，不能改用 root 或 sudo 验证设备。后续任务和重连沿用普通用户入口。
