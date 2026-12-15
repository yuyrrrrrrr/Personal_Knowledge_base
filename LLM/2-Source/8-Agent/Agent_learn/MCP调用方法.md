仓库里的 MCP 服务端案例，主要围绕 FastMCP / 官方 Python SDK 这条路线展开。看案例前，先把这几个 API 的职责记住：

> 本仓库案例使用官方 MCP Python SDK 1.x。该版本的网络绑定参数写在 `FastMCP(...)` 构造函数中；MCP Python SDK 2.x 已将 `FastMCP` 更名为 `MCPServer`，请不要混用两个版本的导入方式和启动参数。

#### 创建服务实例

```
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Demo")
```

这一步是在创建一个 MCP Server 实例。

#### 注册 Tool

```
@mcp.tool()
def add(a: int, b: int) -> int:
    return a + b
```

这表示把一个普通 Python 函数暴露成 MCP Tool。

#### 注册 Resource

```
@mcp.resource("greeting://default")
def get_greeting() -> str:
    return "Hello from static resource!"
```

这表示服务器对外暴露一个可读资源，客户端可以按 URI 读取。

#### 注册 Prompt

```
@mcp.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    return f"为{name}生成问候语"
```

这表示服务器对外暴露一个可复用提示词模板。

#### 启动服务

```
mcp.run(transport="stdio")
```

或者：

```
mcp.run(transport="streamable-http")
```

在当前仓库案例里，还保留了：

```
mcp = FastMCP("Demo", host="127.0.0.1", port=8000)
mcp.run(transport="sse")
```

这类写法用于保留仓库现有案例。这里的参数位置对应 MCP Python SDK 1.x；同时请把 SSE 放在“**历史兼容 / 教学保留**”的语境里理解。

#### 从底层 SDK 视角看客户端

`McpClientAgent.py` 用的是更高层的 `MultiServerMCPClient`，它把很多底层细节都封装掉了。  
但从学习角度，知道底层客户端大概在做什么，会更有助于你理解 MCP。

以官方 SDK 思路来看，一个 MCP 客户端的典型动作通常是：

1. 建立传输连接
2. 创建 `ClientSession`
3. 调用 `initialize()`
4. `list_tools()` / `list_resources()` / `list_prompts()`
5. `call_tool()` / `read_resource()` / `get_prompt()`

如果是 **STDIO**，大致会是这样的顺序：

```
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    server_params = StdioServerParameters(
        command="python",
        args=["mcp_server_stdio.py"],
    )
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            result = await session.call_tool("add", {"a": 1, "b": 2})
            print(tools)
            print(result)

asyncio.run(main())
```

如果是 **Streamable HTTP**，核心差异主要在“连接方式”变成了远程 URL：

```
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

async def main():
    async with streamable_http_client("http://127.0.0.1:8000/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print(tools)

asyncio.run(main())
```

你不需要一上来就背这些底层 API，但知道这层动作很有价值，因为它能帮助你理解：为什么要先 `initialize()`；为什么客户端能“列出”工具、资源和提示词；为什么 `MultiServerMCPClient` 本质上是在帮你封装这些底层过程。

### 完整调用过程理解

把协议层想象成一条完整链路，会更容易理解：

1. 用户在 Host 中发起请求
2. Host 内部某个 MCP Client 与对应 Server 建立会话
3. Client 发现 Server 暴露的能力
4. 模型或应用决定是否调用某个 Tool / 读取某个 Resource / 获取某个 Prompt
5. Server 执行或返回结果
6. Host 把结果展示给用户，或继续交给模型推理

如果这个流程再落到 LangChain Agent 里，就会变成：

1. `MultiServerMCPClient` 连接 MCP 服务
2. `get_tools()` 获取工具
3. Agent 拿到工具列表
4. 用户提问
5. Agent 选择工具
6. 工具返回结果
7. 模型基于结果继续生成最终回答

---

## 案例实战：本地 MCP 天气服务与客户端

### 本章案例在项目中的位置

核心文件如下：

