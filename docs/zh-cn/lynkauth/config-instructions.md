---
order: 5
---

# 配置文件说明

本页面介绍 LynkAuth 的关键配置文件 `config.json` 。

## 加载规则

- 默认读取项目根目录的 `config.json`；可用环境变量 `LYNKAUTH_CONFIG` 指定其他路径（相对路径会基于项目根目录解析）。
- 文件缺失 → 用默认值生成；字段缺失 → 用默认值补全并写回；未知字段 → 运行时忽略，但**保留在文件中**。
- 写入采用“临时文件 + 原子替换”，写入前会把损坏的旧文件重命名备份。
- 后台“设置”页保存的字段会立即写入 `config.json` 并生效；例外是 `server.host` / `server.port`（保存后界面会提示需重启进程）和数据库切换（会强制重新登录）。

::: warning 注意
`config.json` 中含 JWT 私钥、管理员密码哈希等高度敏感的配置，**不要直接与他人分享**。
:::

## `brand`（品牌）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `name` | `LynkAuth` | 平台名称 |
| `tagline` | `{"zh-CN":"统一身份认证平台","en":"Unified identity platform"}` | 登录页副标题，多语言对象；某语言留空时该语言界面不显示 |
| `logo` | `/media/logo.png` | Logo 地址；在后台重新上传后变为 `/branding/logo?v=...` |
| `background_image` | `""` | 登录页背景图；上传后为 `/branding/background?v=...` |
| `theme_color` | `#5b7cfa` | 主题色 |
| `footer_text` | `""` | 页脚版权/说明文案 |
| `footer_links[]` | 使用协议、隐私政策两条 | 页脚链接：`id`、`label`（多语言，某语言留空则该语言下隐藏此链接）、`type`（`doc` 内置页 / `external` 外链）、`doc`、`url`、`new_tab` |
| `robots_txt` | 内置默认规则 | 原样输出到 `/robots.txt`，最多 4000 字符 |
| `terms.mode` | `internal` | `internal` 使用内置页面；`external` 跳转外部地址 |
| `terms.url` | `""` | `mode=external` 时的跳转地址 |
| `terms.title` | 多语言标题 | 协议页标题 |
| `terms.content` | 多语言 Markdown | 协议正文，支持 Markdown |
| `terms.updated_at` | `0` | 最后更新时间戳（秒），后台保存时自动写入 |
| `privacy.*` | 同上 | 隐私政策，字段结构与 `terms` 一致 |


## `server`（服务）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `host` | `127.0.0.1` | 监听地址，修改后需重启 |
| `port` | `2501` | 监听端口，修改后需重启 |
| `issuer` | `http://127.0.0.1:2501` | **必须**与外部访问地址完全一致（不带尾斜杠、不带路径）。它会出现在 discovery、ID Token 的 `iss` 与所有端点地址中 |
| `cookie_secure` | `false` | 是否给 Cookie 加 `Secure`。生产使用 HTTPS 时应设为 `true` |
| `enforce_host` | `false` | 强制 `Host` 请求头与 `issuer` 的域名/端口完全一致（`/api/public/health` 豁免） |
| `ip.mode` | `auto` | `auto`：仅当直连对端在 `trusted_proxies` 内才信任转发头；`header`：总是信任转发头；`remote`：只用 TCP 对端地址 |
| `ip.header` | `X-Forwarded-For` | 读取真实 IP 的请求头名 |
| `ip.index` | `-1` | 取值位置：`0` 为最左侧，`-1` 为最右侧（最近一层代理） |
| `ip.trusted_proxies` | `["127.0.0.1/32","::1/128"]` | 可信代理 CIDR 列表，仅 `mode=auto` 时参与判断 |

## `admin`（管理员）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `password_hash` | 首次启动生成 | 管理员密码的 PBKDF2-SHA256 哈希 |
| `totp_secret` | `""` | 管理员 TOTP 密钥的 AES-256-GCM 密文，**不要手工编辑** |
| `totp_enabled` | `false` | 管理员是否已启用两步验证 |
| `totp_last_counter` | `0` | 最近一次通过校验的时间步 |
| `totp_confirmed_at` | `0` | 管理员两步验证启用时间（Unix 秒） |

忘记验证器时可停用服务、清空上表四个 `totp_*` 字段后重启。

