# servicectl

Linux 自启动服务管理工具，通过交互式向导或命令行方式创建和管理 systemd 服务。

## 功能特性

- 交互式向导引导服务创建
- 命令行参数快速创建服务
- 支持 oneshot 和 exec 两种服务类型
- 登录 shell 模式加载用户环境变量（HOME、USER 等）
- 服务启停重启状态查看
- 自动启用开机自启
- 服务索引管理

## 安装

```bash
curl -sSL https://raw.githubusercontent.com/your-repo/servicectl/main/servicectl -o /usr/local/bin/servicectl
chmod +x /usr/local/bin/servicectl
```

或从源码安装：

```bash
git clone https://github.com/your-repo/servicectl.git
cd servicectl
chmod +x servicectl
sudo cp servicectl /usr/local/bin/
```

## 使用方法

### 交互式创建服务

```bash
sudo servicectl create
```

### 命令行创建服务

```bash
sudo servicectl create -n <name> -t <type> -e <exec> [options]
```

### 参数说明

| 参数 | 描述 | 必填 |
|------|------|------|
| `-n, --name` | 服务名称 | 是 |
| `-t, --type` | 服务类型 (oneshot/exec) | 是 |
| `-e, --exec` | 执行路径 | 是 |
| `-d, --description` | 服务描述 | 否 |
| `-a, --after` | 依赖服务 | 否 |
| `-w, --want` | 弱依赖服务 | 否 |
| `-E, --env-file` | 环境变量文件 | 否 |
| `--working-dir` | 工作目录 | 否 |
| `-l, --login-shell` | 使用登录shell执行 | 否 |

### 服务管理

```bash
# 启动服务
sudo servicectl start -n <name>

# 停止服务
sudo servicectl stop -n <name>

# 重启服务
sudo servicectl restart -n <name>

# 查看状态
servicectl status -n <name>

# 删除服务
sudo servicectl delete -n <name>

# 列出所有服务
servicectl list
```

### 示例

```bash
# 创建一次性任务服务
sudo servicectl create -n myapp -t oneshot -e /opt/start.sh

# 创建守护进程服务
sudo servicectl create -n nginx -t exec -e /usr/sbin/nginx

# 使用登录shell模式（加载用户环境变量）
sudo servicectl create -n myapp -t exec -e /opt/myapp -l

# 交互式创建
sudo servicectl create
```

## 环境变量

systemd 服务默认不继承用户环境变量。servicectl 提供以下解决方案：

1. **默认处理**: 自动添加 `EnvironmentFile=/etc/environment`
2. **登录 shell 模式**: 使用 `-l` 参数，通过 `bash -l -c` 执行，自动加载用户环境变量

## 许可证

MIT