|文件|作用|你应该怎样理解它|
|---|---|---|
|`McpServer.py`|极简教学版服务端|**概念演示版**，帮助理解“工具如何注册和暴露”|
|`McpServerByFastMCP.py`|FastMCP 正式写法示例|展示 `tool / resource / prompt + stdio`|
|`McpServerWeatherByFastMCP.py`|天气服务端|展示天气 Tool 和 HTTP/SSE 兼容写法|
|`McpClient.py`|简化版客户端|**同进程教学版**，不是严格意义上的协议网络客户端|
|`mcp.json`|客户端连接配置|声明要连接哪些 MCP 服务、怎么连接|
|`McpClientAgent.py`|LangChain + MCP 客户端|更贴近真实项目，读取 `mcp.json` 后把 MCP 工具交给 Agent|

### 服务端案例区分理解

#### 极简教学版：McpServer.py

【案例源码】`案例与源码-2-LangChain框架/11-mcp/McpServer.py`

```python
"""
【案例】本地 MCP 天气服务端（极简实现，无 FastMCP 依赖）

对应教程章节：第 20 章 - MCP 模型上下文协议 → 6、案例实战：本地 MCP 天气服务与客户端

知识点速览：
- 本案例是「教学版极简 MCP 服务端」：它重点演示 @mcp.tool() 背后的注册思想，让读者先理解
  “服务端负责暴露能力”这件事，再去看 FastMCP 的正式写法。
- 这里的 MCPWeatherServer 只模拟了“工具注册表 + 服务进程存活”两件事，并没有完整实现真实 MCP
  通信中的 JSON-RPC、握手、能力发现、标准传输层，所以它更适合拿来建立概念，不适合当成生产级 MCP 服务。
- 与第 17 章 Tool 的区别：Tool 更像单进程里的能力封装；MCP 则是在 Tool 之上增加一层标准协议，
  让同一套能力更容易被不同宿主、不同 AI 应用复用。
- 仓库里保留了 transport="sse" 这类写法，主要是为了和本章 mcp.json、网络化演示案例保持一致；
  如果从当前官方主线理解，初学者更应该先把 stdio 和 HTTP/Streamable HTTP 当作重点。
"""

import json
import os
import httpx
from loguru import logger
from dotenv import load_dotenv

load_dotenv()


# ---------------------- 极简版 MCP 服务类（无 FastMCP 依赖，纯手写）----------------------
# 若使用 FastMCP，则不需要下面这一整段 class，直接 mcp = FastMCP("名") + @mcp.tool() + mcp.run() 即可，见 McpServerWeatherByFastMCP.py
class MCPWeatherServer:
    """极简版教学服务类：只保留“注册工具”和“维持进程”两层概念。"""

    def __init__(self, name: str, host: str, port: int):
        # 保留原实例化参数，与原代码配置对齐
        self.name = name
        self.host = host
        self.port = port
        # 存储已注册的工具函数；本仓库里的同进程客户端会直接读取这个注册表做教学演示
        self._tools = {}

    def tool(self):
        """实现 @mcp.tool() 装饰器：把普通函数登记到工具注册表中。"""

        def decorator(func):
            self._tools[func.__name__] = func  # 注册工具函数，key 为函数名
            return func

        return decorator

    def run(self, transport: str):
        """模拟 run() 入口；这里只打印监听信息并保持进程存活，不提供完整网络服务。"""
        if transport != "sse":
            logger.warning(f"不支持的传输协议 {transport}，默认使用 SSE")
        logger.info(f"启动 MCP SSE 天气服务器，监听 http://{self.host}:{self.port}/sse")
        self._keep_alive()

    def _keep_alive(self):
        """简单保持进程运行，便于从日志层面观察“服务端已启动”的状态。"""
        try:
            while True:
                pass
        except KeyboardInterrupt:
            logger.info("MCP 天气服务器已停止")


# ---------------------- 创建 MCP 实例并注册工具 ----------------------
# 对应教程：MCP 架构中的「MCP 服务器」角色，为客户端提供可暴露的能力
# 若使用本仓库锁定的 MCP Python SDK 1.x：host/port 在 FastMCP 构造函数中设置，
# run() 只选择传输方式。参见 McpServerWeatherByFastMCP.py。
mcp = MCPWeatherServer("WeatherServerSSE", host="127.0.0.1", port=8000)


@mcp.tool()  # 将 get_weather 注册为 MCP 工具；教学版客户端会直接从注册表里取出它
def get_weather(city: str) -> str:
    """
    查询指定城市的即时天气信息。
    参数 city: 城市英文名，如 Beijing
    返回: OpenWeather API 的 JSON 字符串
    """
    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {
        "q": city,
        "appid": os.getenv(
            "OPENWEATHER_API_KEY"
        ),  # 从环境变量读取 API Key，避免写死密钥
        "units": "metric",  # 使用摄氏度
        "lang": "zh_cn",  # 输出语言为简体中文
    }
    resp = httpx.get(url, params=params, timeout=10)
    data = resp.json()
    logger.info(f"查询 {city} 天气结果：{data}")
    return json.dumps(data, ensure_ascii=False)


if __name__ == "__main__":
    logger.info("启动 MCP SSE 天气服务器，监听 http://127.0.0.1:8000/sse")
    mcp.run(transport="sse")

"""
【输出示例】
2026-03-13 10:53:49.293 | INFO     | __main__:<module>:86 - 启动 MCP SSE 天气服务器，监听 http://127.0.0.1:8000/sse
2026-03-13 10:53:49.293 | INFO     | __main__:run:46 - 启动 MCP SSE 天气服务器，监听 http://127.0.0.1:8000/sse
"""
```

