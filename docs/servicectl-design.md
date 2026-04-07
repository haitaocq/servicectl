# Linux 自启动服务管理工具设计文档

## 1. 项目概述

**项目名称**: servicectl

**项目类型**: Shell 脚本工具

**核心功能**: 通过交互式向导或命令行方式创建和管理 systemd 服务

**目标用户**: 开发人员

**支持平台**: Linux (systemd)

---

## 2. 功能设计

### 2.1 核心功能

| 功能 | 描述 |
|------|------|
| 创建服务 | 通过向导或命令行创建 systemd service 文件 |
| 启用/禁用 | 设置/取消服务开机自启 |
| 启动/停止/重启 | 控制服务运行状态 |
| 查看状态 | 显示服务运行状态和日志 |
| 删除服务 | 移除 service 文件和启用配置 |
| 列出服务 | 列出当前通过 servicectl 创建的服务 |

### 2.2 服务类型支持

- **oneshot**: 执行一次的任务，执行完毕后退出
- **exec**: 长期运行的守护进程

### 2.3 环境变量处理

systemd 服务默认不继承用户环境变量。本工具提供以下解决方案：

1. **默认处理**: 
   - 自动添加 `EnvironmentFile=/etc/environment`，确保加载系统级环境变量
   - 对于需要用户环境变量的场景，默认使用 `bash -l -c 'exec_path'` 方式执行，自动加载 `/etc/profile`、`~/.bash_profile`、`~/.bashrc` 等

2. **用户自定义**: 
   - 交互式向导中提供选项让用户指定额外的环境变量文件
   - 支持通过 `Environment=` 直接设置特定变量（如 `Environment=HOME=/home/user`）
   - 提供选项让用户选择是否启用"登录 shell"模式（bash -l -c）

3. **执行方式**: 
   - **非登录模式**: 直接执行命令（默认），适合不需要用户环境的简单脚本
   - **登录模式**: 使用 `bash -l -c 'command'`，自动加载用户环境变量（HOME、USER、PATH 等）
   - 用户可在向导中选择执行方式

---

## 3. 架构设计

### 3.1 单脚本架构

采用单文件设计，所有功能集成在一个 shell 脚本中：

```
servicectl
├── 公共函数库
├── 命令解析器
├── 创建服务模块
├── 管理服务模块
└── 交互式向导模块
```

### 3.2 核心模块

| 模块 | 职责 |
|------|------|
| 命令解析 | 解析命令行参数，路由到对应功能 |
| 服务创建 | 生成 systemd service 文件 |
| 服务管理 | 启用/禁用/启动/停止/删除服务 |
| 交互式向导 | 引导用户逐步完成服务配置 |
| 服务列表 | 维护和管理 servicectl 创建的服务索引 |

### 3.3 数据存储

- **Service 文件**: `/etc/systemd/system/<service-name>.service`
- **服务索引**: `~/.config/servicectl/services.list` — 记录所有通过本工具创建的服务

---

## 4. 接口设计

### 4.1 命令行接口

```bash
# 创建服务（交互式）
servicectl create

# 创建服务（命令行）
servicectl create -n <name> -t <type> -e <exec> [options]

# 删除服务
servicectl delete -n <name>

# 启动服务
servicectl start -n <name>

# 停止服务
servicectl stop -n <name>

# 重启服务
servicectl restart -n <name>

# 查看状态
servicectl status -n <name>

# 列出所有服务
servicectl list

# 帮助
servicectl help
```

### 4.2 参数说明

| 参数 | 描述 | 必填 |
|------|------|------|
| `-n, --name` | 服务名称 | 是 |
| `-t, --type` | 服务类型 (oneshot/exec) | 是 |
| `-e, --exec` | 执行路径（脚本或命令） | 是 |
| `-d, --description` | 服务描述 | 否 |
| `-a, --after` | 依赖服务（After=） | 否 |
| `-w, --want` | 弱依赖服务（Wants=） | 否 |
| `-E, --env-file` | 环境变量文件 | 否 |
| `--working-dir` | 工作目录 | 否 |
| `-l, --login-shell` | 使用登录 shell 执行（加载用户环境变量） | 否 |

### 4.3 交互式向导流程

```
┌─────────────────────────────┐
│ 欢迎使用 servicectl         │
├─────────────────────────────┤
│ 1. 输入服务名称             │
│ 2. 选择服务类型             │
│   [1] oneshot (一次性任务)   │
│   [2] exec (守护进程)       │
│ 3. 输入执行路径             │
│ 4. 输入服务描述（可选）      │
│ 5. 设置依赖服务（可选）      │
│ 6. 设置环境变量文件（可选） │
│ 7. 设置工作目录（可选）      │
│ 8. 是否使用登录shell加载    │
│    用户环境变量 (y/n)       │
│ 9. 确认并创建               │
└─────────────────────────────┘
```

---

## 5. Service 文件模板

### 5.1 oneshot 类型（非登录模式）

```ini
[Unit]
Description=<description>
After=<after>
Wants=<want>

[Service]
Type=oneshot
ExecStart=<exec>
EnvironmentFile=/etc/environment
WorkingDirectory=<working-dir>
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### 5.2 oneshot 类型（登录模式 - 加载用户环境变量）

```ini
[Unit]
Description=<description>
After=<after>
Wants=<want>

[Service]
Type=oneshot
ExecStart=/bin/bash -l -c '<exec>'
EnvironmentFile=/etc/environment
WorkingDirectory=<working-dir>
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### 5.3 exec 类型（非登录模式）

```ini
[Unit]
Description=<description>
After=<after>
Wants=<want>

[Service]
Type=exec
ExecStart=<exec>
EnvironmentFile=/etc/environment
WorkingDirectory=<working-dir>
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 5.4 exec 类型（登录模式 - 加载用户环境变量）

```ini
[Unit]
Description=<description>
After=<after>
Wants=<want>

[Service]
Type=exec
ExecStart=/bin/bash -l -c '<exec>'
EnvironmentFile=/etc/environment
WorkingDirectory=<working-dir>
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

---

## 6. 错误处理

| 错误场景 | 处理方式 |
|----------|----------|
| 服务名已存在 | 提示用户选择其他名称或覆盖 |
| 执行路径不存在 | 提示错误并退出 |
| 权限不足 | 提示需要 sudo |
| systemd 操作失败 | 显示具体错误信息 |

---

## 7. 测试策略

- 单元测试：各函数逻辑测试
- 集成测试：实际创建/管理服务
- 兼容性测试：不同 systemd 版本

---

## 8. 实施计划

见 `.opencode/plans/2026-04-07-servicectl-plan.md`