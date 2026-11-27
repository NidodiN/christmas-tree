# Christmas Tree · Grand Luxury Tree v17.6.5（悬停散开版）

Three.js 粒子圣诞树，单页静态站点。

- 在线版：GitHub Pages（本仓库根目录）
- 原始源码：https://github.com/Hwescon/christmas-tree-v17.6

## 相对原版的改动

### 1. 散开方式：手势 → 鼠标悬停

原版用 MediaPipe Hands 手势控制（手掌张开散开、握拳聚合），需要摄像头权限。
本版**移除全部手势与摄像头代码**（MediaPipe WASM、手部模型、`getUserMedia`、预览窗），
改为**光标悬停的局部排斥场**：

- 光标所在处形成一个半径 5.0 的排斥区，范围内粒子沿远离光标的射线方向被推开
- 推开量按 `k²` 衰减（`k = 1 - d/radius`），边缘平滑、无硬边
- 光标移开或窗口失焦时，强度按 7/s 平滑衰减到 0，粒子自动归位
- 计算在 `mainGroup` 的本地坐标系内做（把光标射线乘逆矩阵），零额外分配
- 移动端不启用（手指会遮挡，且与拖动旋转冲突）

三个可调参数在源码里：

```js
const HOVER = { active: false, amount: 0, ndc: new THREE.Vector2(0,0),
                radius: 5.0,   // 排斥半径（树半径是 8）
                strength: 6.0  // 推开强度
};
```

### 2. 依赖全本地化

原版从 CDN 加载 4 类外部资源，本仓库全部改为 `vendor/` 内本地文件：

| 资源 | 原地址 | 现路径 |
|---|---|---|
| three.js r160 | cdn.jsdelivr.net | `vendor/three/build/three.module.js` |
| three addons | cdn.jsdelivr.net | `vendor/three/examples/jsm/`（仅 9 个实际依赖） |
| Google Fonts | fonts.googleapis.com | `vendor/fonts/`（104 个 woff2 分片） |

MediaPipe 相关资源已删除。页面**零外网请求**。

## 操作

- **鼠标**：划过树 → 局部吹散粒子；悬停照片 → 聚焦
- **键盘**：`空格` 聚合 / `Z` 散开成星云 / `X` 抓照片 / `H` 隐藏界面
- 左栏可调粒子密度、雪花、祝福语、字体风格；支持上传照片做挂饰、上传 MP3 背景音乐

## 体积

- 多文件版：`vendor/` 约 5.2 MB（主要是字体 3.8 MB + three 1.3 MB）
- 单文件版：`christmas-tree-single.html` 约 5.4 MB（字体 base64 内联，双击即开）