这个文件最重要的价值，不是“严格协议完整实现”，而是**帮助你先看懂 MCP 服务端到底在干什么**。

它做的核心事情只有两件：

1. 维护一个 `_tools` 容器
2. 用 `@mcp.tool()` 把 `get_weather` 注册进去

所以它更像一个“**MCP 思想演示版**”。

你应该把它理解成：

- 帮你先理解“服务器暴露工具”这件事
- 帮你理解客户端为什么能发现工具
- 帮你理解 MCP 和普通 `@tool` 的关系

但也要明确：**它不是一个严格意义上完整、标准、可独立对外服务的 MCP 服务器实现。**

#### 标准写法入门版：McpServerByFastMCP.py

【案例源码】`案例与源码-2-LangChain框架/11-mcp/McpServerByFastMCP.py`

```python
"""
【案例】使用 FastMCP 官方库搭建 MCP 服务端（工具 / 资源 / 提示词）

对应教程章节：第 20 章 - MCP 模型上下文协议 → 6、案例实战：本地 MCP 天气服务与客户端

知识点速览：
- FastMCP 是 MCP 的 Python 官方实现之一，通过 @mcp.tool()、@mcp.resource()、@mcp.prompt() 暴露
  工具、静态资源和提示词模板，对应教程中「MCP 能做什么」这一节的三类核心能力。
- 从控制方式理解会更清楚：Tool 更偏 model-controlled，Resource 更偏 application-driven，
  Prompt 更偏 user-controlled；本案例的价值就是把这三类能力放在同一个最小服务端里看清楚。
- 本示例使用 transport=\"stdio\"，即通过标准输入/输出与客户端通信，最适合本地开发、命令行宿主、
  IDE 插件这类场景；如果你后面看到仓库里的 `sse` 写法，可以把它理解为网络化演示和兼容语境。
- 注意：直接在终端单独运行 stdio 服务时，没有 MCP 客户端接管 stdin/stdout，输入回车就可能触发
  Invalid JSON 这类报错；这不是 FastMCP 坏了，而是因为 stdio 服务本来就应该由宿主进程来启动。
"""

# pip install mcp
# pip install pywin32  # Windows 下部分功能需要
from mcp.server.fastmcp import FastMCP

# 创建 MCP 实例，对应「MCP 服务器」角色
mcp = FastMCP("Demo")


# 为 MCP 实例添加工具：最典型的“可执行动作”
@mcp.tool()
def add(a: int, b: int) -> int:
    return a + b


# 为 MCP 实例添加资源：资源更像“可读取内容”，常由宿主决定是否拿来做上下文
@mcp.resource("greeting://default")
def get_greeting() -> str:
    return "Hello from static resource!"


# 为 MCP 实例添加提示词模板：更像“可复用的提示词入口”或工作流模板
@mcp.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    styles = {
        "friendly": "写一句友善的问候",
        "formal": "写一句正式的问候",
        "casual": "写一句轻松的问候",
    }
    return f"为{name}{styles.get(style, styles['friendly'])}"


if __name__ == "__main__":
    # STDIO 模式：与主进程通过标准输入/输出通信，适合本地集成。
    # 注意：直接运行本脚本时，没有 MCP 客户端连接，stdin 收到终端输入（如回车）会被当 JSON 解析，
    # 导致 Invalid JSON / Internal Server Error，属预期现象。正确用法是由 Cursor/Claude 等 MCP 客户端
    # 启动本进程并接管 stdin/stdout；如果想做网络化示例，可看仓库里的 McpServerWeatherByFastMCP.py。
    mcp.run(transport="stdio")


"""
常见问题（保留供排查）：

方案 1：若出现 ModuleNotFoundError: No module named 'pywintypes'
- Windows 下部分依赖需要 pywin32，可尝试：pip install pywin32

方案 2：等待 pywin32 适配 Python 3.13（被动，无需改动环境）
- 若不想降级 Python 版本，可等待 pywin32 官方发布支持 Python 3.13 的版本；
  或使用本仓库中的 McpServer.py 极简实现（无 FastMCP，适配更多 Python 版本）。

方案 3：直接运行脚本报 Invalid JSON / Internal Server Error
- STDIO 模式需由 MCP 客户端（如 Cursor、Claude Desktop）启动本进程并接管 stdin/stdout；
  在终端单独运行时没有客户端发送 JSON-RPC，收到回车等会解析失败，属正常现象。
"""
```

