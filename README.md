# RMOS 用户服务器

RMOS 用户服务器是一套可独立部署的矿场管理系统，适合矿场主在自己的服务器、NAS、云主机或 Windows 电脑上运行，用于统一管理矿机。网页端即可完成矿机接入、飞行表、超频、插件、用户计费与备份恢复等日常运维。运行方式是自建服务端+矿机安装客户端。

**单用户自用永久免费！**

**注意AMD显卡用户暂时不要使用，未对AMD显卡进行适配，可能存在问题！**

**本项目完全由AI完成，经过长时间迭代自用，功能已经趋于稳定，但不能保证完全没有bug。**

**本项目初衷是摆脱在线OS系统经常崩溃耽误调试，所以做成了本地部署的方式。本地服务器与总服务器的连接仅有心跳和计费查询功能。其他功能均以从github获取json和文件的方式进行更新。**

矿机端卸载RMOS指令： rmos --uninstall，卸载后可恢复原版OS服务。


## 主要功能

- **Linux 矿机一条命令接入**：控制台生成接入码后按页面命令安装。Windows客户端有开发计划但是短期内不会推出。
- 有局域网模式，开启后局域网矿机自动搜寻服务器，不怕服务器IP变换。
- 多矿场、多矿机管理，实时查看在线状态、算力、温度、功耗与显卡信息。同服务器矿场可在用户之间共享。（需要运营模式才可以创建普通用户）
- 飞行表兼容HiveOS、超频参数多状态管理、多种协议VPN、矿机可使用自定义插件、vBIOS管理(暂未开放刷写)、临时矿机调试链接、在线SSH、临时SSH链接、Telgram/QQ机器人。
- 服务器、矿机客户端均支持在线更新。
- 原生超频工具可以实现超过499的核心偏移、显存锁频405、设定核心目标电压等操作。

- **技巧提示**：如果多个场地想免费使用过同一个RMOS服务器，可以使用免费的异地局域网组网工具，比如tailscale等，具体用法可以咨询AI。


## 服务端部署要求

- 服务端占用资源极少，低配设备也可以流畅运行。
- **Linux / NAS**：Ubuntu 20.04 / 22.04 / 24.04（x86_64），或支持 Docker Compose 的主机 / NAS / 路由器。
- **Windows** exe版：Windows 10 / 11 x64 或 Server 2016+；需要 Microsoft Edge WebView2 运行时（Win10/11 一般已预装）。windows设备也可以安装docker来运行docker版本。
- 可访问外网（初始化时需完成平台注册，连接不上平台将无法继续）。
- 放通端口：`18808`（网页控制台）、`19808`（平台通信）、`19809`（矿机通信）、`21080-21089`（客户端与工具下载，Docker/Linux 版使用）。
- 平台接入地址由系统内置，安装后自动获取并注册，**不可修改**。

## 部署方式

### Ubuntu / Linux 直接部署（推荐）

在服务器上执行一条命令：

```bash
curl -fsSL https://github.com/renminos/rmos-tools/releases/latest/download/rmos-server-install.sh | sudo bash
```

安装完成后打开 `http://服务器IP:18808`，按引导完成首次初始化。

### Docker 部署

**方式一：Docker Hub 镜像（推荐，任意 Docker 主机 / NAS）**

```bash
docker pull renminos/rmos-server:latest
docker run -d --name rmos-server \
  --restart unless-stopped \
  -p 18808:18808 -p 19809:19809 -p 21080-21089:21080-21089 \
  -e RMOS_MODE=slave -e RMOS_ENV=prod \
  -e RMOS_ADMIN_USER=admin -e RMOS_ADMIN_PASS='请改成强密码' \
  -v "$PWD/rmos-data:/app/data" \
  renminos/rmos-server:latest
```

**方式二：docker compose（推荐长期使用）**

```yaml
services:
  rmos-server:
    image: renminos/rmos-server:latest
    container_name: rmos-server
    restart: unless-stopped
    ports:
      - "18808:18808"          # 网页控制台
      - "19809:19809"          # 矿机通信（必须放通）
      - "21080-21089:21080-21089"
    environment:
      RMOS_MODE: slave
      RMOS_ENV: prod
      RMOS_ADMIN_USER: admin
      RMOS_ADMIN_PASS: "请改成强密码"   # 仅首次初始化用，向导里会重设
    volumes:
      - ./data:/app/data       # 数据、控制台、一键升级都在这，删容器不丢数据
    healthcheck:
      test: ["CMD", "/app/rmos-healthcheck"]
      interval: 10s
      timeout: 3s
      retries: 12
```