## `database`（数据库）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `type` | `sqlite` | `sqlite` 或 `mysql` |
| `sqlite_path` | `sqlite.db` | 固定为 data 目录内的文件名，后台不可修改；实际路径为 `<data_dir>/sqlite.db` |
| `mysql.host` / `port` | `127.0.0.1` / `3306` | MySQL 地址 |
| `mysql.user` / `password` | `lynkauth` / `""` | MySQL 账号 |
| `mysql.database` | `lynkauth` | 库名；不存在时尝试自动创建 |
| `mysql.charset` | `utf8mb4` | 连接字符集 |

## `redis`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 关闭时使用进程内内存缓存 |
| `host` / `port` | `127.0.0.1` / `6379` | Redis 地址 |
| `password` | `""` | 密码，无则留空 |
| `db` | `0` | 数据库编号 |
| `prefix` | `lynkauth:` | 键前缀 |
| `timeout` | `3` | 连接/读写超时（秒） |

## `storage`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `data_dir` | `data` | 数据目录，存放 SQLite 文件与 `backups/` |
| `image_mode` | `database` | 图片存放位置：`database` 以 base64 入库；`filesystem` 写入 `<data_dir>/images/` |

`image_mode=filesystem` 时目录结构为 `images/avatars/`、`images/brand/`、`images/channels/`。两种模式共用同一套读取接口（`/avatar/{id}`、`/branding/{kind}`、`/channel-icon/{token}`），**切换只影响之后的写入**。

## `session`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `ttl_hours` | `72` | 普通登录会话有效期（小时） |
| `remember_ttl_hours` | `720` | 勾选“记住我”后的会话有效期（小时，30 天） |
| `idle_timeout_hours` | `168` | 空闲超时（小时）：超过该时长未使用的会话会被注销；`0` 关闭检查 |
| `cookie_name` | `lynkauth_session` | 会话 Cookie 名称，仅允许字母/数字/下划线/连字符，3–32 位 |
| `same_site` | `lax` | `lax` / `strict` / `none`；设为 `none` 时必须同时开启 `cookie_secure` |

## `tokens`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `access_ttl` | `3600` | Access Token 有效期（秒） |
| `id_ttl` | `3600` | ID Token 有效期（秒） |
| `refresh_ttl` | `2592000` | Refresh Token 有效期（秒） |
| `code_ttl` | `600` | 授权码有效期（秒） |

## `registration`（用户注册）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 是否开放自助注册；关闭后注册页显示“已关闭” |
| `require_email` | `false` | 开启后，自助注册必须填写并验证邮箱；通过上游首次登录自动创建的账号可暂不绑定，登录后在控制台提示补绑 |

## `password_policy`（密码）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `min_length` / `max_length` | `8` / `128` | 密码长度范围 |
| `min_classes` | `3` | 至少使用的字符种类数（大写、小写、数字、特殊符号），取值 0–4，0 表示不限制 |

## `username_policy`（用户名）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `min_length` / `max_length` | `3` / `32` | 用户名长度范围 |
| `pattern` | `^[A-Za-z0-9_.-]+$` | 用户名正则；`admin` 始终为保留字 |

## `avatar`（头像）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `max_size_kb` | `512` | 头像文件大小上限（KB） |
| `size_px` | `256` | 最大边长（像素）；超过会在浏览器端等比缩小为 WebP 后再上传 |

## `email`（邮件）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 是否启用邮件能力；关闭后不提供邮箱验证码入口 |
| `mode` | `smtp` | `smtp` / `resend` / `console`（只打印到终端，便于本地调试） |
| `from_name` / `from_address` | `LynkAuth` / `""` | 发件人显示名与地址 |
| `reply_to` | `""` | 回复地址，留空则不设置 |
| `smtp.host` / `smtp.port` | `""` / `465` | SMTP 服务地址与端口 |
| `smtp.username` / `smtp.password` | `""` | SMTP 凭据 |
| `smtp.security` | `ssl` | `ssl`（465）/ `starttls`（587）/ `none`（25，内网） |
| `smtp.timeout` | `15` | 发送超时（秒） |
| `resend.api_key` | `""` | Resend API Key |
| `resend.endpoint` | `https://api.resend.com/emails` | Resend 接口地址 |
| `code_ttl_minutes` | `10` | 验证码有效期（分钟） |
| `code_length` | `6` | 验证码位数（4–10） |
| `max_attempts` | `5` | 单个验证码允许的校验失败次数 |
| `resend_interval` | `60` | 同一邮箱的重发冷却（秒） |
| `domain_mode` | `none` | `none` 不限制；`whitelist` 仅允许列表内域名；`blacklist` 拒绝列表内域名 |
| `domains[]` | `[]` | 域名列表，可写 `example.com` 或 `@example.com` |
| `templates` | 内置中英文模板 | 验证码邮件模板，按语言分组的 `subject` / `html` / `text` |
| `login_code` | `true` | 是否允许“验证码登录” |
| `login_alert` | `false` | 是否发送“新设备登录提醒”邮件 |
| `security_alert` | `true` | 是否在密码或登录邮箱变更后向原邮箱发送“敏感信息更改提醒” |
| `alert_templates` | 内置中英文模板 | 登录提醒模板，结构同上 |

