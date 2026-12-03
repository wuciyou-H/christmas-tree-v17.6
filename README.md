# christmas-tree-v17.6 · 豪华圣诞树

在线地址：https://wuciyou-h.github.io/christmas-tree-v17.6/
仓库：https://github.com/wuciyou-H/christmas-tree-v17.6

本仓库内容为开源项目 **Grand Luxury Tree v17.6.5** 的单文件页面，原仓库：
https://github.com/Hwescon/christmas-tree-v17.6

原始来源：飞书文档《12.13号圣诞树代码🎄V17.6版本》
https://my.feishu.cn/wiki/XJlawBeOOiBFStk7yAfcYYcXngk
（原仓库说明：该文档导出的代码有 5 处换行被吞，导致注释吃掉下一行、脚本语法错误，已修复后才可运行）

## 功能

- Three.js 3D 金色饰球圣诞树，聚合 / 散开（星云）两种形态
- 上传自己的照片挂到树上，做成一棵"回忆树"
- 手势控制（MediaPipe Hands）：张开手掌散开、握拳聚合、捏合抓照片，需摄像头权限
- 键盘：空格聚合、Z 散开、X 抓照片、方向键旋转
- 可调：祝福语文字与字体、粒子/星尘/雪花密度、背景音乐、雪花速度与大小
- 桌面与手机同一份文件，手机端左侧长面板自动收为底部抽屉

## 本地运行

必须走 http（摄像头与模块加载都需要安全上下文，`file://` 不行）：

```powershell
cd C:\Users\伍次友\Doubao\chats\2026-12-03\new-chat\christmas-tree-v17.6
python -m http.server 8765 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8765/index.html
```

## 依赖

- three@0.160（jsdelivr）
- @mediapipe/tasks-vision@0.10.3（jsdelivr + Google 模型）
- Google Fonts

首次加载依赖 CDN，网络差会停在 `SYSTEM INITIALIZING`；GitHub Pages 走 https，摄像头权限正常。

## 文件

- `index.html` —— 上游修复版单文件应用（桌面/手机同一份）
- `canvas-particle-tree.html` —— 早前自制的轻量版粒子圣诞树（零依赖、无摄像头），可作替代

## 许可

上游仓库未附 License 文件，代码源自公开飞书文档分享；此处仅作个人页面托管，保留原出处链接。
