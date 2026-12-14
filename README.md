# 某规划学生 · 作品合集

一个静态的作品合集入口页，把散落在不同平台上的在线作品收在一处。

在线访问：<https://s47dsb4844-coder.github.io/portfolio/>

## 收录作品

| 作品 | 类型 | 链接 |
| --- | --- | --- |
| 北港岛 · 海岛渔村生态赶海 | 游客指南网页 | <https://workbuddy.link/p/NRSbCQZDtTKHkHv84w6jbz?ext2=copy_link> |
| 开封老城区 · 3D 实景模型 | 三维场景 | <https://workbuddy.link/p/2XDLJLfFob7RGgGg0lwLvA?ext2=copy_link> |
| 三维重建模型 · 在线浏览 | 3DGS 模型 | <https://3d.explorerglobal.cn/model/0xeo9pml> |
| 场景转 3D 创作 | 混元 3D | <https://3d.hunyuan.tencent.com/sceneTo3D?creationsId=a1eb2b59-0b03-4f5f-9fad-b046a17f41f6&tab=scene> |

## 目录结构

```
index.html          页面本体（单文件，无构建依赖）
assets/             封面图与图标
.nojekyll           关闭 Jekyll 处理，直接按静态文件发布
```

## 本地预览

直接双击 `index.html` 即可，或起一个静态服务：

```bash
python -m http.server 8000
```

## 更新

改完 `index.html` 或 `assets/` 后提交到 `main` 分支，GitHub Pages 会自动重新发布。
