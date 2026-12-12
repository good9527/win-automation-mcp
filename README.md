<div align="center">

# Windows Desktop Automation MCP (`win-automation-mcp`)

**极速、像素级精准、完全离线的 Windows 桌面物理控制 MCP 服务器**

[![CI](https://img.shields.io/github/actions/workflow/status/good9527/win-automation-mcp/ci.yml?style=flat-square&labelColor=18181b&color=059669&label=CI)](https://github.com/good9527/win-automation-mcp/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-3b82f6?style=flat-square&labelColor=18181b)](https://github.com/good9527/win-automation-mcp)
[![Python](https://img.shields.io/badge/Python-3.12%2B-3b82f6?style=flat-square&labelColor=18181b)](requirements.txt)
[![Architecture](https://img.shields.io/badge/MCP-Compact%209%20%7C%20Expert%20111-059669?style=flat-square&labelColor=18181b)](#dual-profile)
[![Token Saved](https://img.shields.io/badge/Token%20Saved-96%25-059669?style=flat-square&labelColor=18181b)](#highlights)
[![Offline](https://img.shields.io/badge/Network-100%25%20Offline-27272a?style=flat-square&labelColor=18181b)](#license)
[![License](https://img.shields.io/badge/License-MIT-27272a?style=flat-square&labelColor=18181b)](LICENSE)

为 Claude Desktop、Cursor、Windsurf、Trae 等 AI 助手提供物理级 Windows 桌面感知与交互控制能力。

[核心突破](#highlights) · [双模架构](#dual-profile) · [极速上手](#quickstart) · [Compact 9 工具](#compact-tools) · [安全保护](#security) · [CLI 与测试](#cli) · [Expert 111 工具](#expert-tools) · [开源矩阵](#ecosystem)

</div>

---

<a id="highlights"></a>
## 核心突破与亮点

专为大模型桌面自动化（Agent Desktop Automation）设计，针对性解决原生 Windows 自动化的「漂移、乱码、卡顿、残留多、Token 爆炸」五大痛点：

- **像素级精准定位 (Pixel-Perfect Clicks)**
  - 调用 Windows DWM API `DwmGetWindowAttribute`（`DWMWA_EXTENDED_FRAME_BOUNDS`），自动剔除 Win10/11 窗口自带的 **7~8 像素隐形阴影边框**，坐标点击不偏位。
- **极致轻量与 Token 暴降 96%**
  - 引入 **Compact 高意图架构**，将原 `113,000` 字符 Schema 精简至 **`4,471` 字符**（Token 消耗从约 `30,000` 降至约 `1,100`），显著减少上下文浪费与工具误选。
- **毫秒级内存 WinRT OCR 与智能视觉管道**
  - 原生绑定 Windows COM 内存级 WinRT OCR 引擎，免除冷启动 PowerShell 子进程开销，识别延迟实测 **< 10ms**。
  - 结合 DirectX **DXCam 实例单例复用** 与 GDI 句柄释放，截图采用高效 JPEG 压缩（体积约为 PNG 的 1/10），防止 Payload 超限。
- **双向安全防线：中英高危拦截 + Helper 隔离**
  - 内置**中英双语高危操作分类引擎**（`check_safety`），在执行删除文件、格式化、支付、关机、修改注册表等动作前自动标定风险等级并阻断。
  - 常驻提权守护进程采用 **256-bit 动态随机令牌 (`X-Helper-Token`) + `Host: 127.0.0.1` 校验**，防御本地提权与 DNS 重绑定攻击。
- **原子状态持久化与向后兼容**
  - `~/.win-auto-state.json` 采用 `tempfile` + `os.replace` 原子写入与跨进程文件锁；根目录 `server.py` 与 `tools.py` 保持薄封装兼容，原有 IDE 配置无需修改直接升级。
- **零垃圾文件策略 (Zero Trash Policy)**
  - 运行时截图统一写入系统临时目录，并在启动时自动清理历史残留文件，保持工作区整洁。

---

<a id="dual-profile"></a>
## 双 Profile 工具架构

针对大模型上下文预算与深度自动化编排需求，支持双模式切换：

```text
┌────────────────────────────────────────────────────────┐
│               win-automation-mcp Server                │
└──────────────────────────┬─────────────────────────────┘
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
  【Compact Profile】(默认推荐)   【Expert Profile】
   • 仅暴露 9 个高聚合意图工具     • 暴露全量 111 个原子工具
   • Schema 体积: ~4.4K 字符       • 适合复杂脚本与底层调试
   • Token 消耗: ~1,100 Tokens     • 通过环境变量灵活开启
   • 自动降级: UIA → Win32 → OCR   • WIN_AUTO_PROFILE=expert
```

---

<a id="quickstart"></a>
## 3 分钟极速上手

### 1. 环境准备

- **系统**：Windows 10 / Windows 11
- **Python**：`3.12+`

克隆仓库并在根目录运行 **`install.bat`**，或手动安装依赖：

```powershell
git clone https://github.com/good9527/win-automation-mcp.git
cd win-automation-mcp
pip install -r requirements.txt
```

> [!NOTE]
> 运行 `install.bat` 可自动检测依赖并计算当前仓库绝对路径，生成可直接粘贴的客户端 JSON 配置。

### 2. 配置 AI 客户端

将以下配置添加到对应客户端配置文件中（将 `<项目所在绝对路径>` 替换为实际路径，例如 `C:/path/to/win-automation-mcp`）：

**选项 A：Compact 默认模式（推荐，9 个高意图工具）**

```json
{
  "mcpServers": {
    "win-automation": {
      "command": "python",
      "args": ["<项目所在绝对路径>/server.py"]
    }
  }
}
```

**选项 B：Expert 全量模式（暴露 111 个原子工具）**

```json
{
  "mcpServers": {
    "win-automation": {
      "command": "python",
      "args": ["<项目所在绝对路径>/server.py"],
      "env": {
        "WIN_AUTO_PROFILE": "expert"
      }
    }
  }
}
```

- **Claude Desktop**：`%APPDATA%\Claude\claude_desktop_config.json`
- **Cursor**：`Settings -> MCP -> Add New MCP Server`（`stdio` 类型）
- **Windsurf / Trae**：写入各自的 `mcp_config.json`

---

<a id="compact-tools"></a>
## 核心工具概览 (Compact Profile · 9 项)

默认模式下 AI 通过以下 9 个高聚合意图工具完成复杂桌面交互（底层自动执行 `UIA -> Win32 -> OCR -> 坐标` 智能降级）：

| 工具名称 | 功能说明 | 核心参数 |
| :--- | :--- | :--- |
| `observe_window` | 状态观察：一站式采集窗口元数据、截图与 UIA 控件结构摘要 | `hwnd`（可选）, `view`（`raw`/`control`/`content`） |
| `act` | 智能动作：按意图触发控件并自动降级（UIA / Win32 / OCR / 坐标） | `intent`（`click`/`select`/`invoke`）, `selector`, `hwnd` |
| `type_input` | 智能输入：优先通过 UIA Value 设置，自绘控件自动回退焦点粘贴输入 | `text`, `hwnd`（可选）, `selector` |
| `key_press` | 物理按键与快捷键：精确发送单键及系统组合键（如 `ctrl+s`、`alt+f4`） | `keys`, `hwnd`（可选） |
| `wait_state` | 状态守候：等待目标窗口、控件、OCR 文本或视觉画面达到稳定条件 | `target_type`, `condition`, `timeout` |
| `execute_batch` | 批处理工作流：连续执行多步桌面任务并支持局部失败恢复 | `steps`, `stop_on_error` |
| `check_safety` | 安全门禁：在执行高风险动作前完成中英文风险定级与确认拦截 | `action` |
| `launch_app` | 启动与附着：拉起目标程序并等待主窗口稳定就绪 | `path_or_name`, `timeout` |
| `doctor` | 全局体检：一键检测 Win32、UIA、DXCam、WinRT OCR 与 Helper 健康状态 | 无 |

---

<a id="security"></a>
## 安全与权限保护

### 1. 中英双语高危动作预检 (`check_safety`)

```python
check_safety("删除系统文件")     # -> needs_confirmation: True,  risk_level: "critical"
check_safety("支付订单 50 元")    # -> needs_confirmation: True,  risk_level: "critical"
check_safety("format c:")        # -> needs_confirmation: True,  risk_level: "critical"
check_safety("查看当前窗口状态")  # -> needs_confirmation: False, risk_level: "none"
```

### 2. 高权限 Helper 守卫 (`helper.py`)

- **动态令牌握手**：每次启动生成 256-bit 随机令牌，所有控制请求须携带 `X-Helper-Token`。
- **来源隔离防御**：严格限制仅响应 `127.0.0.1` / `localhost`，免疫跨站重绑定攻击。

---

<a id="cli"></a>
## CLI 命令行与自动化测试

所有能力均可脱离 MCP 单独通过 `python tools.py <command>` 调用，方便调试与脚本编排：

<details>
<summary><b>窗口探测与截图命令</b></summary>

```bash
python tools.py list_apps
python tools.py list_windows
python tools.py observe <hwnd>
python tools.py observe <hwnd> --view control
python tools.py screenshot <hwnd> output.jpg
python tools.py desktop-screenshot "%TEMP%\desktop.jpg"
```

</details>

<details>
<summary><b>智能点击与文本输入命令</b></summary>

```bash
python tools.py smart-click <hwnd> --name "保存" --type button
python tools.py smart-wait-click <hwnd> --name "确定" --timeout 10
python tools.py smart-text <hwnd> "C:\file.txt" --name "文件名" --type edit
python tools.py focused-input <hwnd> "hello world"
python tools.py key-press "ctrl+s"
```

</details>

<details>
<summary><b>WinRT OCR 与视觉模板匹配命令</b></summary>

```bash
python tools.py ocr <hwnd> eng+chi_sim --engine windows
python tools.py ocr-find <hwnd> "提交" --engine windows
python tools.py ocr-click <hwnd> "提交" --timeout 10
python tools.py locate-image <hwnd> icon.png 0.85
python tools.py image-click <hwnd> icon.png 0.85 --timeout 10
```

</details>

<details>
<summary><b>环境诊断与全量测试套件</b></summary>

```bash
python tools.py doctor
python tests/runner.py
```

</details>

---

<a id="expert-tools"></a>
## 全量 111 个原子工具参考 (Expert Profile)

设置环境变量 `WIN_AUTO_PROFILE=expert` 即可启用全部 111 个底层原子工具：

<details>
<summary><b>点击展开查看 111 个完整原子工具分类清单</b></summary>

### 1. 窗口与进程管理（14 个）
- `list_apps`：按进程分组列出可见应用
- `list_windows`：平铺列出所有窗口句柄、PID 与类名
- `get_window`：查询指定句柄详情与物理坐标
- `launch_app`：启动应用并等待窗口就绪
- `foreground_window`：获取当前前台激活窗口
- `activate_window`：多策略安全激活窗口置前
- `focus_hwnd`：恢复窗口与子控件焦点链
- `related_windows`：查找同进程或 Owner 关联弹窗
- `wait_window`：等待目标窗口创建并稳定尺寸
- `window_action`：移动、缩放、置顶、最小化/最大化窗口
- `window_from_point`：根据屏幕坐标反查宿主与子控件 `HWND`
- `control_boundary`：检查目标完整性级别、UAC 与 UIPI 边界
- `gui_thread_info`：分析 GUI 线程焦点与捕获状态
- `window_selector_repair_find`：窗口选择器失效自动重匹配

### 2. UI Automation (UIA) 结构化操控（17 个）
- `find_elements`：按名称 / AutomationId / 控件类型 / Pattern 检索
- `wait_for_element`：轮询等待目标 UIA 元素出现
- `get_element`：获取 UIA 元素完整属性元数据
- `focus_element`：聚焦目标 UIA 元素
- `set_value`：直接写入可编辑控件文本
- `perform_secondary_action`：触发 Toggle / Select / Expand 等原生模式动作
- `find_item_in_container`：在大型列表或表格容器中高效定位条目
- `uia_stable_wait`：等待 UIA 控件树停止变化
- `desktop_accessibility`：获取桌面根节点无障碍树
- `desktop_find_elements` / `desktop_wait_for_element` / `desktop_get_element`：全局桌面元素查询
- `desktop_focus_element` / `desktop_click_element` / `desktop_action`：全局桌面元素交互
- `desktop_uia_stable_wait`：等待全局桌面 UIA 树稳定
- `uia_selector_repair_find`：元素索引失效后自动重定位

### 3. 高级智能语义操作（8 个）
- `smart_click` / `smart_wait_click`：`UIA -> Win32 -> 坐标` 智能点击链
- `smart_text_input` / `smart_wait_text_input`：`UIA -> Win32 -> 粘贴` 智能文本写入
- `smart_select` / `smart_wait_select`：列表与树节点单选/多选/勾选
- `smart_cell` / `smart_wait_cell`：网格与表格单元格读写

### 4. 屏幕捕获与视觉定位（17 个）
- `observe_window` / `get_window_state`：窗口截图与控件树综合感知
- `locate_image` / `wait_image` / `click_image` / `image_scroll_click`：OpenCV 模板匹配与滚动查找
- `pixel` / `pixel_wait`：窗口坐标像素 RGB/HEX 读取与等待
- `visual_stable_wait`：等待窗口画面帧间稳定
- `desktop_screenshot` / `desktop_point`：虚拟桌面全屏截图与多显示器坐标转换
- `desktop_pixel` / `desktop_pixel_wait` / `desktop_visual_stable_wait`：桌面级像素与稳定性监测
- `desktop_locate_image` / `desktop_wait_image` / `desktop_click_image`：桌面全局模板匹配点击

### 5. 极速 OCR 与文字定位（11 个）
- `ocr` / `find_text_ocr` / `wait_text_ocr` / `click_text_ocr` / `ocr_scroll_click`：自动调度 WinRT / Tesseract OCR 识别与点击
- `visual_row` / `visual_row_click` / `visual_row_scroll` / `visual_row_scroll_click`：自绘表格行锚点定位与操作
- `desktop_ocr` / `desktop_find_text_ocr` / `desktop_wait_text_ocr` / `desktop_click_text_ocr`：桌面全局文字识别与点击

### 6. Win32 原生控件与经典消息（13 个）
- `child_windows`：枚举 Win32 子控件树
- `win32_text` / `win32_set_text`：`WM_GETTEXT` / `WM_SETTEXT` 读写
- `win32_click`：`BM_CLICK` 消息点击
- `menu_tree` / `menu_action`：`HMENU` 菜单树提取与触发
- `file_dialog_info` / `file_dialog_action`：系统打开/保存文件对话框自动化
- `dialog_command_action` / `dialog_button_action`：标准对话框按钮指令派发
- `win32_control_find` / `win32_control_info` / `win32_control_action` / `win32_control_wait`：深层 Win32 控件控制

### 7. 物理键鼠模拟与事件流（17 个）
- `click` / `desktop_click` / `type_text` / `press_key` / `scroll` / `desktop_scroll` / `drag` / `desktop_drag` / `focused_input`
- `mouse_position` / `screen_info`
- `wait_event`：系统级 WinEvent 事件钩子等待
- `msaa_window` / `msaa_from_point` / `msaa_action`：MSAA 无障碍兼容接口

### 8. 系统安全、诊断与批处理（4 个）
- `check_safety` / `helper_status` / `doctor` / `execute_batch`

</details>

---

<a id="ecosystem"></a>
## 开源项目矩阵

| 项目 | 定位 | 核心特性 |
|---|---|---|
| [**Claude-Desktop-Chinese**](https://github.com/good9527/Claude-Desktop-Chinese) | Claude Desktop 全量汉化 | 22,337 词条 100% 覆盖、ICU AST 零维校验、MSIX 受保护目录穿透、PowerShell 5.1/7+ 零 BOM |
| [**Antigravity-Chinese-Patch**](https://github.com/good9527/Antigravity-Chinese-Patch) | Google Antigravity 汉化补丁 | 四级自愈守护、内存流热注入、动态额度解析、111 项 CI 对抗测试 |
| [**win-automation-mcp**](https://github.com/good9527/win-automation-mcp) | Windows 桌面自动化 MCP | **本项目**：Compact 9 / Expert 111 双模工具、WinRT OCR、毫秒级离线窗口与键鼠控制 |
| [**ovobj-converter**](https://github.com/good9527/ovobj-converter) | 奥维 `.ovobj` 矢量解码器 | 纯 Python 二进制逆向解析与编码、支持 SHP/DXF/GeoJSON/KML 等多格式转换 |
| [**china-medical-insurance**](https://github.com/good9527/china-medical-insurance) | 全国医保待遇估算平台 | 覆盖 348 个统筹区公开政策、17,794 项断言校验 · [在线访问](https://good9527.github.io/china-medical-insurance/) |

---

<a id="license"></a>
## 许可证与联系

- **开源协议**：[MIT License](LICENSE) © 2026 good9527
- **隐私原则**：100% 离线运行，所有屏幕捕获、OCR 与键鼠操作均在本地完成，无任何数据上传。
- **技术反馈与联系邮箱**：[keepkid0824@gmail.com](mailto:keepkid0824@gmail.com)
