# Typeset Chat

官网默认配置的 02 号预览。 [直接打开预览](https://ui.shadcn.com/preview/typeset/chat?item=chat)

完整页面 · [桌面浅色](page/desktop-light.png) · [桌面深色](page/desktop-dark.png) · [手机浅色](page/phone-light.png) · [手机深色](page/phone-dark.png)

完整预览 · [桌面浅色](preview/desktop-light.png) · [桌面深色](preview/desktop-dark.png) · [手机浅色](preview/phone-light.png) · [手机深色](preview/phone-dark.png)

## 单组件

| 序号 | 元素 | 预览内容 | 桌面浅色 | 桌面深色 | 手机浅色 | 手机深色 |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | `p` | Slow dev startup in Next.js almost always comes down to one of three things: module count, heavy con | [PNG](components/01-p/desktop-light.png) | [PNG](components/01-p/desktop-dark.png) | [PNG](components/01-p/phone-light.png) | [PNG](components/01-p/phone-dark.png) |
| 02 | `h3` | 1. Get a baseline | [PNG](components/02-h3/desktop-light.png) | [PNG](components/02-h3/desktop-dark.png) | [PNG](components/02-h3/phone-light.png) | [PNG](components/02-h3/phone-dark.png) |
| 03 | `p` | Start the server with profiling on and note the two numbers it prints: | [PNG](components/03-p/desktop-light.png) | [PNG](components/03-p/desktop-dark.png) | [PNG](components/03-p/phone-light.png) | [PNG](components/03-p/phone-dark.png) |
| 04 | `pre` | NEXT_TURBOPACK_TRACING=1 next dev | [PNG](components/04-pre/desktop-light.png) | [PNG](components/04-pre/desktop-dark.png) | [PNG](components/04-pre/phone-light.png) | [PNG](components/04-pre/phone-dark.png) |
| 05 | `ul` | Startup time: everything before "Ready". Config loading, env files, plugins. First compile: the time | [PNG](components/05-ul/desktop-light.png) | [PNG](components/05-ul/desktop-dark.png) | [PNG](components/05-ul/phone-light.png) | [PNG](components/05-ul/phone-dark.png) |
| 06 | `h3` | 2. Check the usual suspects | [PNG](components/06-h3/desktop-light.png) | [PNG](components/06-h3/desktop-dark.png) | [PNG](components/06-h3/phone-light.png) | [PNG](components/06-h3/phone-dark.png) |
| 07 | `table` | Symptom Likely cause Slow before "Ready" Heavy next.config, sync I/O in config, large .env cascade S | [PNG](components/07-table/desktop-light.png) | [PNG](components/07-table/desktop-dark.png) | [PNG](components/07-table/phone-light.png) | [PNG](components/07-table/phone-dark.png) |
| 08 | `p` | The barrel-file one is the classic. A single import { Check } from "lucide-react" through a barrel c | [PNG](components/08-p/desktop-light.png) | [PNG](components/08-p/desktop-dark.png) | [PNG](components/08-p/phone-light.png) | [PNG](components/08-p/phone-dark.png) |
| 09 | `pre` | // next.config.ts const nextConfig = { experimental: { optimizePackageImports: ["lucide-react", "@ac | [PNG](components/09-pre/desktop-light.png) | [PNG](components/09-pre/desktop-dark.png) | [PNG](components/09-pre/phone-light.png) | [PNG](components/09-pre/phone-dark.png) |
| 10 | `h3` | 3. Measure, don't guess | [PNG](components/10-h3/desktop-light.png) | [PNG](components/10-h3/desktop-dark.png) | [PNG](components/10-h3/phone-light.png) | [PNG](components/10-h3/phone-dark.png) |
| 11 | `p` | If neither jumps out, generate a trace and look at the actual spans: | [PNG](components/11-p/desktop-light.png) | [PNG](components/11-p/desktop-dark.png) | [PNG](components/11-p/phone-light.png) | [PNG](components/11-p/phone-dark.png) |
| 12 | `pre` | next dev # reproduce the slow start, then: next internal trace .next/trace | [PNG](components/12-pre/desktop-light.png) | [PNG](components/12-pre/desktop-dark.png) | [PNG](components/12-pre/phone-light.png) | [PNG](components/12-pre/phone-dark.png) |
| 13 | `blockquote` | Compare against a bare create-next-app on the same machine first. If that's also slow, the problem i | [PNG](components/13-blockquote/desktop-light.png) | [PNG](components/13-blockquote/desktop-dark.png) | [PNG](components/13-blockquote/phone-light.png) | [PNG](components/13-blockquote/phone-dark.png) |
| 14 | `p` | Want to paste the first few lines of your trace output? I can point at the exact span that's eating  | [PNG](components/14-p/desktop-light.png) | [PNG](components/14-p/desktop-dark.png) | [PNG](components/14-p/phone-light.png) | [PNG](components/14-p/phone-dark.png) |
