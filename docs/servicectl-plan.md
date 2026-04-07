# servicectl 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现一个 Linux 自启动服务管理工具，通过交互式向导或命令行方式创建和管理 systemd 服务

**Architecture:** 单 shell 脚本设计，包含命令解析、服务创建、服务管理、交互式向导四大模块

**Tech Stack:** Shell (Bash), systemd

---

## 文件结构

```
servicectl (单脚本文件)
~/.config/servicectl/
└── services.list (服务索引文件)
```

---

### Task 1: 创建脚本骨架和帮助信息

**Files:**
- Create: `servicectl`

- [ ] **Step 1: 创建 servicectl 脚本骨架**

```bash
#!/bin/bash

set -e

VERSION="1.0.0"
CONFIG_DIR="$HOME/.config/servicectl"
SERVICES_LIST="$CONFIG_DIR/services.list"

usage() {
    cat << EOF
servicectl - Linux 自启动服务管理工具 v$VERSION

用法:
    servicectl create                  交互式创建服务
    servicectl create [选项]           命令行创建服务
    servicectl delete -n <name>       删除服务
    servicectl start -n <name>        启动服务
    servicectl stop -n <name>         停止服务
    servicectl restart -n <name>      重启服务
    servicectl status -n <name>       查看服务状态
    servicectl list                   列出所有服务
    servicectl help                   显示帮助

选项:
    -n, --name <name>          服务名称
    -t, --type <type>          服务类型 (oneshot|exec)
    -e, --exec <path>          执行路径
    -d, --description <desc>   服务描述
    -a, --after <service>      依赖服务
    -w, --want <service>       弱依赖服务
    -E, --env-file <path>      环境变量文件
    --working-dir <path>       工作目录
    -l, --login-shell          使用登录shell执行

示例:
    servicectl create -n myapp -t oneshot -e /opt/start.sh
    servicectl create -n nginx -t exec -e /usr/sbin/nginx -l
    servicectl start -n myapp
    servicectl delete -n myapp

EOF
}

main() {
    case "${1:-help}" in
        create) shift; handle_create "$@" ;;
        delete) shift; handle_delete "$@" ;;
        start)  shift; handle_start "$@" ;;
        stop)   shift; handle_stop "$@" ;;
        restart) shift; handle_restart "$@" ;;
        status) shift; handle_status "$@" ;;
        list)   shift; handle_list "$@" ;;
        help|--help|-h) usage ;;
        *) echo "未知命令: $1"; usage; exit 1 ;;
    esac
}

main "$@"
```

- [ ] **Step 2: 测试脚本加载**

```bash
chmod +x servicectl
./servicectl help
```

预期输出：显示帮助信息

- [ ] **Step 3: 提交**

```bash
git add servicectl
git commit -m "feat: 创建 servicectl 脚本骨架"
```

---

### Task 2: 实现命令行参数解析

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 添加参数解析函数**

```bash
parse_args() {
    NAME=""
    TYPE=""
    EXEC=""
    DESCRIPTION=""
    AFTER=""
    WANT=""
    ENV_FILE=""
    WORKING_DIR=""
    LOGIN_SHELL=false
    INTERACTIVE=false

    while [[ $# -gt 0 ]]; do
        case "$1" in
            -n|--name)
                NAME="$2"
                shift 2
                ;;
            -t|--type)
                TYPE="$2"
                shift 2
                ;;
            -e|--exec)
                EXEC="$2"
                shift 2
                ;;
            -d|--description)
                DESCRIPTION="$2"
                shift 2
                ;;
            -a|--after)
                AFTER="$2"
                shift 2
                ;;
            -w|--want)
                WANT="$2"
                shift 2
                ;;
            -E|--env-file)
                ENV_FILE="$2"
                shift 2
                ;;
            --working-dir)
                WORKING_DIR="$2"
                shift 2
                ;;
            -l|--login-shell)
                LOGIN_SHELL=true
                shift
                ;;
            -i|--interactive)
                INTERACTIVE=true
                shift
                ;;
            -*)
                echo "未知选项: $1"
                exit 1
                ;;
            *)
                shift
                ;;
        esac
    done
}
```

- [ ] **Step 2: 修改 main 函数支持参数解析**

```bash
handle_create() {
    parse_args "$@"
    
    if [[ "$INTERACTIVE" == "true" ]] || [[ -z "$NAME" && -z "$TYPE" && -z "$EXEC" ]]; then
        wizard_create
    else
        cli_create
    fi
}
```

- [ ] **Step 3: 测试参数解析**

```bash
./servicectl create -n test -t oneshot -e /bin/ls 2>&1 | head -20
```

