# 刘晓艳行动 · 网页版（从 B 站官方页面导出）

背单词闯关游戏。四级/六级/考研/高中词书，拼写或四选一作答。

## 来源

从 B 站官方试玩页 `https://www.bilibili.com/toy/liuxiaoyan-action/index.html` 导出。
该页登录后会嵌入独立站 iframe（`www.bilibilitoy.com/toy/liuxiaoyan-action/<id>-v<版本>/`），
游戏本体（Godot Web 导出）的资源都在该独立站下，公开可下载，无需 Cookie。

`docs/` 文件：
- `index.html` — 页面壳（已移除跳回 B 站的守卫脚本）
- `index.<hash>.js` — Godot 引擎加载器
- `learning.<hash>.js` — 词库数据
- `wasm.<hash>.data` — 压缩的 WebAssembly 引擎（9MB → 36MB）
- `data.<hash>.data` — 压缩的游戏资源包 pck（51MB → 54MB）
- `index.icon.png` — 图标
- `FETCH_MANIFEST.txt` — 各文件 md5 与大小

浏览器端 `WordAssetFetch` 会把两个 `.data` 用 fflate 解压后交给 Godot，无需服务端。

## 部署到 GitHub Pages

纯静态站点，无需构建：

1. GitHub 新建空仓库（建议名 `liuxiaoyan-action`）
2. 上传本目录全部文件（含隐藏的 `.github` 目录）
3. **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**
4. 推送后 `.github/workflows/pages.yml` 自动发布到 `https://<用户名>.github.io/liuxiaoyan-action/`

首次加载约 65MB 压缩资源，建议 Wi-Fi 下打开。无跨源隔离（COOP/COEP）时 Godot 自动降级为单线程，
GitHub Pages 即可正常运行。

## 进度

存在浏览器 localStorage，换设备或清缓存会丢，游戏顶栏「导出进度」可备份 JSON。

## 版权

游戏由 Git源宝团队制作（B 站 UP 主，mid 38061207），版权见 COPYRIGHT.md。
本仓库为个人学习与技术部署练习，不主张原创、不作商业用途。
