# Remotion 动画生产环境

这个工作区是 Agent 制作 Remotion 动画的**生产环境**。本文件只说明环境，不约束动画内容怎么写。

## 环境构成

- Remotion 4.0.535：core + cli + bundler + player + transitions + google-fonts + media + lottie + sfx + shapes + three
- 3D：`@remotion/three`（`<ThreeCanvas>`）+ `three` 0.187 + `@react-three/fiber` 9 + `@types/three`；动画只能由 `useCurrentFrame()` 驱动、禁用 `useFrame`，完整规则见 `skills/remotion-markup/3d.md`
- React 19、TypeScript 5.9、zod 4.5.4（版本由 Remotion 锁定）
- Chrome Headless Shell 已下载到 `node_modules/.remotion/`，本机无需装 Chrome
- Remotion 自带 ffmpeg，不依赖系统 ffmpeg
- 渲染产物放 `out/`（已 gitignore）；静态资源放 `public/`
- 系统字体可用（如 Microsoft YaHei）；`@remotion/google-fonts` 的 Inter 不含中日韩字形
- `scripts/`：素材生成、配音时间轴与批量预览脚本，参数见 `scripts/AGENTS.md`
- `recipes/`：上游镜头配方和制作流程的参考文档，使用方法见 `recipes/README.md`
- `skills/`：Agent 技能库（Remotion 官方技能 + remotion-bits），见下节

## 命令

| 命令                               | 用途                                                            |
| ---------------------------------- | --------------------------------------------------------------- |
| `npm run dev`                      | 启动 Studio（长驻进程，后台方式跑；默认 http://localhost:3000） |
| `npm run compositions`             | 列出已注册合成；0 个合成时报 `Array of 0 length`，属正常        |
| `npm run still -- <Id> out/x.png`  | 渲染单帧，最快的视觉验证                                        |
| `npm run render -- <Id> out/x.mp4` | 渲染视频；加 `--frames=0-60` 做短片验证                         |
| `npm run typecheck`                | 类型检查                                                        |
| `npm run upgrade`                  | 升级 Remotion 全家桶                                            |

入口 `src/index.ts` → `src/Root.tsx`。`Root.tsx` 默认不注册任何合成，新片自行加 `<Composition>`；`npm run compositions` 报 0 个属正常。

新增 Remotion 包用 `npx remotion add <pkg>` 以保证版本一致，`npx remotion versions` 校验。

## 技能库 skills/

`skills/` 存放 Agent 技能，每个子目录一个，入口是 `SKILL.md`（目录与用途总表、来源出处见 `skills/README.md`）。**接到任务后，动手前先到这里查有无对应技能：命中就先读完该技能的 `SKILL.md` 及其引用的专题卡，再按里面的做法做。**

- **Remotion 官方 13 个**（vendor 自 [remotion-dev/skills](https://github.com/remotion-dev/skills) @ `a2824c6`）：
  - `remotion-best-practices`：总纲，内嵌其余技能的完整副本，不确定用哪个就读它
  - 常用：`remotion-create`（新建项目/合成）、`remotion-markup`（合成/动画/媒体/音频/字体/时序/转场等 30+ 专题卡）、`remotion-studio`（起预览）、`remotion-render`（渲染视频/静帧）
  - 专项：`remotion-maps`（地图动画）、`remotion-captions`（字幕）、`remotion-interactivity`（Studio 内可交互）、`remotion-docs`（检索官方文档）、`remotion-multimedia`（Mediabunny 取媒体元数据）、`remotion-saas`（应用集成架构）、`remotion-upgrade`（升级）、`remotion-license`（许可证）
- **remotion-bits**：示例优先的创作工作流（MCP → CLI → 直读目录的回退链），出处见其 `SKILL.md`。
- 技能是文档不是代码：用法是按需读文件，不参与构建、不可 import。技能内的命令是通用写法（`npx remotion …`），在本环境对应上表中的 `npm run …`。

## 渲染异常排查

- 黑屏 / 崩溃：把 `remotion.config.ts` 的 `setChromiumOpenGlRenderer("angle")` 改成 `"swiftshader"`。
- 单帧复现：`npm run still -- <Id> out/debug.png --frame=<n>`。
- 详细日志：`npm run render -- <Id> out/x.mp4 --log=verbose`。
- 动画不确定 / 两次渲染不一致：别用 `Math.random()`、`Date.now()`，用 `random(seed)` 和 `useCurrentFrame()` 推导时间。
- 版本报错：`zod` 必须与 Remotion 要求一致（当前 4.5.4），`npx remotion versions` 会指出哪个包不对。
- 脚本网络：直连 `raw.githubusercontent.com` 等境外源可能报 `UNABLE_TO_VERIFY_LEAF_SIGNATURE`，前缀 `NODE_OPTIONS=--use-system-ca` 用系统证书；配音脚本走 Edge Read Aloud 服务，需可访问 `speech.platform.bing.com`。