- [ ] **Step 4: 提交**

```bash
git add servicectl
git commit -m "feat: 添加命令行参数解析功能"
```

---

### Task 3: 实现服务创建核心功能

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 添加服务索引管理函数**

```bash
ensure_config_dir() {
    if [[ ! -d "$CONFIG_DIR" ]]; then
        mkdir -p "$CONFIG_DIR"
    fi
    if [[ ! -f "$SERVICES_LIST" ]]; then
        touch "$SERVICES_LIST"
    fi
}

add_service_to_index() {
    local name="$1"
    local service_file="$2"
    ensure_config_dir
    echo "$name:$service_file" >> "$SERVICES_LIST"
}

remove_service_from_index() {
    local name="$1"
    local temp_file=$(mktemp)
    grep -v "^$name:" "$SERVICES_LIST" > "$temp_file" || true
    mv "$temp_file" "$SERVICES_LIST"
}

is_service_managed() {
    local name="$1"
    grep -q "^$name:" "$SERVICES_LIST" 2>/dev/null
}
```

- [ ] **Step 2: 添加服务文件生成函数**

```bash
generate_service_file() {
    local name="$1"
    local type="$2"
    local exec="$3"
    local description="$4"
    local after="$5"
    local want="$6"
    local env_file="$7"
    local working_dir="$8"
    local login_shell="$9"

    local exec_start
    if [[ "$login_shell" == "true" ]]; then
        exec_start="/bin/bash -l -c '$exec'"
    else
        exec_start="$exec"
    fi

    cat > "/etc/systemd/system/$name.service" << EOF
[Unit]
Description=${description:-Service $name}
After=${after:-network.target}
Wants=${want:-}

[Service]
Type=$type
ExecStart=$exec_start
EnvironmentFile=/etc/environment
EOF

    if [[ -n "$env_file" ]]; then
        echo "EnvironmentFile=$env_file" >> "/etc/systemd/system/$name.service"
    fi

    if [[ -n "$working_dir" ]]; then
        echo "WorkingDirectory=$working_dir" >> "/etc/systemd/system/$name.service"
    fi

    if [[ "$type" == "oneshot" ]]; then
        echo "RemainAfterExit=yes" >> "/etc/systemd/system/$name.service"
    else
        echo "Restart=on-failure" >> "/etc/systemd/system/$name.service"
        echo "RestartSec=5" >> "/etc/systemd/system/$name.service"
    fi

    cat >> "/etc/systemd/system/$name.service" << EOF

[Install]
WantedBy=multi-user.target
EOF

    echo "/etc/systemd/system/$name.service"
}
```

- [ ] **Step 3: 添加 CLI 创建处理函数**

```bash
cli_create() {
    if [[ -z "$NAME" || -z "$TYPE" || -z "$EXEC" ]]; then
        echo "错误: 缺少必要参数"
        echo "用法: servicectl create -n <name> -t <type> -e <exec>"
        exit 1
    fi

    if [[ "$TYPE" != "oneshot" && "$TYPE" != "exec" ]]; then
        echo "错误: 类型必须是 oneshot 或 exec"
        exit 1
    fi

    if [[ ! -f "$EXEC" ]]; then
        echo "错误: 执行文件不存在: $EXEC"
        exit 1
    fi

    if [[ -f "/etc/systemd/system/$NAME.service" ]]; then
        echo "错误: 服务已存在: $NAME"
        exit 1
    fi

    local service_file
    service_file=$(generate_service_file "$NAME" "$TYPE" "$EXEC" "$DESCRIPTION" "$AFTER" "$WANT" "$ENV_FILE" "$WORKING_DIR" "$LOGIN_SHELL")

    if [[ $? -ne 0 ]]; then
        echo "错误: 创建服务文件失败"
        exit 1
    fi

    add_service_to_index "$NAME" "$service_file"
    systemctl daemon-reload
    echo "服务创建成功: $NAME"
}
```

- [ ] **Step 4: 测试服务创建**

```bash
# 需要 sudo 权限
sudo ./servicectl create -n test-svc -t oneshot -e /bin/ls -d "Test service"
ls -la /etc/systemd/system/test-svc.service
cat /etc/systemd/system/test-svc.service
```

预期：生成正确的 service 文件

- [ ] **Step 5: 提交**

```bash
git add servicectl
git commit -m "feat: 实现服务创建核心功能"
```

---

### Task 4: 实现交互式向导

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 添加向导函数**

