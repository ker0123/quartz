---
title: "学习使用 lua ---- 写 wezterm 配置"
date: 2026-12-01
tags:
  - lua
  - wezterm
---

感觉很多厉害软件的配置都是用 lua 写的, neovim, wezterm. 甚至一些游戏, 比如 <<潜渊症>>. 得学!

<!--more-->

## lua 笔记

### 值和类型

lua 是动态类型语言, 但并不是像 python 一样, 所有值都是 python 对象. lua 有 8 种基本类型:

- nil: 类似于 nulptr
- boolen: true/false
- string
- function
- userdata
- thread
- table

- number: integer, float

### 环境和全局环境

lua 使用环境前缀来区分变量作用域, 任意 var 实际上都是 _ENV.var. lua 使用环境来决定可见性.

### 零散语法

- lua 使用 `[[]]` 来包裹多行原始字符串.


## 基本配置

```lua
-- Pull in the wezterm API
local wezterm = require 'wezterm'

-- This will hold the configuration.
local config = wezterm.config_builder()

-- This is where you actually apply your config choices.

-- For example, changing the initial geometry for new windows:
config.initial_cols = 120
config.initial_rows = 28

-- or, changing the font size and color scheme.
config.font_size = 10
config.color_scheme = 'AdventureTime'

-- Finally, return the configuration to wezterm:
return config
```