这个文件更接近“官方 Python SDK / FastMCP 的正常使用方式”，它同时演示了：

- `@mcp.tool()`
- `@mcp.resource()`
- `@mcp.prompt()`
- `mcp.run(transport="stdio")`

它很适合用来回答一个关键问题：**MCP 服务器不只是暴露工具，它还可以暴露资源和提示词模板。**

这也是本章里最适合拿来建立“Tools / Resources / Prompts 三分法”直觉的案例。

#### 天气服务端：McpServerWeatherByFastMCP.py

【案例源码】`案例与源码-2-LangChain框架/11-mcp/McpServerWeatherByFastMCP.py`

```python
"""
【案例】用 FastMCP 实现天气查询 MCP 服务（SSE + 指定 host/port）

对应教程章节：第 20 章 - MCP 模型上下文协议 → 6、案例实战：本地 MCP 天气服务与客户端

知识点速览：
- 这是一个“网络化 MCP Tool 服务”案例：它只暴露一个天气查询工具，用来配合同目录的 mcp.json
  和 McpClientAgent.py 演示“服务端独立启动 → 客户端连接 → Agent 调工具”这条完整链路。
- 与 McpServer.py 的关系：McpServer.py 是教学版极简服务端，这个文件才是更贴近真实 SDK 用法的
  FastMCP 写法；两者都在讲“服务端暴露工具”，只是抽象层级不同。
- 与 McpServerByFastMCP.py 的关系：后者重点在 Tools / Resources / Prompts 三类能力，这个文件则聚焦
  “一个真实工具如何通过网络方式暴露出去”。
- 本仓库保留 transport="sse" 的写法，是为了和 mcp.json、课程截图、网络化示例保持一致；如果从
  当前官方主线理解，初学者还要知道 stdio 和 HTTP/Streamable HTTP 才是更需要重点理解的传输方式。
- 本案例使用官方 MCP Python SDK 1.x：host/port 在 FastMCP 构造函数中设置，run() 只选择传输方式。
- MCP Python SDK 2.x 已将 FastMCP 更名为 MCPServer，导入路径和启动参数也有所变化，请勿混用两个版本的写法。
"""

from typing import Any


import json
import os

# pip install mcp httpx python-dotenv
from dotenv import load_dotenv
from mcp.server.fastmcp import FastMCP
import httpx

load_dotenv()

mcp = FastMCP(
    "WeatherServerSSE",
    host="127.0.0.1",
    port=8000,
)  # "WeatherServerSSE" 就是你自己起的名，可改成 "MyWeather" 等


@mcp.tool()
def get_weather(city: str) -> str:
    """查询指定城市的即时天气信息。city 为城市英文名，如 Beijing、Shanghai。"""
    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {
        "q": city,
        "appid": os.getenv("OPENWEATHER_API_KEY"),
        "units": "metric",
        "lang": "zh_cn",
    }
    resp = httpx.get(url, params=params, timeout=10)
    data = resp.json()
    return json.dumps(data, ensure_ascii=False)


if __name__ == "__main__":
    # 官方 MCP Python SDK 1.x 在构造函数中设置 host、port，run() 只选择传输方式。
    # 这里启动后，mcp.json 中的 weather 服务就可以按约定地址连到它。
    mcp.run(transport="sse")
```