```bash
docker compose up -d                    # 首次：拉取镜像并启动
docker compose pull && docker compose up -d   # 升级
```

镜像同时发布 `:latest` 与版本号标签（如 `renminos/rmos-server:0.16.15.1`），生产环境建议固定版本号。

**方式三：离线 Docker 发布包（无法访问 Docker Hub / 群晖无外网）**

```bash
curl -fLO https://github.com/renminos/rmos-server/releases/latest/download/rmos-server-docker.tar.gz
tar -xzf rmos-server-docker.tar.gz && cd docker
cp .env.example .env
docker compose up -d --build
```

数据保存在 `docker/data/`，容器会随主机重启自动恢复运行；控制台「服务器版本」里的一键升级会把新版本写进该目录，重建容器也不会退回旧版。

### Windows 单程序部署

1. 从 [Releases](https://github.com/renminos/rmos-server/releases) 下载 `rmos-server.zip`，解压到任意目录（例如 `D:\RMOS`）——解压后只有一个 `rmos-server\` 文件夹，里面只有 `rmos-server.exe` 和说明文件。
2. 双击 `rmos-server\rmos-server.exe`：窗口出现并自动拉起服务器。
3. 防火墙弹窗勾选**专用网络**允许（`18808` 控制台、`19809` 矿机、`19808` 平台通信）。
4. 点窗口里的「打开网页控制台」，或浏览器访问 `http://127.0.0.1:18808/`。
5. 需要开机自动运行，就打开窗口里的 **开机自启动** 开关（写在当前用户 `HKCU\...\Run`，免管理员）。

Windows 版要点：

- **数据在 `C:\ProgramData\RMOS\userserver`**（可用 `RMOS_WINSERVER_HOME` 覆盖）：删掉程序目录不丢数据；同机多份程序共用这一份数据，配合固定端口与单实例锁，**一台设备只运行一个 RMOS**。旧便携版把数据放在程序目录 `data\` 的，首次启动会自动迁移（原目录保留）。

## 矿机接入

在控制台矿场页面生成接入码，然后按页面给出的一条命令在矿机上执行（Linux）。安装脚本会写入守护服务并自动注册到本服务器；接入后即可在控制台看到矿机状态、显卡、算力与温度。
linux类矿机卸载客户端指令：rmos --uninstall，卸载后会恢复原版OS服务。

## 首次初始化

第一次打开控制台会进入初始化向导：

1. **服务器注册名称**：注册后不可修改，会展示给矿机安装页面。
2. **管理员账号与密码**：本服务器唯一管理员（临时默认 `admin / rmos123456`，向导里必须改成正式密码）。
3. **公网域名 / IP 与端口**：可先跳过，之后在「平台管理 → 平台设置」中修改。
4. **运营模式**：
   - 运营模式：开放普通用户注册，所有设备按档位计费；
   - 自用模式：不开放注册，提供免费矿机额度。
5. **自动完成平台注册**：无需填写平台地址或密钥，连接成功后方可继续。

> 向导完成前，服务器会保持「等待初始化」状态：平台同步、内容同步与客户端版本轮询都不会启动。

也可以选择「从备份恢复」，上传加密备份文件并输入备份密码。若旧服务器仍在运行，请先停止旧服务器并等待至少 1 小时，再由新服务器接管。

## 计费说明

### 本服务器缴费
- 自用模式永久免费（未使用收费功能情况下）；
- 由总服务器提供的内网穿透等功能是收费的，默认关闭；收费主要针对使用了总服务器端的网络资源等情况，未使用到总服务器资源的各种功能，均是永久免费；
- 运营模式按服务器当日在线矿机峰值计费：

 - 运营模式：无免费额度，从第 1 台矿机开始计费；  每 10 台为一个计费档位，每档 `0.25 USD/天`； 公式：`费用 = ⌈(当日峰值 − 免费额度) ÷ 10⌉ × 0.25`。
 - 「平台管理 → 计费中心」顶部可查看平台账户余额、今日应缴费用与最近同步时间。

### 运营模式下用户向服务器用户收费

管理员可在计费中心设置：

- 本机用户免费矿机数（默认 10 台）；
- 每档矿机数（默认 10 台）；
- 每档日费（默认 `0.30 USD/天`）；
- 管理员可创建充值码用于用户充值余额；

每个用户按当日在线矿机峰值计费，前 N 台免费，超出部分按档位取整收费；余额不足时用户无法进行任何挖矿类操作，但仍会新增计费，逾期5天矿机强制下线；

## 升级

- **Linux / Docker**：在「平台概况 → 服务器版本」点升级即可一键更新；升级期间服务短暂中断，完成后自动恢复。
- **Windows**：点升级后服务器把校验通过的新版本暂存到数据目录的 `upgrade\`，回到窗口点 **重启并更新**（若不点，下次启动程序时自动完成）：程序先把自己改名备份，再放上新版本并自动重启，窗口与服务端**同一个文件一起更新**；旧文件在下次启动时清理，失败会自动回滚。
- **矿机客户端**：控制台矿机详情页可单个升级；Linux 也可用「SSH 手动升级指令」，Windows 矿机重新下载客户端后覆盖安装。

## 常见问题

**矿机一直离线？** 检查矿机网络能否访问本服务器的 `19809` 端口，并确认「平台设置 → 客户端连接地址」填写的地址正确。

**初始化提示无法连接平台？** 请检查服务器是否能正常访问外网（尤其 GitHub），修复网络后重新初始化。

**平台接入地址可以改吗？** 不可以，地址由系统内置并自动注册，设置页仅作只读展示。

**Windows 上双击没反应 / 提示拒绝访问？** 多为安全软件（360 等）拦截，请在安全软件的信任区放行 `rmos-server.exe`；界面打不开时确认已安装 WebView2 运行时，并查看 `C:\ProgramData\RMOS\userserver\gui.log`。

**Windows 上想换端口或数据目录？** 用环境变量覆盖后再启动程序（例如 `set RMOS_SLAVE_ADDR=:8080`），数据目录用 `RMOS_WINSERVER_HOME`。

## 安全建议

- 安装后立即修改默认管理员密码。
- 如无外网链接需要，请不要将 `18808` 控制台端口直接暴露到公网，建议仅内网访问或通过反向代理启用 HTTPS。
- 定期导出加密备份并妥善保管备份密码。
- 生产环境使用高强度随机密码，并建议开启两步验证。
- 矿机侧建议定期运行 `release/security/` 里的安全扫描脚本，排查可疑矿工进程与后门账号。

## 插件开发

插件是在矿机上常驻运行的小程序，用来做抽水（dev fee）统计、算力/份额对账、异常连接画像、看护与告警等；由管理员在「平台管理 → 插件管理」发布，矿场所有者在矿机或批量操作里应用。

完整的插件开发文档（包格式、环境变量、参数、能做什么/不能做什么、可直接改造的示例插件源码、以及"交给 AI 生成插件"的提示词模板）：**[docs/PLUGIN_API.md](https://github.com/renminos/rmos-server/blob/main/docs/PLUGIN_API.md)**（仓库内路径 `docs/PLUGIN_API.md`）。

## 示例图片
<img width="1659" height="629" alt="image" src="https://github.com/user-attachments/assets/325304fe-8cdb-4c7e-bd21-b51dcf5e747a" />

<img width="1535" height="960" alt="矿机界面" src="https://github.com/user-attachments/assets/db555b8c-617a-47e8-8a38-d583548ebd65" />



- QQ机器人
<img width="578" height="519" alt="image" src="https://github.com/user-attachments/assets/0044104a-6b61-4800-a5e5-fd3d568f8e3b" />


## 联系方式
- Discord: https://discord.gg/6TyMkDm796
- Telgram：https://t.me/+ezlR-xfTzS83MjQ1
- QQ群：1136405299
- 使用中出现问题，请在群组中@群主反馈

## 如果您觉得好用，欢迎打赏支持个token费
- BSC USDT：0xA003BFC9AB6CDC7D7fE87d0bed4135Ad873b7805
- ERC USDT: 0xA003BFC9AB6CDC7D7fE87d0bed4135Ad873b7805