```bash
wizard_create() {
    echo ""
    echo "=== servicectl 交互式向导 ==="
    echo ""

    read -p "请输入服务名称: " NAME
    while [[ -z "$NAME" ]]; do
        echo "服务名称不能为空"
        read -p "请输入服务名称: " NAME
    done

    if [[ -f "/etc/systemd/system/$NAME.service" ]]; then
        read -p "服务已存在，是否覆盖? (y/n): " confirm
        if [[ "$confirm" != "y" ]]; then
            echo "取消创建"
            exit 0
        fi
    fi

    echo ""
    echo "请选择服务类型:"
    echo "  [1] oneshot - 一次性任务（执行完退出）"
    echo "  [2] exec    - 守护进程（持续运行）"
    read -p "请选择 (1/2): " type_choice
    case "$type_choice" in
        1) TYPE="oneshot" ;;
        2) TYPE="exec" ;;
        *) TYPE="oneshot" ;;
    esac
    echo "已选择: $TYPE"

    echo ""
    read -p "请输入执行路径: " EXEC
    while [[ -z "$EXEC" ]]; do
        echo "执行路径不能为空"
        read -p "请输入执行路径: " EXEC
    done

    echo ""
    read -p "请输入服务描述（可选）: " DESCRIPTION

    echo ""
    read -p "请输入依赖服务（可选，回车跳过）: " AFTER

    echo ""
    read -p "请输入弱依赖服务（可选，回车跳过）: " WANT

    echo ""
    read -p "请输入环境变量文件路径（可选，回车跳过）: " ENV_FILE

    echo ""
    read -p "请输入工作目录（可选，回车跳过）: " WORKING_DIR

    echo ""
    read -p "是否使用登录shell加载用户环境变量 (HOME等)? (y/n): " login_choice
    if [[ "$login_choice" == "y" ]]; then
        LOGIN_SHELL=true
    fi

    echo ""
    echo "=== 确认信息 ==="
    echo "服务名称:     $NAME"
    echo "服务类型:     $TYPE"
    echo "执行路径:     $EXEC"
    echo "服务描述:     ${DESCRIPTION:-无}"
    echo "依赖服务:     ${AFTER:-无}"
    echo "环境变量文件: ${ENV_FILE:-无}"
    echo "工作目录:     ${WORKING_DIR:-无}"
    echo "登录shell:    $LOGIN_SHELL"
    echo ""

    read -p "确认创建? (y/n): " confirm
    if [[ "$confirm" != "y" ]]; then
        echo "取消创建"
        exit 0
    fi

    cli_create
}
```

- [ ] **Step 2: 测试交互式向导**

```bash
# 使用 expect 或手动测试
echo -e "test-wizard\n1\n/bin/ls\n\n\n\n\n\nn\ny" | sudo ./servicectl create
```

- [ ] **Step 3: 提交**

```bash
git add servicectl
git commit -m "feat: 实现交互式向导"
```

---

### Task 5: 实现服务管理功能

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 添加服务管理处理函数**

```bash
require_name() {
    if [[ -z "$NAME" ]]; then
        echo "错误: 请指定服务名称 (-n <name>)"
        exit 1
    fi
}

handle_delete() {
    parse_args "$@"
    require_name

    if ! is_service_managed "$NAME"; then
        echo "错误: 服务不存在或不是由 servicectl 管理: $NAME"
        exit 1
    fi

    systemctl stop "$NAME" 2>/dev/null || true
    systemctl disable "$NAME" 2>/dev/null || true
    rm -f "/etc/systemd/system/$NAME.service"
    remove_service_from_index "$NAME"
    systemctl daemon-reload
    echo "服务已删除: $NAME"
}

handle_start() {
    parse_args "$@"
    require_name
    systemctl start "$NAME"
    echo "服务已启动: $NAME"
}

handle_stop() {
    parse_args "$@"
    require_name
    systemctl stop "$NAME"
    echo "服务已停止: $NAME"
}

handle_restart() {
    parse_args "$@"
    require_name
    systemctl restart "$NAME"
    echo "服务已重启: $NAME"
}

handle_status() {
    parse_args "$@"
    require_name
    systemctl status "$NAME"
}
```

- [ ] **Step 2: 添加列表功能**

```bash
handle_list() {
    echo "=== servicectl 管理的服务 ==="
    echo ""

    if [[ ! -f "$SERVICES_LIST" ]] || [[ ! -s "$SERVICES_LIST" ]]; then
        echo "暂无管理的服务"
        return
    fi

    printf "%-20s %-10s %s\n" "名称" "状态" "service文件"
    printf "%s\n" "-------------------------------------------"

    while IFS=: read -r name service_file; do
        local status="unknown"
        if systemctl is-active "$name" &>/dev/null; then
            status="active"
        elif systemctl is-enabled "$name" &>/dev/null; then
            status="enabled"
        else
            status="inactive"
        fi
        printf "%-20s %-10s %s\n" "$name" "$status" "$service_file"
    done < "$SERVICES_LIST"
}
```