这个文件主要展示两件事：

1. 如何把天气查询封装成 MCP Tool
2. 如何把服务端作为“独立服务”运行起来

这个文件仍使用仓库中的 `transport="sse"` 写法。阅读时把它当作“独立服务形态”的教学案例即可；新项目的传输方式，仍优先对照前面 5.3 节里的 `stdio / Streamable HTTP`。

### mcp.json 简介

【配置文件】`案例与源码-2-LangChain框架/11-mcp/mcp.json`

```json
{
  "mcpServers": {
    "weather": {
      "url": "http://127.0.0.1:8000/sse",
      "transport": "sse"
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"],
      "transport": "stdio"
    }
  }
}
```

这一节我特别想帮你纠正一个常见误区：

**`mcp.json` 不是 MCP 协议本身，也不是“唯一契约”。**

它更准确的定位是：**某些 MCP Host / Client / 适配器常用的客户端连接配置文件。**

也就是说，它解决的是：

- 要连接哪几台服务器
- 每台服务器用什么 transport
- URL / command / args 是什么

而不是：

- MCP 协议本体如何定义
- Tool schema 的完整定义如何写

这里的 `mcp.json` 主要读三类信息：

- `weather`
    - 走 `sse`
    - 指向本地天气服务
- `fetch`
    - 走 `stdio`
    - 通过命令启动一个本地 MCP Server

这也很好地体现了 MCP 的一个现实特点：**同一个客户端完全可以同时连接多台 MCP Server，而且每台服务器可以用不同传输方式。**

### 客户端案例怎么区分理解

#### 同进程教学版客户端：McpClient.py

【案例源码】`案例与源码-2-LangChain框架/11-mcp/McpClient.py`