## `captcha`（人机验证）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `provider` | `none` | `none` / `cap` / `turnstile` |
| `cap.endpoint` | `""` | Cap 服务地址 |
| `cap.site_key` / `cap.secret_key` | `""` | Cap 站点公钥与私钥 |
| `turnstile.site_key` / `turnstile.secret_key` | `""` | Cloudflare Turnstile 密钥 |
| `scenarios.login` | `false` | 登录时是否要求人机验证 |
| `scenarios.register` | `false` | 注册时是否要求 |
| `scenarios.email_code` | `false` | 发送邮箱验证码时是否要求 |
| `scenarios.sensitive` | `true` | 管理端确认弹窗、控制台敏感操作是否要求人机验证 |

## `upstreams`（第三方登录渠道）

| 字段 | 说明 |
| --- | --- |
| `id` / `key` | 内部标识与 URL 片段（`/oauth/upstream/{key}/start`），创建后不可修改 |
| `name` | 展示名称（普通字符串，登录页按钮上显示） |
| `preset` | `github` / `microsoft` / `custom`，决定默认端点与映射 |
| `icon` | 图标标识（`github` / `microsoft` / `globe`） |
| `enabled` | 是否在登录页展示 |
| `client_id` / `client_secret` | 上游应用凭据 |
| `authorization_url` / `token_url` / `userinfo_url` / `email_url` | OAuth2/OIDC 端点；`email_url` 仅 GitHub 这类需要单独取邮箱的服务使用 |
| `scopes` | 空格分隔的 scope 字符串 |
| `auth_style` | 令牌请求的客户端认证方式：`post` / `basic` |
| `pkce` | 是否在上游流程中使用 PKCE |
| `auto_register` | 首次登录是否自动创建本地账号 |
| `trust_email` | 是否信任上游返回的邮箱视为已验证 |
| `extra_authorize_params` | 追加到授权 URL 的查询串，例如 `prompt=consent` |
| `mapping` | 字段映射：`id`、`username`、`name`、`email`、`email_verified`、`avatar`，值为上游 JSON 中的字段路径 |
| `created_at` / `updated_at` | 时间戳（秒） |

内置预设的默认值在 `backend/config.py` 的 `DEFAULT_CONFIG.upstreams` 中，可直接参考。

## `announcements`（公告）

数组，每项包含：`id`、`title`（多语言）、`content`（多语言 Markdown）、`level`（`info` / `warning` / `danger`）、`enabled`、`dismissible`、`allow_html`、`created_at`、`updated_at`。公告由后台维护，通常无需手工编辑。

## `audit`（审计日志）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 是否记录审计日志 |
| `retention_days` | `90` | 保留天数 |
| `geo_enabled` | `true` | 是否异步补全 IP 属地 |
| `geo_endpoint` | `https://v2.xxapi.cn/api/ip` | 属地查询接口 |
| `geo_rate_per_second` | `20` | 全局查询速率上限（令牌桶） |
| `geo_timeout` | `5` | 查询超时（秒） |
| `geo_cache_ttl` | `86400` | 同一 IP 的属地缓存时间（秒） |

## `rate_limit`（速率限制）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关 |
| `login_per_minute` | `10` | 同 IP 每分钟登录尝试次数 |
| `register_per_hour` | `5` | 同 IP 每小时注册次数 |
| `email_code_per_hour` | `10` | 同 IP 每小时发送验证码次数 |
| `email_code_per_email_hour` | `5` | 同一邮箱每小时发送验证码次数 |
| `token_per_minute` | `120` | 单个客户端每分钟令牌请求次数 |
| `token_ip_per_minute` | `600` | 单 IP 每分钟令牌请求次数（失败也计入） |

