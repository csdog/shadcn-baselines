# shadcn Create

使用官网默认 base-nova（预设 b0）。前两个预览以官网的 **01 / 02** 按钮为准，按钮编号与 iframe 路径后缀的对应关系见 [覆盖清单](coverage.json)。

| 预览 | 内容 | 完整画布与逐卡基准 |
| --- | --- | --- |
| Preview 01 | 财务控制台，33 张卡片 | [桌面和手机 · 深浅色](preview-01/Index.md) |
| Preview 02 | 主题与组件样例，31 张卡片 | [桌面和手机 · 深浅色](preview-02/Index.md) |
| Preview 03 | 直达地址的占位画布 | [桌面和手机 · 深浅色](preview-03/Index.md) |

桌面视口为 1440 × 1000，手机为 390 × 844，设备像素比为 1。保持 iframe 的原始尺寸，沿横向画布和纵向文档分别滚动采集，再拼成完整画布，让手机断点、组件宽度和列布局保持原样。卡片图按画布坐标单独保存，保留嵌套组件的初始状态。 [坐标、滚动步进和 PNG 校验值](coverage.json)

## 滚动条视口

保留官网正常预览框和 Chromium 原生滚动条。Preview 01 和 02 各记录首屏、纵向中点、底部、底部横向中点与末端，以及自定义面板末端。桌面与手机均包含深浅色。桌面水平滚动条位于 iframe 内容底部。报告记录实际滚动位置、滚动范围、浏览器保留的滚动条宽度及截图校验值。 [48 张视口截图与报告](scrollbars/report.json)

## 历史视口截图

以下桌面截图记录旧版首屏、欢迎对话框和切换到 Mira 的状态。 [历史采集记录](provenance.json)

| 序号 | 场景 | 样式 | 截图 |
| ---: | --- | --- | --- |
| 1 | [首次访问欢迎对话框](https://ui.shadcn.com/create?base=base&style=nova&item=preview-02) | `base-nova` | [浅色](first-visit-light.png) · [深色](first-visit-dark.png) |
| 2 | [历史 item=preview 画布](https://ui.shadcn.com/create?base=base&style=nova&item=preview) | `base-nova` | [浅色](preview-light.png) · [深色](preview-dark.png) |
| 3 | [历史 item=preview-02 画布](https://ui.shadcn.com/create?base=base&style=nova&item=preview-02) | `base-nova` | [浅色](preview-02-light.png) · [深色](preview-02-dark.png) |
| 4 | [Preview 03 占位画布](https://ui.shadcn.com/create?base=base&style=nova&item=preview-03) | `base-nova` | [浅色](preview-03-light.png) · [深色](preview-03-dark.png) |
| 5 | [将样式从 Nova 切换到 Mira](https://ui.shadcn.com/create?base=base&style=nova&item=preview-02) | `base-mira` | [浅色](customized-light.png) · [深色](customized-dark.png) |
