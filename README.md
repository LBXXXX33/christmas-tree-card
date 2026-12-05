# 3D 粒子圣诞树贺卡（双版本）

包含网上最火的两款 3D 粒子圣诞树贺卡，纯静态 HTML（无需打包构建），可直接部署到公网发给朋友。

## 文件说明
- `index.html`：双版本入口页 + 专属贺卡链接生成器（可自定义收件人、祝福语、默认配色）。
- `classic.html`：版本一 · 经典粉/金星光粒子树（双螺旋丝带、底部波纹光环、飘雪、内置八音盒）。
- `gesture.html`：版本二 · 手势控制 + 悬浮照片粒子树（支持握拳聚树、张手炸开、捏合看照片，且保留全套触屏兜底）。

## 本地预览
在当前目录运行任意静态服务器（**不要直接双击 `file://` 打开**，否则 ES Module 和摄像头权限会被浏览器拦截）：

```bash
python -m http.server 8765
```

然后在浏览器打开：`http://localhost:8765`

## 如何自定义
1. **定制祝福语**：直接在 `index.html` 填写收件人和祝福语，点击复制链接即可；也可手动拼接 URL 参数：`?to=名字&msg=祝福语&theme=pink`（或 `gold`）。
2. **更换照片（版本二）**：
   - 本地临时体验：点击页面底部 `📸 换照片` 按钮直接选本地图片。
   - 永久部署：把图片放到同级目录（如 `photos/1.jpg`），在 `gesture.html` 中找到 `CONFIG.photos` 数组填入路径即可。

## 免费部署上线（微信可直接点开，推荐）
本项目已内置本地 Three.js（位于 `lib/three/`）并移除海外字体依赖，微信内打开秒加载。

### 方式 A：腾讯云 EdgeOne Pages（国内访问最快，推荐）
1. 登录腾讯云 EdgeOne Pages 控制台。
2. 新建项目，选择「直接上传文件夹 / 静态资源」。
3. 把整个 `christmas-tree-card` 文件夹拖进去部署，等待 1 分钟即可获得免费 `https://` 链接。

### 方式 B：Cloudflare Pages（免备案，拖文件夹即用）
1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**。
2. 把整个 `christmas-tree-card` 文件夹拖进去，点击 **Deploy site** 即可获得免费 `https://...pages.dev` 链接。

> 注意：不要把单个 `.html` 文件直接发到微信，微信会当成“本地文档”拦截；请把部署后的 `https://...` 网址发给朋友。