- [ ] **Step 3: 测试服务管理功能**

```bash
sudo ./servicectl list
sudo ./servicectl start -n test-svc
sudo ./servicectl status -n test-svc
sudo ./servicectl stop -n test-svc
```

- [ ] **Step 4: 提交**

```bash
git add servicectl
git commit -m "feat: 实现服务管理功能"
```

---

### Task 6: 添加 sudo 权限检查

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 添加权限检查函数**

```bash
check_root() {
    if [[ $EUID -ne 0 ]]; then
        echo "错误: 此操作需要 root 权限"
        echo "请使用 sudo 运行: sudo servicectl $@"
        exit 1
    fi
}
```

- [ ] **Step 2: 在需要 root 权限的操作中调用检查**

```bash
cli_create() {
    check_root "$@"
    # ... 原有代码
}

handle_delete() {
    check_root "$@"
    # ... 原有代码
}
```

- [ ] **Step 3: 测试权限检查**

```bash
./servicectl create -n test -t oneshot -e /bin/ls
# 预期：提示需要 sudo

sudo ./servicectl create -n test -t oneshot -e /bin/ls
# 预期：正常执行

- [ ] **Step 4: 提交**

```bash
git add servicectl
git commit -m "feat: 添加 sudo 权限检查"
```

---

### Task 7: 添加自动启用服务功能

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 修改 cli_create 函数，在创建后自动启用服务**

```bash
cli_create() {
    check_root "$@"
    # ... 原有生成服务文件的代码 ...

    # 自动启用服务
    systemctl enable "$NAME"
    echo "服务已创建并启用: $NAME"
    echo "使用 'systemctl start $NAME' 启动服务"
}
```

- [ ] **Step 2: 测试启用功能**

```bash
sudo ./servicectl create -n test-auto -t oneshot -e /bin/ls
systemctl is-enabled test-auto
```

- [ ] **Step 3: 提交**

```bash
git add servicectl
git commit -m "feat: 创建服务后自动启用开机自启"
```

---

### Task 8: 最终测试和验证

**Files:**
- Modify: `servicectl`

- [ ] **Step 1: 全面测试所有命令**

```bash
# 测试帮助
./servicectl help

# 测试命令行创建
sudo ./servicectl create -n svc1 -t oneshot -e /bin/ls -d "Test oneshot"

# 测试交互式向导
echo -e "svc2\n1\n/bin/date\ntest service\n\n\n\n\ny\ny" | sudo ./servicectl create

# 测试列表
./servicectl list

# 测试启停
sudo ./servicectl start -n svc1
./servicectl status -n svc1
sudo ./servicectl stop -n svc1

# 测试登录shell模式
sudo ./servicectl create -n svc3 -t exec -e /bin/sleep 60 -l
cat /etc/systemd/system/svc3.service

# 测试删除
sudo ./servicectl delete -n svc1
./servicectl list
```

- [ ] **Step 2: 验证环境变量注入**

```bash
# 创建测试脚本输出环境变量
echo '#!/bin/bash
echo "HOME=$HOME"
echo "USER=$USER"
echo "PATH=$PATH"' > /tmp/test-env.sh
chmod +x /tmp/test-env.sh

# 非登录模式
sudo ./servicectl create -n env-test1 -t oneshot -e /tmp/test-env.sh
sudo ./servicectl start -n env-test1
journalctl -u env-test1 --no-pager

# 登录模式
sudo ./servicectl create -n env-test2 -t oneshot -e /tmp/test-env.sh -l
sudo ./servicectl start -n env-test2
journalctl -u env-test2 --no-pager
```

- [ ] **Step 3: 清理测试服务**

```bash
sudo ./servicectl delete -n svc2
sudo ./servicectl delete -n svc3
sudo ./servicectl delete -n env-test1
sudo ./servicectl delete -n env-test2
rm /tmp/test-env.sh
```

- [ ] **Step 4: 提交最终版本**

```bash
git add servicectl
git commit -m "feat: servicectl 完成 - 完整的 systemd 服务管理工具"
```

---

## 计划完成

实施计划已保存。两种执行方式：

**1. Subagent-Driven (推荐)** - 我调度子代理逐个执行任务，每个任务完成后进行审查

**2. Inline Execution** - 在当前会话中批量执行任务

请选择你偏好的执行方式？