# Tududi 计算巢部署文档

## 服务说明

Tududi 是一款 MIT 许可开源自托管的 GTD 任务管理工具：把任务、项目、笔记与循环计划集中在一个 Web 界面里管理，按区域（Area）、目标（Goal）、标签组织，并支持 CalDAV 日历同步，所有账号与数据都保存在实例本机。

本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Tududi 2.1.5、PostgreSQL 与 Docker Compose 运行环境。

访问入口为实例公网 IP 的 3002 端口。打开地址使用部署时填写的管理员邮箱与输出中的管理员密码登录。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（最低 2 vCPU、4 GiB 内存）
- 系统盘容量（模板固定 200 GiB ESSD）
- 公网带宽（模板固定 5 Mbps）

计费方式支持按量付费和包年包月，预估费用会在部署前实时展示。

## RAM账号所需权限

若使用 RAM 用户创建服务实例，需要在创建服务实例前为该 RAM 用户添加相应权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器 ECS 的权限 |
| AliyunVPCFullAccess | 管理专有网络 VPC 的权限 |
| AliyunROSFullAccess | 管理资源编排 ROS 的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务用户侧资源的权限 |

## 服务实例部署流程

### 部署步骤

1. 打开计算巢服务实例创建页面，选择部署地域，填写实例规格、实例密码与管理员登录邮箱。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7226b5bec20499c8e1b)

   ![创建服务实例](create-instance.png)

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `tududi_3002_url` 访问地址、管理员邮箱说明与 `AdminPassword`。

4. 用浏览器打开输出中的访问地址（`http://<实例公网IP>:3002`），使用部署时填写的管理员邮箱与输出中的管理员密码登录，创建第一个任务。

   ![Tududi 任务界面](app.png)

## 首次使用说明

### 1. 登录并创建第一个任务

用部署参数里的管理员邮箱 + 输出中的管理员密码登录。Tududi 以「Inbox → 项目/区域 → 目标」的层级组织任务，先把待办录入 Inbox，再按需要分配到具体项目与截止日期。

### 2. 管理员密码

管理员密码由系统随机生成，每次重新部署都会重置为输出页展示的值，因此请以服务实例输出为准。建议登录后尽快在应用内修改为自行保管的口令；修改后如果再次重新部署，密码仍会回到输出页展示的值。

### 3. 数据持久化

任务、项目与笔记数据保存在 PostgreSQL 数据卷 `tududi_pgdata`，附件保存在 `/opt/tududi/uploads`，备份文件放在 `/opt/tududi/backups`。执行 `docker compose down` 或重启实例不会丢数据；释放服务实例会连同系统盘一起删除，请定期备份上述目录。

### 4. 修改运行参数

邮件通知、OIDC/SSO、Telegram、Google 日历、远程 CalDAV、AI 助手等均为可选功能，默认关闭。如需启用，登录实例编辑 `/opt/tududi/.env`，然后执行：

```bash
cd /opt/tududi && docker compose up -d
```

### 5. 访问地址与跨域

部署时已自动把实例公网地址写入 `TUDUDI_ALLOWED_ORIGINS` 与 `BASE_URL`，直接用浏览器打开即可。如果之后更换了公网 IP 或绑定了域名，需要同步修改这两个值并重启容器。

## 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| VpcOption | 网络类型，新建 VPC 或使用已有 VPC | NewVPC |
| VpcCidrBlock | 新建 VPC 的网段 | 192.168.0.0/16 |
| VSwitchCidrBlock | 新建交换机的网段 | 192.168.1.0/24 |
| EcsInstanceType | ECS 实例规格，最低 2 vCPU 4 GiB | 无 |
| InstancePassword | 实例登录密码 | 无 |
| TUDUDI_USER_EMAIL | 管理员登录邮箱 | admin@example.com |
| PayType | 付费类型 | PostPaid |
| ZoneId | 可用区 | 无 |
| VpcId / VSwitchId | 已有 VPC 与交换机 ID（选择已有 VPC 时填写） | 空 |

## 输出说明

| 输出 | 说明 |
| --- | --- |
| tududi_3002_url | Tududi 访问地址（端口 3002） |
| AdminPassword | 系统随机生成的管理员密码 |
| AdminEmailNote | 管理员邮箱说明 |
| PasswordNote | 管理员密码重置规则说明 |
| DataPersistenceNote | 数据目录与备份说明 |
| AccessNote | 访问地址与跨域自动配置说明 |
| OptionalIntegrationNote | 可选集成开关说明 |
| SourceLicenseNote | 开源许可与来源说明 |
| DBPassword / SessionSecret / EncryptionKey | 数据库口令与会话/加密密钥（自动生成） |

## 安全与使用说明

- 访问地址为实例公网 IP 的 3002 端口，模板安全组只放行该端口；管理员账号有密码鉴权，请勿使用弱口令。
- 数据库口令、会话密钥与加密密钥在部署时自动生成并写入 `/opt/tududi/.env`（权限 600），无需手工配置，也不要随意外传。
- 邮件、Telegram、Google 日历、CalDAV、AI 助手等集成开启后，实例会主动访问对应外部服务；未开启时不会向第三方发送数据。
- 所有数据保存在系统盘，释放服务实例会一并删除，请提前备份 `/opt/tududi/uploads` 与 `tududi_pgdata` 数据卷。

## 常见问题

**登录提示邮箱或密码错误？**
邮箱为部署参数 `TUDUDI_USER_EMAIL` 的取值（默认 `admin@example.com`），密码在服务实例输出的 `AdminPassword` 中；重新部署后密码会回到输出页展示的值。

**忘记管理员密码？**
在服务实例输出页查看 `AdminPassword`。如果实例仍保留，也可以在实例内执行 `cd /opt/tududi && docker compose exec -T tududi node scripts/user-create.js <邮箱> <新密码> true --update-password` 重置。

**上传附件失败或空间不足？**
附件保存在 `/opt/tududi/uploads`，系统盘固定 200 GiB，请留意剩余空间；备份文件建议定期转存到实例外部。

## 官方链接

- 官方仓库：https://github.com/chrisvel/tududi
- 官方文档：https://github.com/chrisvel/tududi#readme
- 许可证：MIT