```python
"""
【案例】本地 MCP 天气客户端（直接调用服务端已注册工具）

对应教程章节：第 20 章 - MCP 模型上下文协议 → 6、案例实战：本地 MCP 天气服务与客户端

知识点速览：
- MCP 客户端的职责是“连接服务端、发现能力、发起调用”；真实项目里一个客户端可以连接一个或多个
  MCP 服务，本案例只是为了教学演示，先从最简单的单服务端开始。
- 本案例为「同机、同进程演示」：客户端通过 Python 的 `from McpServer import mcp` 直接拿到服务端的
  mcp 实例，再用 mcp._tools 调用已注册工具，并没有走真实的 MCP 协议通信。这样做的目的，是先看懂
  「工具暴露 → 能力发现 → 发起调用」这条最小路径，再去理解后面的 FastMCP 与 LangChain 客户端案例。
- 实际生产里，客户端通常会通过 stdio 或 HTTP/Streamable HTTP 连接独立的 MCP 服务；本仓库也保留了
  `sse` 写法作为兼容和教学示例。
- 运行方式：直接运行本文件即可。它会自动导入 McpServer.py 中的 mcp 对象，无需先单独启动服务端进程。
"""

import json
from loguru import logger

# 「连接」方式：通过导入获取服务端的 mcp 对象，直接读取其工具注册表，并非真实网络连接
from McpServer import mcp


class MCPWeatherClient:
    """教学版客户端：直接访问服务端注册表，用来观察最小调用链路。"""

    def __init__(self, mcp_instance):
        self.mcp_instance = mcp_instance
        # 获取服务端已注册的所有工具（字典：工具名 -> 可调用函数）
        # 真实 MCP 客户端不会直接碰 _tools，而是先握手/发现能力，再通过协议发起调用
        self.available_tools = mcp_instance._tools

    def check_tool_availability(self, tool_name: str) -> bool:
        """检查指定工具是否在服务端已注册，避免调用不存在的工具"""
        is_available = tool_name in self.available_tools
        if is_available:
            logger.info(f"工具 '{tool_name}' 可用")
        else:
            logger.warning(f"工具 '{tool_name}' 未在服务端注册")
        return is_available

    def call_get_weather(self, city: str) -> str or None:
        """调用服务端的 get_weather 工具，查询指定城市天气"""
        tool_name = "get_weather"
        if not self.check_tool_availability(tool_name):
            return None

        try:
            # 直接调用服务端已注册的工具函数。
            # 真实项目里，这一步通常由 MCP 客户端经由 stdio 或 HTTP 传输层去完成。
            weather_result = self.available_tools[tool_name](city)
            logger.info(
                f"成功获取 {city} 天气数据，返回结果长度：{len(weather_result)}"
            )
            return weather_result
        except Exception as exc:
            logger.error(f"调用 {tool_name} 工具失败：{str(exc)}")
            return None


def run_client_demo():
    """客户端演示：初始化客户端，依次查询多城市天气并格式化输出"""
    logger.info("初始化 MCP 天气客户端...")
    client = MCPWeatherClient(mcp)

    # 调用天气查询工具（支持 Beijing、Shanghai、Guangzhou 等英文城市名）
    target_cities = ["Beijing", "Shanghai"]
    for city in target_cities:
        logger.info(f"\n========== 查询 {city} 天气 ==========")
        weather_data = client.call_get_weather(city)
        if weather_data:
            # 格式化输出结果（可选，方便阅读）
            formatted_data = json.dumps(
                json.loads(weather_data), indent=4, ensure_ascii=False
            )
            print(f"格式化天气结果：\n{formatted_data}")
        print("-" * 50)


if __name__ == "__main__":
    logger.info("启动 MCP 天气客户端...")
    run_client_demo()

"""
【输出示例】
2026-03-13 11:09:46.119 | INFO     | __main__:<module>:75 - 启动 MCP 天气客户端...
2026-03-13 11:09:46.119 | INFO     | __main__:run_client_demo:57 - 初始化 MCP 天气客户端...
2026-03-13 11:09:46.119 | INFO     | __main__:run_client_demo:63 -
========== 查询 Beijing 天气 ==========
2026-03-13 11:09:46.119 | INFO     | __main__:check_tool_availability:32 - 工具 'get_weather' 可用
2026-03-13 11:09:46.830 | INFO     | McpServer:get_weather:84 - 查询 Beijing 天气结果：{'coord': {'lon': 116.3972, 'lat': 39.9075}, 'weather': [{'id': 804, 'main': 'Clouds', 'description': '阴，多云', 'icon': '04d'}], 'base': 'stations', 'main': {'temp': 4.94, 'feels_like': 4.03, 'temp_min': 4.94, 'temp_max': 4.94, 'pressure': 1027, 'humidity': 41, 'sea_level': 1027, 'grnd_level': 1021}, 'visibility': 10000, 'wind': {'speed': 1.39, 'deg': 6, 'gust': 1.02}, 'clouds': {'all': 100}, 'dt': 1773371280, 'sys': {'type': 1, 'id': 9609, 'country': 'CN', 'sunrise': 1773354606, 'sunset': 1773397087}, 'timezone': 28800, 'id': 1816670, 'name': 'Beijing', 'cod': 200}
2026-03-13 11:09:46.830 | INFO     | __main__:call_get_weather:46 - 成功获取 Beijing 天气数据，返回结果长度：570
格式化天气结果：
{
    "coord": {
        "lon": 116.3972,
        "lat": 39.9075
    },
    "weather": [
        {
            "id": 804,
            "main": "Clouds",
            "description": "阴，多云",
            "icon": "04d"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 4.94,
        "feels_like": 4.03,
        "temp_min": 4.94,
        "temp_max": 4.94,
        "pressure": 1027,
        "humidity": 41,
        "sea_level": 1027,
        "grnd_level": 1021
    },
    "visibility": 10000,
    "wind": {
        "speed": 1.39,
        "deg": 6,
        "gust": 1.02
    },
    "clouds": {
        "all": 100
    },
    "dt": 1773371280,
    "sys": {
        "type": 1,
        "id": 9609,
        "country": "CN",
        "sunrise": 1773354606,
        "sunset": 1773397087
    },
    "timezone": 28800,
    "id": 1816670,
    "name": "Beijing",
    "cod": 200
}
"""
```

这个文件容易让人误会，这里需要讲清楚：它的重点是演示：

- 服务端如何暴露工具
- 客户端如何发现工具
- 工具如何被调用

但它的实现方式是：

- `from McpServer import mcp`
- 直接读 `mcp._tools`
- 同进程内直接调用函数

所以它更像：**MCP 思路演示版客户端**，而不是：**真正按协议通过网络或子进程传输连接到独立服务端的客户端**。也正因为如此，它很适合入门，但不适合被误当成“正式 MCP 网络调用案例”。

#### 更贴近真实项目的客户端：McpClientAgent.py

