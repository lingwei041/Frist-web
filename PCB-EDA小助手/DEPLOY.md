# 部署说明

本目录本身就是一个可直接发布的静态网站根目录：

```text
PCB-EDA小助手/
├─ index.html     网站全部内容（HTML + CSS + JavaScript + 预置数据）
├─ README.md      项目说明与功能清单
├─ DEPLOY.md      本部署说明
├─ netlify.toml   Netlify 静态发布配置
└─ .nojekyll      避免 GitHub Pages 对静态文件做 Jekyll 处理
```

项目没有构建步骤、Node 依赖、后端服务或环境变量，也不需要配置单页路由重写。只要托管目录能访问 `index.html`，网站就可以运行。

## 1. 本地打开与预览

最简单的方式：直接双击 `index.html`。

如果希望使用 `http://localhost` 预览，可在本目录打开 PowerShell 后运行：

```powershell
python -m http.server 8080
```

然后访问：

```text
http://localhost:8080
```

也可以使用 VS Code 的 Live Server 扩展，但这不是必需条件。

## 2. Netlify 部署

### 方式 A：拖拽部署（最快）

1. 登录 Netlify，进入 **Sites**。
2. 选择 **Add new site → Deploy manually**。
3. 把整个 `PCB-EDA小助手` 文件夹拖入上传区域，或上传桌面的 `PCB-EDA小助手-部署包.zip`。
4. 等待发布完成，Netlify 会分配一个 `https://...netlify.app` 地址。

目录内已提供 `netlify.toml`：

```toml
[build]
  publish = "."
```

构建命令留空，发布目录为当前根目录。

### 方式 B：连接 Git 仓库

把本目录推送到 GitHub、GitLab 或 Bitbucket 后，在 Netlify 中选择 **Import from Git**：

- Build command：留空
- Publish directory：`.` 或留空使用配置

以后每次推送代码即可自动重新发布。

## 3. Cloudflare Pages 部署

### 方式 A：直接上传

1. 登录 Cloudflare 控制台，进入 **Workers & Pages → Create → Pages**。
2. 选择 **Upload assets**。
3. 项目名可填写 `pcb-eda-helper`。
4. 上传 `PCB-EDA小助手` 文件夹，或上传 ZIP 部署包。
5. 点击部署，完成后会得到 `https://项目名.pages.dev`。

### 方式 B：连接 Git 仓库

导入仓库后使用以下设置：

- Framework preset：None
- Build command：留空
- Build output directory：`/`

项目没有构建产物目录，仓库根目录就是网站根目录。

## 4. GitHub Pages 部署

1. 在 GitHub 新建一个空仓库。
2. 在 `C:\Users\18721\Desktop\PCB-EDA小助手` 中打开 PowerShell，执行：

```powershell
git init
git add .
git commit -m "deploy PCB EDA helper"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

3. 打开仓库的 **Settings → Pages**。
4. Source 选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/ (root)`，保存。
5. 等待 Actions 完成，访问 `https://你的用户名.github.io/你的仓库名/`。

目录中的 `.nojekyll` 已确保页面按纯静态文件发布。

## 5. Vercel 部署

### Git 导入

1. 先把本目录推送到 GitHub、GitLab 或 Bitbucket。
2. 登录 Vercel，选择 **Add New → Project** 并导入仓库。
3. Framework Preset 选择 **Other**。
4. Build Command 留空。
5. Output Directory 保持 `.` 或默认根目录。
6. 点击 Deploy。

### 命令行部署（可选）

如果本机已有 Node.js 和 Vercel CLI，可在目录内执行：

```powershell
npx vercel
```

按提示登录并确认项目设置即可。此方式需要联网，但网站运行时不依赖网络。

## 6. 宝塔 / Nginx / 普通虚拟主机

把 `index.html` 上传到站点根目录，例如：

```text
/www/wwwroot/pcb-eda-helper/index.html
```

Nginx 最小配置示例：

```nginx
server {
    listen 80;
    server_name example.com;
    root /www/wwwroot/pcb-eda-helper;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

上传后直接访问域名即可。若使用 HTTPS，请在主机面板或证书管理中配置证书。

## 7. 更新网站

以后只需要用新版 `index.html` 替换服务器或仓库根目录中的同名文件，再重新发布即可。`README.md`、`DEPLOY.md` 和配置附件不会影响网站运行。

## 8. 部署后的数据说明

网站使用浏览器 `localStorage` 保存数据，数据与“访问地址”绑定：

- `file://` 本地打开产生的数据，不会自动出现在 `https://...` 部署地址中。
- `*.netlify.app`、`*.pages.dev`、自定义域名之间也不会自动共享数据。
- 更换域名前，请先在旧地址的“设置”中导出 JSON，再在部署后的网站中导入。

推荐正式使用流程：

1. 从原地址导出 JSON 备份。
2. 部署本目录。
3. 打开新地址并导入 JSON。
4. 之后定期在设置页导出备份。

## 9. 上线前检查

- 首页、元件库、笔记库、电路模板、封装速查、计算工具、设置均可打开。
- 刷新页面后主题、字号和数据仍然保留。
- 新增、编辑、删除内容正常。
- 导出的 JSON 可以重新导入。
- 站点使用 HTTPS 时没有混合内容或外部资源错误。

