---
order: 4
---

# 从源码启动

本页面将指导您通过源代码来部署和启动 LynkAuth。

## 准备环境

| 环境 | 必须 | 版本 |
| --- | --- | --- |
| Python | 是 | ≥3.10 |
| MySQL | 否 | ≥5.7 / ≥8.0 |
| Redis | 否 | ≥2.8 |

## 下载源代码

- **git**

```bash
git clone https://github.com/Jitaimei-Studio/LynkAuth
```

- [**GitHub release**](https://github.com/Jitaimei-Studio/LynkAuth/releases)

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

## 启动

```bash
python main.py
```