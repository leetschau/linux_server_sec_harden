# Host Security Enhancement

自动化服务器安全加固工具，基于 Ansible 实现。

## 功能特性

- 关闭 SSH root 登录
- 关闭 SSH 密码登录
- 部署管理员 SSH 公钥
- 支持批量管理多台服务器
- 幂等性设计，可重复执行

## 前置要求

- 控制机安装 Ansible 2.9+
- 目标服务器可通过 SSH 密钥登录（root 或有 sudo 权限的用户）

## 安装准备

### 安装 Ansible

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install ansible

# CentOS/RHEL
sudo yum install epel-release && sudo yum install ansible

# macOS
brew install ansible
```

### SSH 密钥对

本项目涉及两套密钥对，用途不同：

| 密钥对 | 用途 | 公钥位置 | 私钥位置 |
|--------|------|----------|----------|
| 工具使用者的密钥对 | 执行 Ansible 时连接目标服务器 | 目标服务器 `~/.ssh/authorized_keys` | 工具使用者本地 |
| 管理员的密钥对 | 加固后登录服务器 | `group_vars/all.yml`，由 Ansible 部署 | 管理员本地保管 |

#### 工具使用者的密钥对

本工具使用者需具备通过 SSH 密钥登录目标服务器的能力。如尚未配置：

```bash
# 生成密钥对
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# 将公钥部署到目标服务器（需有初始访问权限，如密码登录）
ssh-copy-id -i ~/.ssh/id_rsa.pub user@server_ip
```

#### 管理员的密钥对

管理员需自行生成密钥对，公钥配置到项目中，私钥自行保管：

```bash
# 生成密钥对
ssh-keygen -t rsa -b 4096 -f ~/.ssh/admin_key -N ""
```

将公钥内容配置到 `group_vars/all.yml`：

```yaml
admin_ssh_public_key: "ssh-rsa AAAA... admin@example.com"
```

私钥 `~/.ssh/admin_key` 由管理员保管，用于加固后登录服务器：

```bash
ssh -i ~/.ssh/admin_key {admin_user}@server_ip  # admin_user 在 group_vars/all.yml 中定义
```

#### Windows 上使用私钥

Windows 上需要正确设置私钥文件权限，否则 SSH 会拒绝使用。在 Windows CMD 中执行：
```bat
# 查看当前权限
icacls C:\Users\YourName\.ssh\admin_key

# 移除继承权限，仅授予当前用户只读权限
icacls C:\Users\YourName\.ssh\admin_key /inheritance:r
icacls C:\Users\YourName\.ssh\admin_key /grant:r "%username%:R"

# 验证权限（应只显示当前用户）
icacls C:\Users\YourName\.ssh\admin_key
```

登录服务器：

```bat
ssh -i C:\Users\YourName\.ssh\admin_key {admin_user}@server_ip
```

## 使用方法

### 1. 配置服务器清单

编辑 `inventory/hosts`，添加目标服务器：

```ini
[servers]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11

[servers:vars]
ansible_user=root
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### 2. 配置管理员信息

编辑 `group_vars/all.yml`：

```yaml
admin_user: admin                        # 管理员用户名
admin_ssh_public_key: "ssh-rsa AAAA..."  # 管理员公钥
```

### 3. 执行加固

```bash
ansible-playbook harden.yml
```

## 应急访问

如私钥丢失，可通过机房控制台使用 root 密码登录服务器。

## 目录结构

```
.
├── ansible.cfg
├── harden.yml
├── group_vars/
│   └── all.yml
├── inventory/
│   └── hosts
└── roles/
    └── ssh-hardening/
        ├── defaults/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── sshd_config.j2
```
