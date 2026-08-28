# NetBox MCP Server Azure 部署指南（ACR + Web App for Containers）

本文档描述将 NetBox MCP Server 以自有 Docker 镜像部署到 Azure 的标准方式：
- 镜像仓库：Azure Container Registry (ACR)
- 运行平台：Azure App Service (Web App for Containers)
- 入站认证：App Service Authentication (Easy Auth, Microsoft Entra ID)
- 出站认证：MCP 服务访问 NetBox 使用 API Token

## 1. 目标架构

1. 本地或 CI 构建镜像并推送到 ACR。
2. Web App 从 ACR 拉取镜像并启动容器。
3. Web App 使用 HTTP 方式对外提供 MCP 端点（通常为 /mcp）。
4. Easy Auth 保护 Web App 入站请求。
5. 容器内部通过 NETBOX_URL + NETBOX_TOKEN 访问 NetBox API。

## 2. 前置条件

1. 已有 Azure 订阅与资源组。
2. 已有 ACR。
3. 已有 App Service Plan（Linux）。
4. 已有 Web App（Linux 容器）。
5. 已创建 Entra 应用注册，用于 Easy Auth。
6. 已准备 NetBox 只读 API Token。

## 3. 构建并推送镜像到 ACR

示例命令（请替换变量值）：

```bash
RG=rg-netbox
ACR_NAME=terateams
IMAGE_REPO=netbox-mcp-server
IMAGE_TAG=1.0.0

az acr login -n "$ACR_NAME"

docker build -t "$ACR_NAME.azurecr.io/$IMAGE_REPO:$IMAGE_TAG" .
docker push "$ACR_NAME.azurecr.io/$IMAGE_REPO:$IMAGE_TAG"
```

## 4. Web App 容器部署关键配置

### 4.1 容器镜像

将 Web App 镜像设置为：
- `DOCKER|<acr-login-server>/netbox-mcp-server:<tag>`

示例：
- `DOCKER|terateams-agecg8aabhe2cgcg.azurecr.io/netbox-mcp-server:1.0.0`

### 4.2 应用配置（App Settings）

至少配置以下项：

```env
TRANSPORT=http
HOST=0.0.0.0
WEBSITES_PORT=8000
NETBOX_URL=https://your-netbox.example.com/
NETBOX_TOKEN=<your-netbox-readonly-token>
VERIFY_SSL=true
LOG_LEVEL=INFO
WEBSITE_AUTH_PRM_DEFAULT_WITH_SCOPES=https://<your-app>.azurewebsites.net/mcp/user_impersonation
```

说明：
1. App Service 容器部署必须使用 HTTP 传输，不使用 stdio。
2. `HOST=0.0.0.0` 让容器在 App Service 网络环境中可被探测。
3. `WEBSITES_PORT` 必须与应用监听端口一致。
4. `WEBSITE_AUTH_PRM_DEFAULT_WITH_SCOPES` 控制 `/.well-known/oauth-protected-resource/mcp` 和 `WWW-Authenticate` 挑战头中的 scope。MCP 客户端会用它来发起登录。
5. 对 VS Code 的 MCP OAuth，建议 scope 与 `resource` 使用同源 URL 命名空间，例如：`https://<your-app>.azurewebsites.net/mcp/user_impersonation`。仅使用 `api://<client-id>/user_impersonation` 可能导致 `AADSTS9010010`。

## 5. ACR 拉取认证（系统分配身份）

推荐使用 Web App 的系统分配托管身份从 ACR 拉取镜像。系统身份绑定在 Web App
资源上，随 Web App 移动资源组或订阅，避免依赖旧订阅中的 UAMI 资源引用。

配置步骤：
1. 在 Web App 启用系统分配身份。
2. 在 ACR 作用域授予该系统身份 `AcrPull` 角色。
3. Web App 容器配置启用 `acrUseManagedIdentityCreds=true`。
4. 不设置 `acrUserManagedIdentityID`，让 Web App 使用自身的系统身份。

示例：

```bash
RG=rg-netbox
APP=netbox-mcp-server
ACR_NAME=terateams

# 启用 Web App 的系统分配身份
az webapp identity assign -g "$RG" -n "$APP"
SYSTEM_PRINCIPAL_ID=$(az webapp identity show -g "$RG" -n "$APP" --query principalId -o tsv)

# 读取 ACR 资源 ID
ACR_ID=$(az acr show -g "$RG" -n "$ACR_NAME" --query id -o tsv)

# 给系统身份赋予 AcrPull（已存在会报冲突，可忽略）
az role assignment create \
   --assignee-object-id "$SYSTEM_PRINCIPAL_ID" \
   --assignee-principal-type ServicePrincipal \
   --role AcrPull \
   --scope "$ACR_ID"

# 启用 Web App 使用系统身份拉取 ACR；不设置 acrUserManagedIdentityID
az webapp config set -g "$RG" -n "$APP" \
   --generic-configurations '{"acrUseManagedIdentityCreds": true}'
```

如果从 UAMI 切换到系统分配身份，应先完成系统身份的 `AcrPull` 授权并验证镜像
正常运行，再移除 Web App 上的旧 UAMI 引用。

## 6. Easy Auth（Entra ID）

入口建议：
1. 在 Web App 中启用 Authentication。
2. 身份提供方使用 Microsoft。
3. 将未认证请求行为设置为返回 401（不要重定向登录页）。
4. 在 Allowed Audiences 中配置你的 API Audience（如 `api://<app-client-id>`）。

为什么建议 401：
1. MCP 客户端通常期望 API 风格失败码。
2. `302 RedirectToLoginPage` 会导致非交互式客户端认证失败。

## 7. 运行与发布建议

1. 每次发布使用新镜像标签（避免仅用 latest）。
2. 发布后强制重启 Web App，确保拉取到新镜像。
3. 使用 Deployment Slot 做预发布验证。
4. NetBox Token 放在 Key Vault 或 App Settings（密文），不要写入镜像。
5. 对外暴露场景结合 Access Restrictions、Private Endpoint 或 APIM/WAF。

