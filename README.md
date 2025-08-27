# Sleepy Python

一个 Windows 设备状态监控工具，用于跟踪和上报设备使用状态。

## 功能特点

- 实时监控设备前台窗口状态
- 检测鼠标活动和空闲状态
- 支持窗口标题过滤和黑名单
- 优雅的关机和中断处理
- 可配置的日志记录
- 自动网络重连

## 快速开始

1. 安装依赖:
```bash
pip install -r requirements.txt
```

2. 首次运行将生成默认配置文件:
```bash
python win_device.py
```

3. 编辑 `config.ini` 配置文件，设置你的服务器地址和密钥

## 打包发布

使用以下命令生成单文件可执行程序:

```bash
pyinstaller -F -n Win_Simple.exe --icon=zmal.ico --hidden-import=win32gui --hidden-import=win32con --hidden-import=win32api --hidden-import=requests win_device.py
```

## 配置说明

主要配置项说明：

- SERVER: 服务器地址
- SECRET: 认证密钥
- DEVICE_ID: 设备唯一标识
- CHECK_INTERVAL: 状态检查间隔(秒)
- MOUSE_IDLE_TIME: 鼠标空闲判定时间(分钟)
- SKIPPED_NAMES: 忽略的窗口标题列表
- NOT_USING_NAMES: 视为未使用的窗口标题
- BLACKLIST: 不上报的应用黑名单

## 许可证

MIT License
