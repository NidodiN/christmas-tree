# Christmas Tree · Grand Luxury Tree v17.6.5

Three.js + MediaPipe Hands 手势控制的 3D 粒子圣诞树，单页静态站点。

- 在线版：GitHub Pages（本仓库根目录）
- 原始源码：https://github.com/Hwescon/christmas-tree-v17.6
- 样式/交互与原版一致，仅将全部外部依赖本地化（见下）

## 本地化改动

原版从 CDN 加载 4 类外部资源，本仓库全部改为 `vendor/` 内本地文件：

| 资源 | 原地址 | 现路径 |
|---|---|---|
| three.js r160 | cdn.jsdelivr.net `three@0.160.0` | `vendor/three/build/three.module.js` |
| three addons | cdn.jsdelivr.net `examples/jsm` | `vendor/three/examples/jsm/`（仅 9 个实际依赖文件） |
| MediaPipe Tasks Vision | cdn.jsdelivr.net `@0.10.3/+esm` | `vendor/mediapipe/vision_bundle.mjs` |
| MediaPipe WASM | cdn.jsdelivr.net `@0.10.3/wasm` | `vendor/mediapipe/wasm/`（SIMD + 非 SIMD 两套） |
| 手部模型 | storage.googleapis.com | `vendor/models/hand_landmarker.task` |
| Google Fonts | fonts.googleapis.com | `vendor/fonts/`（104 个 woff2 分片） |

`index.html` 的 importmap 已指向本地路径，页面**零外网请求**。

## 运行要求

- 必须通过 `http(s)://` 访问 — `file://` 下浏览器不授予摄像头权限
- 手势控制需要摄像头；无摄像头时其余功能正常
- 摄像头/WebGL 需要较新浏览器（Chrome/Edge/Safari 16+）

## 操作

- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转
- 鼠标：拖拽标题、滑块调粒子密度与雪花
- 支持上传照片做成挂饰、上传 MP3 背景音乐

## 体积

`vendor/` 约 26 MB，其中 WASM 16.5 MB、模型 7.5 MB、字体 3.8 MB。
