# Cloudflare Pages 部署说明

## 快速部署

### 方式一：直接上传（最简单）

1. 访问 https://dash.cloudflare.com/
2. 登录你的 Cloudflare 账户
3. 点击左侧菜单的 **Pages**
4. 点击 **Create a project**
5. 选择 **Upload assets**
6. 将 `index.html` 文件拖拽到上传区域
7. 输入项目名称（例如：arabic-text-converter）
8. 点击 **Deploy site**

### 方式二：通过 Git 仓库（推荐）

1. 将代码推送到 GitHub/GitLab/Bitbucket 仓库
2. 在 Cloudflare Dashboard 中进入 **Pages**
3. 点击 **Create a project** → **Connect to Git**
4. 选择你的 Git 提供商并授权
5. 选择你的仓库
6. 配置构建设置：
   - **Framework preset**: None
   - **Build command**: （留空）
   - **Build output directory**: `/` 或留空
7. 点击 **Save and Deploy**

部署完成后，Cloudflare 会提供一个 `*.pages.dev` 的免费域名。

## 自定义域名

1. 在项目设置中点击 **Custom domains**
2. 添加你的域名
3. 按照提示配置 DNS 记录

## 注意事项

- 这是一个纯静态 HTML 应用，无需构建步骤
- 所有功能都在客户端完成，无需后端服务器
- 支持 HTTPS，由 Cloudflare 自动提供

