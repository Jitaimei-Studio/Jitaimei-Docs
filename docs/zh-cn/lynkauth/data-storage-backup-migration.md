---
order: 10
---

# 数据存储、备份与迁移

本页面说明 LynkAuth 的数据存储和备份、迁移操作。

## 数据分布

| 数据 | 位置 |
| --- | --- |
| 全部业务数据（用户、身份、会话、客户端、令牌、授权、公告、审计、TOTP 密钥、登录设备、找回密码票据） | 数据库 |
| 头像、品牌图、渠道图标 | 默认在数据库；`image_mode=filesystem` 时在 `data/images/` |
| 运行配置、JWT 密钥、管理员密码哈希、上游凭据、邮件模板 | `config.json` |
| 备份文件 | `data/backups/*.zip` |
| DB-IP Lite 数据库 | `data/geoip/dbip-city-lite.mmdb`（可在后台下载/更新） |

默认配置下，迁移需要 `config.json` + `data/`（包含数据库与文件）。也可以直接用 11.2 的全量 zip 备份恢复。

若已把 `storage.image_mode` 切为 `filesystem`，还需要一并复制 `data/images/`（否则头像、品牌图、渠道图标会 404）；此时数据库里不再保留图片副本。

`config.json` 里的 `security.secret_key` 必须与数据库一起迁移，否则已绑定的两步验证会失效（用户需重新绑定）。

## 备份与恢复

后台 → 备份，可选择备份范围（`config.json`、数据库、`data` 目录，默认全选）、备份位置（本地 `/data`、WebDAV、S3）以及自动备份时间点（每天/每周/每月/每年，可配置多个时分秒，按服务器本地时间执行）。手动备份按钮始终可用。

备份文件为 `lynkauth-backup-YYYYMMDD-HHMMSS.zip`，内部包含：

| 路径 | 内容 |
| --- | --- |
| `manifest.json` | 格式、版本、时间、范围与计数 |
| `config.json` | 配置与密钥（可选） |
| `database.json` | 逐表导出的行数据（可选） |
| `data/...` | 头像、品牌图、渠道图标等文件（可选） |

SQLite 模式下导出 `data` 时会自动排除数据库文件及其 `-wal`/`-shm` 附属文件；`backups/`、`geoip/` 与 `logs/` 也不会重复打包。

恢复需输入 `RESTORE`：会先恢复 `config.json`（随后重载配置与数据库连接），再在事务内重建数据表、解压 `data/` 文件，最后撤销所有会话并清空缓存。远端上传失败不会丢失本地副本，设置页会给出提示。

## 迁移

1. 停止旧实例。
2. 复制 `config.json` 到新机器同位置（或通过 `LYNKAUTH_CONFIG` 指向它）。
3. 复制 `data/sqlite.db`（MySQL 则 `mysqldump` 后导入）。
4. 如域名/端口变化，修改 `server.issuer` 与 `server.port`；`cookie_secure` 按新环境调整。
5. 启动新实例，访问 `/api/public/health` 确认数据库连接正常。

## 升级注意

- 新增的数据表会自动创建；已有表缺少的新增列（如 `refresh_tokens.family_id`、`login_devices.label`、`sessions.auth_time`、`clients.backchannel_logout_uri`）会在启动时通过 `ALTER TABLE` 自动补齐。跨大版本升级前仍建议先备份。
- 公开提供的 `config.json` 只保存默认值与空密钥，`jwt` 密钥对、`security.secret_key` 在首次启动时自动生成并写回本地副本。删除 `jwt` 段会让所有已签发令牌失效，下游需要重新登录；`security.secret_key` 变更会使已加密的 TOTP 密钥无法解密。