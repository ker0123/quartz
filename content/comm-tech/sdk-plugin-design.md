---
title: 一种支援外部插件开发的软件设计模式
date: 2026-12-15
tags:
  - sdk
  - plugin
  - rust
---

最近在开发一个 "基座" 软件本身. 预想中软件只作为通讯器和解析器, 具体执行内容使用配置文件描述.

但开发到一半, 试着使用的时候, 发现这个 "具体执行内容" 是一个 **状态机**, 且经常需要 **读写状态** 和根据状态进行 **条件判断**. 无法再当作配置文件来写了.

有考虑过外接 lua 脚本. 但为了提高一致性, 希望使用相同语言来写复杂的逻辑判断, 最终选择了 sdk 加 plugin 的方式.

<!--more-->

## 时序图

```mermaid
sequenceDiagram
    autonumber
    participant Host as 宿主程序 (app-host)
    participant SDK as sdk 模块 (plugin-sdk)
    participant Plugin as 插件业务 (demo-plugin)
    participant Config as 配置与数据 (plugin.toml / data_dir)

    Note over Host,Config: 1. 宿主启动: 静态扫描 (零进程开销)
    Host->>Config: 扫描并读取各插件 plugin.toml 与用户配置
    Config-->>Host: 返回元信息, protocol_version, 默认配置, 命令列表
    Host->>Host: 校验版本并注册命令表 (此时不启动插件进程)

    Note over Host,Config: 2. 触发命令: 懒加载启动 (跳过双向握手)
    Host->>Host: 用户触发命令, 合并默认配置与用户配置, 分配 data_dir
    Host->>Plugin: spawn 启动插件 (通过环境变量/参数传入 config 与 data_dir)
    Plugin->>SDK: main() 调用 sdk::run_plugin(MyPlugin)
    SDK->>SDK: 解析初始化上下文 Context (config / data_dir), 监听 stdin

    Note over Host,Config: 3. 业务执行与数据持久化 (可循环多次)
    Host->>Host: 构造 Request::Execute(cmd, payload) 并序列化
    Host->>SDK: 通过 stdin 发送 Execute 帧
    SDK->>SDK: 反序列化得到 Request::Execute
    SDK->>Plugin: 回调 on_execute(ctx, cmd, payload)
    opt 插件需要读写持久化状态
        Plugin->>Config: 通过 ctx.data_dir() 读写专属数据目录
        Config-->>Plugin: 返回状态/缓存数据
    end
    Plugin-->>SDK: 返回 Result#lt;String, String#gt;
    SDK->>SDK: 包装为 Response::Result/Error 并序列化
    SDK->>Host: 通过 stdout 写回响应帧
    Host->>Host: 反序列化得到强类型 Response 结果

    Note over Host,Config: 4. 退出阶段
    Host->>Host: 构造 Request::Shutdown 并序列化
    Host->>SDK: 通过 stdin 发送 Shutdown 帧
    SDK->>SDK: 反序列化得到 Request::Shutdown
    SDK-->>Plugin: 跳出消息循环, run_plugin() 返回
    Plugin-->>Host: 进程退出 (exit 0), 宿主 wait() 回收资源
```

### 补充说明

- sdk 模块与插件模块属于同一实体.
- 隐藏了 api 模块, 宿主和插件都使用它包装和解析通讯消息
- 必须得指出, 插件设计上进行了控制反转, 插件运行主体为 sdk 模块, 运行期间, 插件本身代码只负责实现 sdk 的回调函数

## 其他

设计的时候想的是用 rust 语言实现. 实际上这种设计换成什么语言都可以, 甚至宿主和插件可以用不同的语言来写, 只要开发了对应语言的 sdk 和 api 即可

两个程序实体之间的交流稍微不好处理, 可以用管道. 如果语言相同的话, 语言内部应该能做特殊的, 更加方便的处理.