【案例源码】`案例与源码-2-LangChain框架/11-mcp/McpClientAgent.py`

```python
"""
【案例】基于 mcp.json + LangChain Agent 的 MCP 客户端（LLM + MCP 工具）

对应教程章节：
- 第 20 章 - MCP 模型上下文协议 → 6、案例实战：本地 MCP 天气服务与客户端
- 第 21 章 - Agent 智能体 → 5、实操与案例（5.4 Agent + MCP）

知识点速览：
- 从同目录的 mcp.json 加载 MCP 服务配置，使用 langchain_mcp_adapters 的 MultiServerMCPClient 连接多台
  MCP 服务器并获取工具列表，再交给 LangChain 的 create_tool_calling_agent + AgentExecutor，形成
  「LLM + MCP 工具」的对话 Agent。这也是第 21 章里“外部工具接入 Agent”的代表案例。
- mcp.json 是“客户端侧的连接配置约定”，不是 MCP 协议本身。它描述的是“有哪些服务、分别怎么连”，
  例如本仓库里既有网络方式的 weather 服务，也有 stdio 方式的 fetch 服务。
- 流程：加载 mcp.json → 初始化 MultiServerMCPClient → 异步获取 MCP Tools → 创建 DeepSeek 模型与
  提示模板 → 组装 Agent 与 AgentExecutor → 启动命令行聊天循环（输入 quit 退出）。
- 本案例重点展示“把 MCP Tools 交给 LangChain Agent”；Resources 和 Prompts 虽然也是 MCP 能力，
  但这里没有作为主线展开。
- 这个文件延续了仓库里更容易教学的 classic Agent 路线；如果改走更偏 1.x 的直接路线，也常见
  `await client.get_tools()` 之后把工具交给 `create_agent`，再配合 `ainvoke()` / `astream()` 使用。
- 依赖：pip install langchain-mcp-adapters langchain-openai langchain-classic loguru；部分适配器要求 Python 3.12 及以下。需配置环境变量 deepseek-api（或改用其他兼容 OpenAI 的 api_key/base_url）。
"""

import asyncio
import json
import os
from pathlib import Path

from loguru import logger

# 默认 mcp.json 路径（与本文件同目录）
_MCP_JSON_PATH = Path(__file__).resolve().parent / "mcp.json"


def load_servers(file_path: str | Path | None = None) -> dict:
    """
    加载 MCP 服务器配置。
    :param file_path: 配置文件路径，默认使用同目录下的 mcp.json
    :return: 完整配置字典，如 {"mcpServers": {"weather": {...}, "fetch": {...}}}

    这里读取的是“客户端如何连接服务”的约定配置，而不是协议本体。
    """
    path = Path(file_path) if file_path else _MCP_JSON_PATH
    if not path.exists():
        logger.warning(f"未找到 mcp 配置文件: {path}")
        return {"mcpServers": {}}
    with open(path, "r", encoding="utf-8") as f:
        config = json.load(f)
    logger.info(
        f"已加载 mcp 配置: {path}，共 {len(config.get('mcpServers', {}))} 个服务"
    )
    return config


async def run_chat_loop(config_path: str | Path | None = None) -> None:
    """
    启动并运行一个基于 MCP 工具的聊天 Agent 循环。
    该函数会：1）加载 MCP 服务器配置；2）初始化 MCP 客户端并获取工具；
    3）创建基于 DeepSeek 的语言模型和 Agent；4）启动命令行聊天循环；5）退出时清理资源。
    """
    try:
        from langchain_mcp_adapters.client import MultiServerMCPClient
    except ImportError as e:
        logger.error(
            "请先安装 langchain-mcp-adapters: pip install langchain-mcp-adapters（部分环境需 Python 3.12 及以下）"
        )
        raise e

    from langchain_openai import ChatOpenAI
    from langchain_classic.agents import AgentExecutor, create_tool_calling_agent
    from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

    config = load_servers(config_path)
    servers = config.get("mcpServers", {})
    if not servers:
        logger.warning("mcp.json 中未配置任何服务，无法获取 MCP 工具")
        return

    # 初始化 MCP 客户端：connections 就是 mcp.json 中的 mcpServers 字典
    # 每个条目描述一台 MCP 服务该如何连接，例如 stdio 子进程或 HTTP/SSE 地址
    client = MultiServerMCPClient(connections=servers)

    # 按官方默认用法，MultiServerMCPClient 是无状态的；获取工具时使用异步接口即可
    tools = await client.get_tools()
    if not tools:
        logger.warning(
            "未从 MCP 服务获取到任何工具，请确认服务已启动且 mcp.json 配置正确"
        )
        return

    logger.info(f"已获取 {len(tools)} 个 MCP 工具: {[t.name for t in tools]}")

    # 语言模型（DeepSeek，与截图一致；可改为其他 OpenAI 兼容接口）
    llm = ChatOpenAI(
        model="deepseek-v4-flash",
        api_key=os.getenv("deepseek-api"),
        base_url="https://api.deepseek.com",
    )

    # 对话提示：系统提示要求使用工具完成用户请求，agent_scratchpad 供 Executor 填入中间步骤
    prompt = ChatPromptTemplate.from_messages(
        [
            ("system", "你是一个有用的助手，需要使用提供的工具来完成用户请求。"),
            ("human", "{input}"),
            MessagesPlaceholder(variable_name="agent_scratchpad"),
        ]
    )

    agent = create_tool_calling_agent(llm, tools, prompt)
    agent_executor = AgentExecutor(
        agent=agent,
        tools=tools,
        verbose=True,
        handle_parsing_errors="解析用户请求失败，请重新输入清晰的指令",
    )

    logger.info("\n MCP Agent 已启动，请先输入一个提问给(LLM+MCP)，输入 'quit' 退出")

    while True:
        try:
            user_input = input("\n您: ").strip()
            if not user_input:
                continue
            if user_input.lower() == "quit":
                logger.info("已退出")
                break
            result = agent_executor.invoke({"input": user_input})
            output = result.get("output", result)
            print(f"\nAgent: {output}")
        except KeyboardInterrupt:
            logger.info("已退出")
            break


def main() -> None:
    asyncio.run(run_chat_loop())


if __name__ == "__main__":
    main()
```

