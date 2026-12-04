# GitHub Pages 部署

站点是纯静态的，GitHub Pages 完全够用，且自带 https（解封依赖 WebCrypto，必须有 https 或 localhost）。

## 上传什么

仓库根目录只放这几样（`NK-3-deploy.zip` 解压即是）：

```
index.html
archive/        manifest.json + 明文/密文包
assets/         国旗图版
.nojekyll       必须：否则 Jekyll 会忽略某些路径
README.md       可留可删（已去掉密钥）
.gitignore      见下
```

**不要提交 `src/` 与 `tools/keys.json`**：`src/` 是未加密的档案全文，推上去等于把密文的意义抹掉；`keys.json` 是密钥。

```gitignore
src/
tools/keys.json
.preview/
NK-3-deploy.zip
```

## 开 Pages

1. 新建仓库，把上面几项推到 `main` 根目录。
2. 仓库 **Settings → Pages**。
3. **Source** 选 *Deploy from a branch*，Branch 选 `main`，目录选 `/ (root)`，Save。
4. 等 1—2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。
5. 若页面空白，检查浏览器控制台：`archive/` 是否被 .gitignore 误排除、`.nojekyll` 是否存在。

## 之后更新档案

本地改 `src/entries-*.json` → `node tools/seal.mjs .` → 把新的 `archive/` 覆盖进仓库提交即可。

## 注意

- Pages 站点是**公开**的，任何人可下载 `archive/*.gkarc`。密文只是搬运门槛，密钥才是权限。
- Pages 没有后端：聊天室/留言需要外接（Supabase Realtime、Cloudflare Durable Objects 等），或先用仓库的 Discussions 做异步留言板。
