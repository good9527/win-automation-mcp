<div align="center">

# win-automation-mcp

**Windows 桌面自动化 MCP 服务器 · 原生 Win32 / UIAutomation API · 毫秒级响应 · 完全离线运行**

[![Python](https://img.shields.io/badge/Python-3.12%2B-3b82f6?style=flat-square&labelColor=18181b)](pyproject.toml)
[![Protocol](https://img.shields.io/badge/MCP-13%20Tools-059669?style=flat-square&labelColor=18181b)](server.py)
[![Platform](https://img.shields.io/badge/Platform-Windows-27272a?style=flat-square&labelColor=18181b)](https://github.com/good9527/win-automation-mcp)
[![License](https://img.shields.io/badge/License-MIT-27272a?style=flat-square&labelColor=18181b)](LICENSE)

让 Claude Desktop、Cursor、Antigravity 等支持 Model Context Protocol 的 AI 客户端安全、精准地观察并控制本地 Windows 桌面应用。

[工具清单](#tools) · [快速安装](#quickstart) · [客户端接入](#clients) · [技术原理](#architecture) · [开源矩阵](#ecosystem)

</div>

---

<a id="tools"></a>
## MCP 工具能力矩阵（共 13 项）

| 工具名 | 参数摘要 | 功能说明 |
|---|---|---|
| `list_apps` | `()` | 列出当前运行的应用进程及关联可见窗口句柄 (`HWND`) 与 `PID` |
| `list_windows` | `()` | 扁平化列出全部可见桌面窗口标题、类名与位置信息 |
| `get_window` | `(hwnd)` | 查询指定 `HWND` 窗口的详细信息与几何属性 |
| `launch_app` | `(path_or_name)` | 通过可执行文件路径或应用名称启动 Windows 程序 |
| `get_window_state` | `(hwnd, include_screenshot=True, include_accessibility=False, max_screenshot_width=1280)` | 截取窗口画面并可选提取带索引的 UIAutomation 无障碍控件树 |
| `activate_window` | `(hwnd)` | 将指定窗口置前并激活为当前焦点窗口 |
| `click` | `(hwnd, x=None, y=None, index=None, button="left", clicks=1)` | 支持客户区相对坐标点击，或按无障碍树元素 `index` 点击 |
| `type_text` | `(hwnd, text)` | 向目标窗口输入文本，完整支持中文与 Unicode 字符 |
| `press_key` | `(hwnd, keys)` | 发送单键或组合快捷键（X11 keysym 风格，如 `Control_L+c`） |
| `scroll` | `(hwnd, x, y, scroll_y, scroll_x=0)` | 在窗口指定坐标执行垂直与水平滚轮滚动 |
| `drag` | `(hwnd, start_x, start_y, end_x, end_y, duration=0.5, button="left")` | 在窗口客户区执行平滑拖拽操作 |
| `set_value` | `(hwnd, index, value)` | 通过 UIAutomation 直接设置可编辑控件文本值 |
| `perform_secondary_action` | `(hwnd, index, action)` | 触发无障碍元素上的辅助动作（如展开、折叠、选中等） |

---

<a id="quickstart"></a>
## 快速安装与运行

### 环境要求

- **操作系统**：Windows 10 / 11
- **Python 版本**：`>= 3.12`（已在 `pyproject.toml` 中声明）

### 克隆并安装

```powershell
git clone https://github.com/good9527/win-automation-mcp.git
cd win-automation-mcp
pip install -e .
```

> 如仅使用原生依赖安装，可执行：`pip install "mcp>=1.26.0" "comtypes>=1.4.0" "pillow>=10.0.0" "pyautogui>=0.9.54"`。

### 本地冒烟测试

```powershell
python test_server.py
```

---

<a id="clients"></a>
## AI 客户端配置

将以下配置中的路径替换为实际克隆路径 `C:/path/to/win-automation-mcp/server.py`：

<details open>
<summary><b>Claude Desktop（%APPDATA%\Claude\claude_desktop_config.json）</b></summary>

```json
{
  "mcpServers": {
    "win-automation": {
      "command": "python",
      "args": ["C:/path/to/win-automation-mcp/server.py"]
    }
  }
}
```

</details>

<details>
<summary><b>Cursor（Settings → MCP Servers）</b></summary>

```json
{
  "mcpServers": {
    "win-automation": {
      "command": "python",
      "args": ["C:/path/to/win-automation-mcp/server.py"]
    }
  }
}
```

</details>

<details>
<summary><b>Antigravity（.antigravity/settings.json）</b></summary>

```json
{
  "mcpServers": {
    "win-automation": {
      "command": "python",
      "args": ["C:/path/to/win-automation-mcp/server.py"]
    }
  }
}
```

</details>

### 调用工作流示例

```python
# 1. 枚举桌面窗口，获取目标应用句柄
list_windows()

# 2. 获取目标窗口状态：截图 + UIAutomation 控件索引树
get_window_state(hwnd=12345, include_screenshot=True, include_accessibility=True)

# 3. 执行精准交互
click(hwnd=12345, index=5)                      # 按无障碍控件索引点击
click(hwnd=12345, x=100, y=200)                 # 按窗口客户区坐标点击
type_text(hwnd=12345, text="你好，世界")        # 输入中文与 Unicode 内容
press_key(hwnd=12345, keys="Control_L+c")       # 组合快捷键
scroll(hwnd=12345, x=500, y=300, scroll_y=-3)   # 滚动页面
```

---

<a id="architecture"></a>
## 技术架构细节

- **离屏 / 遮挡截图引擎**：基于 Windows `PrintWindow` API 抓取窗口画面，无需强行遮挡或打断前台操作。
- **客户区相对坐标系**：所有 `x`、`y` 参数均基于窗口客户区计算，自动剔除标题栏与系统边框偏移。
- **中文与全字符集输入**：通过剪贴板安全通道投递 Unicode 文本，避开键盘扫描码导致的输入法乱码问题。
- **确定性元素索引**：每次调用 `get_window_state(..., include_accessibility=True)` 会基于 UIAutomation 深度优先遍历生成瞬时元素索引映射，保障 `click` / `set_value` 精确命中控件。
- **动态图像缩放**：默认 `max_screenshot_width=1280`，兼顾多模态模型视觉识别精度与 Token 传输开销。

---

<a id="ecosystem"></a>
## 开源项目矩阵

| 项目 | 定位 | 核心特性 |
|---|---|---|
| [**Claude-Desktop-Chinese**](https://github.com/good9527/Claude-Desktop-Chinese) | Claude Desktop 全量汉化 | 22,337 词条 100% 覆盖、ICU AST 零维校验、MSIX 受保护目录穿透、PowerShell 5.1/7+ 零 BOM |
| [**Antigravity-Chinese-Patch**](https://github.com/good9527/Antigravity-Chinese-Patch) | Google Antigravity 汉化补丁 | 四级自愈守护、内存流热注入、动态额度解析、111 项 CI 对抗测试 |
| [**win-automation-mcp**](https://github.com/good9527/win-automation-mcp) | Windows 桌面自动化 MCP | **本项目**：原生 Win32 / UIAutomation API、13 个离线 MCP 工具、毫秒级窗口与键鼠控制 |
| [**ovobj-converter**](https://github.com/good9527/ovobj-converter) | 奥维 `.ovobj` 矢量解码器 | 纯 Python 二进制逆向解析与编码、支持 SHP/DXF/GeoJSON/KML 等多格式转换 |
| [**china-medical-insurance**](https://github.com/good9527/china-medical-insurance) | 全国医保待遇估算平台 | 覆盖 348 个统筹区公开政策、7,184 项断言校验 · [在线访问](https://good9527.github.io/china-medical-insurance/) |

---

## 许可证与联系

- **开源协议**：[MIT License](LICENSE) © 2026 good9527
- **技术反馈与联系邮箱**：[keepkid0824@gmail.com](mailto:keepkid0824@gmail.com)