这个案例更贴近真实项目，因为它做了下面这条完整链路：

1. 读取 `mcp.json`
2. 用 `MultiServerMCPClient` 连接服务
3. 通过 `get_tools()` 拿到 MCP 工具
4. 把工具交给 LangChain Agent
5. 让 Agent 在对话中实际使用这些工具

这个文件最值得学习的地方有两个：

**第一，它说明 MCP 和 Agent 是怎么接起来的。**  
MCP 不负责帮你规划，也不负责帮你推理；它负责把工具接进来。真正决定“什么时候调用天气工具”的，是 Agent。

**第二，它说明 LangChain 对 MCP 的支持已经不只停留在工具发现。**  
根据 LangChain 官方文档，除了 `get_tools()`，现在还可以：

- `get_resources()`
- `get_prompt()`
- 使用 stateful session
- 处理 logging / elicitation / structured content

不过本章主线，还是以 **MCP 工具接入 Agent** 为重点，这也是最适合入门先掌握的第一步。

这里再补一个会话相关的细节：

不少适配器会把“获取工具并调用工具”封装成按需连接的路径。多数普通工具这样用就够了；如果 Server 依赖长期会话状态，就要按文档使用 `async with client.session(...)` 等写法维持会话，再在这个会话里读取资源、提示词或调用工具。

### 测试建议与学习顺序

建议按下面顺序跑这一章案例：

1. **先看 `McpServer.py` + `McpClient.py`**  
    先建立“服务端暴露工具、客户端发现并调用”的直觉。
    
2. **再看 `McpServerByFastMCP.py`**  
    建立对 `tool / resource / prompt` 三类能力的整体认识。
    
3. **再看 `McpServerWeatherByFastMCP.py` + `mcp.json`**  
    理解独立服务和客户端配置。
    
4. **最后跑 `McpClientAgent.py`**  
    看 LangChain Agent 怎么把 MCP 工具真正用起来。
    

如果你想更贴近官方生态调试方式，还可以了解 **MCP Inspector**：

- 官方工具文档：[https://modelcontextprotocol.io/docs/tools/inspector](https://modelcontextprotocol.io/docs/tools/inspector)

它适合做这些事情：

- 查看服务器有哪些 Tools / Resources / Prompts
- 手工测试工具参数
- 看服务端日志和通知

这对排查“到底是服务端没暴露出来，还是客户端没连上”非常有帮助。