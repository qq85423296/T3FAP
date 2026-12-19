# T3FAP

T3MT Film Auto Platform，简称 `T3FAP`，是一个面向影视自动化场景的服务，提供资源发现、网盘接入、任务编排与插件扩展能力。

## 官方插件库

当前仓库同时承载两类内容：

- `T3FAP` Docker 镜像的公开部署入口
- 官方远程插件市场目录，位于 [`plugins/`](./plugins)

仓库地址：

- `https://github.com/qq85423296/T3FAP`

插件中心中可直接填写：

- `https://github.com/qq85423296/T3FAP`
- `https://github.com/qq85423296/T3FAP/tree/main/plugins`

当前已适配的资源探索插件：

- `catalog.cctv`
- `catalog.360`
- `catalog.migu`
- `catalog.bilibili`
- `catalog.bangumi_daily`
- `catalog.mango`
- `catalog.iqiyi`
- `catalog.quark`
- `catalog.tencent`
- `catalog.youku`
- `search.pansou`
- `automation.dingtalk_robot`
- `automation.email`
- `automation.feishu_bot`
- `automation.webhook`
- `automation.wecom_app`
- `assistant.wecom_bot`

## Docker 镜像与安装（v3.1.8）

三个模板任选一个，保存为原项目目录中的 `compose.yaml`。安装后可从左上角检查版本并手动升级主应用。定时更新默认关闭。

| 模板 | 数据库与默认目录 |
| --- | --- |
| [默认 MySQL](./compose.yaml) | `./mysql-data`、`./data`、`./downloads`；路径可通过 `.env` 指定 |
| [MySQL 分目录](./compose-t3fap-mysql.yaml) | `./mysql-data`、`./logs`、`./packages`、`./runtime`、`./downloads` |
| [SQLite](./compose-t3fap-sqlite.yaml) | `./runtime/t3mt-next.db`、`./logs`、`./packages`、`./downloads`，无需 MySQL |

### 新安装

MySQL 用户先在同目录复制 [`.env.example`](./.env.example) 为 `.env` 并设置 `MYSQL_PASSWORD` 和 `MYSQL_ROOT_PASSWORD`。使用两组独立随机长密码，建议使用字母数字，避免连接串中的特殊字符。SQLite 不需要这两项。新安装默认运行数据库迁移；已有实例务必保留原迁移设置，原来关闭的继续使用 `T3MT_RUN_MIGRATIONS=0`。默认服务端口 8521，可通过 `T3FAP_PORT` 调整。按需设置 `T3MT_PUBLIC_BASE_URL` 为客户端可访问的地址。不要公开 `.env`。

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

访问 `http://NAS地址:8521`。更新代理使用独立内部网络和自动初始化的共享令牌卷，不要映射 8787 端口。**代理挂载 Docker 套接字，有主机级控制能力**，仅使用可信镜像；主应用不挂载套接字。若不接受该权限，不要启动代理，改用手动拉取更新。

### 老用户：一次性接入在线更新

**不要盲目覆盖旧配置。** 先保存原 Compose、`.env` 并备份数据库及应用数据，在原目录、原项目名称下操作。核对实际挂载源、端口、服务名、数据库连接和自定义启动参数。原公开配置曾使用 `/vol2/1000/docker/t3fap/mysql-data`、`/vol2/1000/docker/t3fap/data`、`/vol1/1000/downloads/t3mt/strm`；默认模板已改为相对路径，仅默认模板适用，旧用户需分别设置 `T3FAP_MYSQL_PATH`、`T3FAP_DATA_PATH`、`T3FAP_DOWNLOADS_PATH` 指向自己的原目录。分目录方案请直接沿用原挂载。不要在升级时切换数据库类型或改密码。

最稳妥的办法是保留旧服务，仅合入模板中主应用的三个 `T3FAP_` 环境项、令牌只读挂载和 `update-control` 网络，再合入完整的 `t3fap-update-agent` 服务、内部网络定义与两个命名卷。若主应用服务名不是 `t3fap`，同步调整代理的 `T3FAP_UPDATE_SERVICE` 和 `T3FAP_UPDATE_APP_URL`。确认无误后在原项目执行：

```sh
docker compose config --quiet
docker compose pull t3fap t3fap-update-agent
docker compose up -d --no-deps t3fap t3fap-update-agent
docker compose ps
```

以上命令假设原数据库正在运行，主服务名为 `t3fap`。不要执行 `down -v`。发生容器重名时先核实旧容器的 Compose 项目和服务标签、数据目录及端口，不要直接删除。找不到令牌时检查两端是否使用同一令牌卷、代理是否健康及目录权限；无需手填或公开令牌。更新代理自身与 Compose 配置变更仍需手动重新部署。

### 镜像源与更新

默认使用 `ghcr.io/qq85423296/t3fap:latest` 和同仓库的 `updater-latest`。如需切换南京大学镜像，在 `.env` 一起设置（同步进度以镜像站为准）：

```dotenv
T3FAP_IMAGE=ghcr.nju.edu.cn/qq85423296/t3fap:latest
T3FAP_UPDATER_IMAGE=ghcr.nju.edu.cn/qq85423296/t3fap:updater-latest
```

主应用和代理的目标镜像必须同源。设置 `T3FAP_AUTO_UPDATE_ENABLED=true` 才会开启定时自动更新；保留默认值仍可手动一键更新。发现版本依赖公开更新日志，能发现版本不代表本机代理可用。

### 飞牛安装

本次仅发布 Compose 配置，尚未发布签名的 v3.1.8 飞牛安装包。

飞牛安装包与 Compose 部署二选一，勿在同一端口重复安装。FPK 的升级请用原应用的升级入口，先备份配置和数据。构建素材 ZIP 不能作为 FPK 安装。请核实包来源和校验值，签名与实机兼容性以实际发布说明为准。

## 开发规则

- 任何插件功能、行为、按钮、任务动作、配置或对外文案的调整，都必须同步升级该插件版本号。
- `plugin.json` 里的 `version` 要和后端 `plugin_version` 保持一致。
- 提交前执行 `python tools/validate_plugin_versions.py` 做一次版本一致性校验。
- 调整完成后请提交并推送到远程仓库，避免远端仍停留在旧版本。

## 第三方插件开发文档

这个仓库同时也可以作为第三方插件示例仓库。想要开发新的市场插件、任务插件、网盘插件或其他扩展插件，可以先阅读这些文档：

- [插件开发总览](./docs/plugins/README.md)
- [插件规范与规则](./docs/plugins/rules.md)
- [最小 catalog 插件示例](./docs/plugins/examples/minimal-catalog-plugin.md)
- [最小 task 插件示例](./docs/plugins/examples/minimal-task-plugin.md)
- [最小 drive 插件示例](./docs/plugins/examples/minimal-drive-plugin.md)

当前仓库中的 [`plugins`](./plugins) 目录已经包含多份可直接参考的市场资源插件实现，适合在此基础上继续扩展第三方来源。
