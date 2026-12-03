# christmas-tree · v17.6

一棵会呼吸的粒子圣诞树。纯前端单文件，无依赖，打开 `index.html` 即可运行。

## 效果

- 3D 旋转粒子树体（约 2000+ 粒子，按纵深透视缩放）
- 螺旋缠绕的彩灯，逐点呼吸闪烁
- 顶部金色五角星，带十字光芒与光晕
- 飘雪、星空、地面光晕
- 鼠标移动 / 手指滑动可改变观察角度
- 自适应窗口尺寸，支持移动端

## 本地运行

直接双击 `index.html`，或：

```bash
python -m http.server 8765
# 浏览器打开 http://127.0.0.1:8765
```

## 部署到 GitHub Pages

1. 新建仓库并把本目录内容推上去（`main` 分支）
2. 仓库 Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)`
3. 等待约 1 分钟，访问 `https://<用户名>.github.io/<仓库名>/`

## 可调参数

`index.html` 内 `build()` 函数：

| 参数 | 说明 |
| --- | --- |
| `density` | 树体粒子数量（性能与细腻度的平衡） |
| `geo.treeH` | 树高占屏比例 |
| `geo.baseR` | 底部半径 |
| `buoys` 数量 | 彩灯密度 |
| `rot = time * 0.55` | 自转速度 |
