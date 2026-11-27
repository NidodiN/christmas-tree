# Christmas Tree · Grand Luxury Tree v17.6.5（悬停散开版）

Three.js 粒子圣诞树，单页静态站点。

- 在线版：GitHub Pages（本仓库根目录）
- 原始源码：https://github.com/Hwescon/christmas-tree-v17.6

## 相对原版的改动

### 1. 散开方式：手势 → 光标悬停（整树散开）

原版用 MediaPipe Hands 手势控制（手掌张开散开、握拳聚合），需要摄像头。
本版**移除全部手势与摄像头代码**（MediaPipe WASM、手部模型、`getUserMedia`、预览窗），
改为**光标悬停在树上时整棵树散开成星云**：

- 判定：光标射线与树体的**正立圆锥**求交（底半径 9.6、高 24、顶点在 +12），
  在 `mainGroup` 本地坐标里做，树绕 Y 轴自转不影响判定
- 滞回：进入用锥 `R=9.6/H=24`，离开用锥 `R=11.4/H=26`，
  再叠 180ms 离开延迟，避免光标在树边缘来回蹭时反复闪切
- 悬停 → `SCATTER`（整树散成星云）；移开 → `TREE`（聚合回树）
- 过渡 `lerp 3.0*dt`，约 0.7 秒完成，比原版的 4.0 更从容
- 照片聚焦（FOCUS）期间悬停不生效；再按一次 `X` 或 `Esc` 退出聚焦
- 移动端不启用（手指会遮挡，且和拖动旋转冲突），保留底部按钮

可调参数在源码 `const HOVER / CONE_IN / CONE_OUT` 处。

### 1b. 拐杖糖粒子移除

原版有 5% 粒子是 `CANE`（拐杖糖，细管扫掠出的弯钩几何），散开后形似 `【` 符号。
且其纹理函数 `createTextures()` **定义了但从未被调用**，`caneTexture` 恒为 `undefined`，
所以那些管子一直是纯白无纹理的。本版已删除该类型，并入红色装饰球。

### 2. 内置背景音乐

默认音轨：**坂本龍一 - Merry Christmas, Mr. Lawrence**

- 多文件版：`music/bgm.mp3`（2.2 MB，64 kbps 立体声，4:48）
- 单文件版：base64 内嵌（总体积 8.3 MB）
- 浏览器禁止无交互自动播放，**首次点击页面或按任意键后开始**
- 默认音量 50%，左栏滑块可调
- 用户通过「♫ 背景音乐」上传的歌存进 IndexedDB，优先级高于内置音轨

**关于文件体积**：原始 mp3 是 6.2 MB —— 128 kbps 音频 + 一张 1115×1115 的内嵌封面 PNG（白占 1.6 MB）。
已用 ffmpeg 去掉封面并重编码到 64 kbps，降到 2.2 MB，听感对背景音乐够用。

**关于加载速度**：GitHub Pages 在国内网络下对本站的实测带宽约 28–36 KB/s，
首次访问需要约 18 秒缓冲才能开始播放，完整下载约 80 秒。这是托管环境的限制，不是代码问题。
单文件版本地打开无此问题。

> ⚠️ 这是受版权保护的音乐录音，仓库是公开的，等于公开分发。见文末说明。

### 2. 依赖全本地化

原版从 CDN 加载 4 类外部资源，本仓库全部改为 `vendor/` 内本地文件：

| 资源 | 原地址 | 现路径 |
|---|---|---|
| three.js r160 | cdn.jsdelivr.net | `vendor/three/build/three.module.js` |
| three addons | cdn.jsdelivr.net | `vendor/three/examples/jsm/`（仅 9 个实际依赖） |
| Google Fonts | fonts.googleapis.com | `vendor/fonts/`（104 个 woff2 分片） |

MediaPipe 相关资源已删除。页面**零外网请求**。

## 操作

- **鼠标**：悬停在树上 → 整树散开成星云；移开 → 聚合回树
- **键盘**：`X` 抓照片 / `Esc` 退出聚焦 / `H` 隐藏界面（形态切换已全部交给悬停）
- 左栏可调粒子密度、雪花、祝福语、字体风格；支持上传照片做挂饰、上传 MP3 背景音乐

## 版权提示

`music/bgm.mp3` 是坂本龍一的商业录音，版权属于其唱片公司 / 版权方。
公开发布带这首曲子的仓库和 Pages 站点，属于**未经授权的公开分发**，可能被 DMCA 下架，
严重时 GitHub 会停用仓库。

如果只是自己看，建议：把仓库转成 private（但免费账号的 Pages 不支持 private 仓库），
或改用无版权音乐（CC0 / Free Music Archive）。

## 体积

- 多文件版：`vendor/` 5.2 MB（字体 3.8 MB + three 1.3 MB）+ `music/` 2.2 MB
- 单文件版：`christmas-tree-single.html` 约 8.3 MB（字体和音乐全部 base64 内联，双击即开）
