---
order: 3
---

# 快速开始

本页面将指导您使用 LynkDoc。

## 准备环境

| 环境 | 必须 | 版本 |
| --- | --- | --- |
| Python | 是 | ≥3.8 |

## 下载源代码

- **git**

```bash
git clone https://github.com/Jitaimei-Studio/LynkDoc
```

- [**GitHub release**](https://github.com/Jitaimei-Studio/LynkDoc/releases)

## 虚拟环境（可选）

### 创建虚拟环境

```bash
python -m venv .venv
```

### 激活虚拟环境

- **Windows**

```bash
.venv\Scripts\activate
```

- **MacOS** / **Linux**

```bash
source .venv/bin/activate
```

## 安装依赖

```bash
pip install -r requirements.txt
```

## 构建

```bash
python main.py
```

命令会先打印 banner，然后扫描 `docs/`，把所有源文件复制到 `dist/`，再把
HTML 渲染到对应位置。

```text
----------
LynkDoc version 0.1.26120801
Copyright (c) 2026 Jitaimei Studio
https://github.com/Jitaimei-Studio/LynkDoc
----------
  source     /Users/you/LynkDoc/docs
  output     /Users/you/LynkDoc/dist

  building 10 page(s) in 2 locale(s) ...

  done in 0.18s  ->  dist
  10 page(s), generated at /Users/you/LynkDoc/dist
```


::: tip 边写边看
加上 `--serve` 可以在 `http://127.0.0.1:8080` 预览。预览服务是可选的，构建本身不需要它。
:::

## 命令行参数

| 参数 | 说明 |
| --- | --- |
| `python main.py` | 使用当前目录的 `config.json` 构建 |
| `--src <dir>` | 覆盖 `srcDir` |
| `--out <dir>` | 覆盖 `outDir` |
| `--config <file>` | 指定其他配置文件 |
| `--serve` | 构建后启动预览服务 |
| `--port <n>` | 预览端口，默认 `8080` |
| `--clean` | 清空输出目录后重新构建（默认增量覆盖） |
| `--version` | 输出版本号 |

## 目录结构

```text
LynkDoc/
├── main.py              # 命令行入口
├── config.json          # 站点配置
├── lynkdoc/             # 构建器实现
│   ├── config.py        # 默认值与配置归一化
│   ├── markdown.py      # Markdown 渲染管线
│   ├── highlight.py     # 语法高亮
│   ├── site.py          # 扫描、路由、侧边栏
│   ├── render.py        # HTML 模板
│   └── assets/          # 主题 CSS + JS
└── docs/                # 你的内容
    ├── logo.png
    ├── en/
    │   ├── index.md
    │   └── guide/
    │       ├── intro.md
    │       └── pic1.png
    └── zh-cn/
        └── guide/
            └── intro.md
```

## 页面的构建过程

1. `docs/` 下的所有文件先被复制到 `dist/`，包括 `.md` 文件，这样"查看
   Markdown"按钮始终指向真实存在的文件。
2. 每个 Markdown 文件渲染后写入 `dist/<路径>/<文件名>.html`。
3. 导航由目录树自动生成，无需手写侧边栏（也可手动配置）。

::: warning 保持目录整洁
一个目录会成为一个侧边栏分组，每个 Markdown 文件成为其中一个条目。文件名以
`_` 或 `.` 开头的文件会被忽略，可以用来放草稿。
:::