## `i18n`（国际化）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `default` | `en` | 无法判定语言时使用的语言；前端在语言包加载失败时同样回退到英语 |
| `supported` | `["zh-CN","en"]` | 支持的语言列表。新增语言需要同时新增 `frontend/js/i18n/<locale>.js` 词典 |

## `jwt`

| 字段 | 说明 |
| --- | --- |
| `private_key_pem` | RSA 2048 私钥（PKCS#8 PEM），首次启动自动生成 |
| `public_key_pem` | 对应公钥，用于 JWKS 与验签 |
| `kid` | 公钥 SHA-256 前 9 字节的 base64url，自动生成 |

## `security`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `secret_key` | 首次启动生成 | 32 字节随机密钥的 base64 |
| `csp_extra` | `[]` | 额外允许的脚本/样式来源（人机验证与 https 图片默认放行） |
| `allow_private_outbound` | `true` | 是否允许服务端请求内网地址 |

## `password_reset`（重置密码）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 是否开放找回密码；同时要求 `email.enabled=true` 否则仍关闭 |

## `mcp`

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `false` | 是否启用 `/mcp` |
| `tokens[]` | `[]` | 多令牌列表：`id`、`note`、`access`（readonly/limited/full）、`token_hash`（SHA-256）、`hint`、`created_at`、`expires_at`、`last_used_at` |
| `tool_prefix` | `false` | 为所有工具名加 `lynkauth_` 前缀 |

## `applications`（自助接入下游应用）

| 键 | 默认值 | 说明 |
|---|---|---|
| `enabled` | `false` | 是否允许用户自助创建下游应用 |
| `require_approval` | `true` | 用户提交或修改后是否要管理员审核 |
| `max_per_user` | `5` | 每个用户最多申请的应用数量，`0` 表示不限制（硬上限 1000） |

## `passkey`（通行密钥）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 是否允许注册与使用通行密钥 |
| `skip_totp` | `false` | 通行密钥验证成功时是否跳过 TOTP 二次验证 |

## `backup`（备份）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `scope.config` / `scope.database` / `scope.data` | `true` | 备份范围：配置、数据库、data 目录 |
| `destination` | `local` | `local` / `webdav` / `s3` |
| `webdav.url` / `username` / `password` / `path` | `""` / `lynkauth` | WebDAV 目标与子目录 |
| `s3.endpoint` / `region` / `bucket` | `""` / `us-east-1` / `""` | S3 目标；endpoint 留空时使用 AWS 默认地址 |
| `s3.access_key` / `secret_key` / `prefix` / `path_style` | `""` / `lynkauth` / `true` | S3 凭据与对象前缀 |
| `password` | `""` | 备份压缩包密码 |
| `auto` | `false` | 是否启用自动备份 |
| `schedules[]` | `[]` | `frequency`（daily/weekly/monthly/yearly）、`weekday`、`day`、`month`、`hour`、`minute`、`second`、`last_run` |

## `update`（检查更新）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `auto` | `true` | 每小时检查一次 GitHub Releases |
| `channel` | `stable` | `all` 所有更新 / `stable` 仅正式版 / `none` 不检查 |
| `repo` | `Jitaimei-Studio/LynkAuth` | 检查的仓库 |

## `geo`（IP属地查询）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 是否查询 IP 属地 |
| `mode` | `dbip` | `dbip`（内置 DB-IP Lite）/ `xxapi` / `custom` |
| `endpoint` | XXAPI 地址 | `custom` 时必填；`dbip` 时忽略 |
| `expression` | `data.country+data.city` | `custom` 的 JSON 路径表达式，用 `+` 拼接 |
| `rate_per_second` | `50` | 仅 `xxapi` / `custom` 生效 |
| `timeout` / `cache_ttl` | `5` / `86400` | 请求超时与结果缓存（秒） |

## `export` 与 `deletion`（个人数据导出与自助注销）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `export.enabled` | `true` | 允许用户自助导出个人数据（需邮件可用） |
| `deletion.enabled` | `true` | 允许用户自助注销 |
| `deletion.grace_days` | `7` | 冷静期天数；`0` 表示立即注销 |
| `deletion.allow_cancel` | `true` | 冷静期内登录是否撤销注销 |
| `deletion.purge_audit` | `true` | 删除账号时是否同时清理其审计日志 |
