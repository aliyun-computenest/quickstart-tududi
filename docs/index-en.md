# Tududi Compute Nest Deployment Guide

## About the Service

Tududi is an MIT-licensed, self-hosted GTD task manager. It brings tasks, projects, notes, and recurring plans into a single web interface, organizes them by areas, goals, and tags, and supports CalDAV calendar sync. All accounts and data stay on your own instance.

This Compute Nest service deploys Tududi 2.1.5 on a single ECS instance. The ECS image already includes PostgreSQL and Docker Compose.

The entry point is port 3002 of the instance public IP. Sign in with the administrator email you provided at deployment and the administrator password shown in the service instance outputs.

## Billing

Using this template to build a service does not incur charges. Deploying a service instance incurs resource costs:

- ECS instance (minimum 2 vCPU, 4 GiB memory)
- System disk (fixed at 200 GiB ESSD)
- Public bandwidth (fixed at 5 Mbps)

Both pay-as-you-go and subscription billing are supported. The estimated cost is shown before you confirm the order.

## RAM Permissions

If you create the service instance with a RAM user, attach the following policies to that user first.

| Policy | Purpose |
| --- | --- |
| AliyunECSFullAccess | Manage ECS resources |
| AliyunVPCFullAccess | Manage VPC resources |
| AliyunROSFullAccess | Manage ROS resources |
| AliyunComputeNestUserFullAccess | Manage Compute Nest user-side resources |

## Deployment Steps

1. Open the Compute Nest instance creation page, choose a region, and fill in the instance type, instance password, and administrator email. You can create a new VPC or use an existing VPC and vSwitch.

   [Deployment link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-e7226b5bec20499c8e1b)

   ![Create service instance](create-instance.png)

2. Review the price, click **Next: Confirm Order**, accept the service agreement, and click **Create Now**.

3. Wait until the instance is deployed. Then open the **Outputs** section of the instance details and note `tududi_3002_url`, the administrator email note, and `AdminPassword`.

4. Open the URL (`http://<public-IP>:3002`), sign in with your administrator email and the password from Outputs, and create your first task.

   ![Tududi task view](app.png)

## First Use

### 1. Sign in and create a task

Sign in with the administrator email from the deployment parameters and the password from Outputs. Tududi organizes work as Inbox → projects/areas → goals. Capture items in the Inbox first, then assign them to projects and due dates as needed.

### 2. Administrator password

The administrator password is generated randomly and is reset to the value shown in Outputs on every redeployment. Treat the Outputs value as authoritative. Change it inside the app after the first login; a later redeployment will still reset it to the Outputs value.

### 3. Data persistence

Tasks, projects, and notes live in the PostgreSQL volume `tududi_pgdata`. Attachments are stored in `/opt/tududi/uploads` and backups in `/opt/tududi/backups`. `docker compose down` or an instance reboot keeps the data; releasing the service instance deletes the system disk and everything on it, so back up these paths regularly.

### 4. Optional integrations

Email notifications, OIDC/SSO, Telegram, Google Calendar, remote CalDAV, and the AI assistant are optional and disabled by default. To enable them, edit `/opt/tududi/.env` on the instance and run:

```bash
cd /opt/tududi && docker compose up -d
```

### 5. Access origin

The public address of the instance is written to `TUDUDI_ALLOWED_ORIGINS` and `BASE_URL` during deployment, so the browser can open the service directly. If you later change the public IP or bind a domain, update both values and restart the containers.

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| VpcOption | Create a new VPC or use an existing one | NewVPC |
| VpcCidrBlock | CIDR block of the new VPC | 192.168.0.0/16 |
| VSwitchCidrBlock | CIDR block of the new vSwitch | 192.168.1.0/24 |
| EcsInstanceType | ECS instance type (minimum 2 vCPU, 4 GiB) | Required |
| InstancePassword | ECS instance login password | Required |
| TUDUDI_USER_EMAIL | Administrator login email | admin@example.com |
| PayType | Billing type | PostPaid |
| ZoneId | Availability zone | Required |
| VpcId / VSwitchId | Existing VPC and vSwitch IDs (when using an existing VPC) | Empty |

## Outputs

| Output | Description |
| --- | --- |
| tududi_3002_url | Tududi URL (port 3002) |
| AdminPassword | Randomly generated administrator password |
| AdminEmailNote | Administrator email explanation |
| PasswordNote | Password reset behavior on redeployment |
| DataPersistenceNote | Data locations and backup advice |
| AccessNote | Access origin auto-configuration |
| OptionalIntegrationNote | Optional integrations and how to enable them |
| SourceLicenseNote | License and upstream attribution |
| DBPassword / SessionSecret / EncryptionKey | Auto-generated database password, session secret, and encryption key |

## Security Notes

- The service is exposed on port 3002 of the public IP; the template security group allows only that port. The administrator account is password-protected, so avoid weak passwords.
- The database password, session secret, and encryption key are generated during deployment and stored in `/opt/tududi/.env` (mode 600). No manual configuration is needed; do not share these values.
- Integrations such as email, Telegram, Google Calendar, CalDAV, and the AI assistant make outbound requests only after you enable them. Without them the instance does not send data to third parties.
- All data lives on the system disk. Releasing the service instance deletes it, so back up `/opt/tududi/uploads` and the `tududi_pgdata` volume beforehand.

## FAQ

**Login says the email or password is wrong.**
Use the value of `TUDUDI_USER_EMAIL` (default `admin@example.com`) and the password shown in `AdminPassword` under Outputs. Redeployment resets the password to that value.

**I forgot the administrator password.**
Check `AdminPassword` in the service instance outputs. On a running instance you can also reset it with `cd /opt/tududi && docker compose exec -T tududi node scripts/user-create.js <email> <new-password> true --update-password`.

**Attachment uploads fail or the disk is full.**
Attachments are stored in `/opt/tududi/uploads` on the fixed 200 GiB system disk. Monitor free space and copy backups off the instance regularly.

## Links

- Upstream repository: https://github.com/chrisvel/tududi
- Upstream documentation: https://github.com/chrisvel/tududi#readme
- License: MIT
