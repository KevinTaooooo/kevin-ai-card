# 陶宝 Kevin Tao · AI 个人名片

创始人 IP 团队 AI 培训与落地的个人名片页，纯静态站点（HTML + CSS），无构建步骤、无外部依赖。

**在线访问：** https://kevin-tao-ai-card.app.workbuddy.host/?sharecode=WE3QKKECOG

## 页面结构

| 板块 | 锚点 | 内容 |
| --- | --- | --- |
| 页头 | `#top` | 姓名、主张、身份标签、个人简介与照片 |
| 导航（吸顶） | — | 落地诊断 / 超级助理 / 工作流定制 / 实战培训 |
| 01 落地诊断 | `#consulting` | ¥1,000/小时，排优先级、划清边界、给路线图（含诊断现场照） |
| 02 超级个人助理 | `#assistant` | 给老板配分身，把一个人的时间撬成一支队伍的产能（右上角嵌入对话小图） |
| 03 工作流与智能体定制 | `#workflow` | 已跑出的结果 + 内容获客 / 私域转化 / 服务交付三个场景 |
| 04 AI 实战培训与联合办课 | `#training` | 团队定制内训、与创始人 IP 联合办课 |
| 超值推荐 · GPT 订阅优惠充值 | `#gpt` | 推荐 gpt2048.com（Plus ¥132.88 起），不进导航 |

## 文件说明

- `index.html`：页面结构与内联脚本（导航滚动高亮）
- `profile.css`：全部样式，移动端优先，≥620px / ≥730px / ≥850px 三段响应式
- `favicon.svg`、`portrait.jpg`、`diagnosis-scene.jpg`、`assistant-chat.jpg`、`training-scenes.png`：静态资源
- 所有资源均为相对路径，可直接放到任意静态托管

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```
