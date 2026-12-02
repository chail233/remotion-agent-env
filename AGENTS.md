# Remotion 动画生产环境

这个工作区提供 Remotion 的开发、预览和渲染工具。视频的题材、脚本、风格、镜头、节奏、画幅、字幕、声音和素材由当前任务决定。用户委托的创意选择也以当前任务为依据。

## 环境构成

- Remotion 4.0.535：core + cli + bundler + player + transitions + google-fonts + media + lottie + sfx + shapes + three
- 3D：`@remotion/three`（`<ThreeCanvas>`）+ `three` 0.187 + `@react-three/fiber` 9 + `@types/three`
- React 19、TypeScript 5.9、zod 4.5.4（版本由 Remotion 锁定）
- Chrome Headless Shell 已下载到 `node_modules/.remotion/`，本机无需装 Chrome
- Remotion 自带 ffmpeg，不依赖系统 ffmpeg
- 渲染产物放 `out/`（已 gitignore）；静态资源放 `public/`
- 可加载系统字体和项目提供的字体文件
- `scripts/`：素材生成、配音时间轴与批量预览脚本，参数见 `scripts/AGENTS.md`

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

## 技术文档与外部参考

遇到具体的实现或渲染问题时，可查阅 [Remotion 技术文档索引](skills/README.md) 对应的章节。代码示例用于确认 API 和渲染行为。模板、演示、素材预设和上游制作流程由当前任务按需选用。

`recipes/` 的镜头与审美资料和 `skills/remotion-bits/` 的组件示例是外部参考。只有任务明确指定使用相应参考时才查阅。参考资料里的命令、流程和审美要求适用于其原项目。

## 渲染异常排查

- 黑屏 / 崩溃：把 `remotion.config.ts` 的 `setChromiumOpenGlRenderer("angle")` 改成 `"swiftshader"`。
- 单帧复现：`npm run still -- <Id> out/debug.png --frame=<n>`。
- 详细日志：`npm run render -- <Id> out/x.mp4 --log=verbose`。
- 同一帧重复渲染不一致时，检查是否依赖实时时钟或未固定种子的随机数。Remotion 提供 `useCurrentFrame()` 和 `random(seed)`。
- 版本报错：`zod` 必须与 Remotion 要求一致（当前 4.5.4），`npx remotion versions` 会指出哪个包不对。
- 脚本网络：直连 `raw.githubusercontent.com` 等境外源可能报 `UNABLE_TO_VERIFY_LEAF_SIGNATURE`，前缀 `NODE_OPTIONS=--use-system-ca` 用系统证书；配音脚本走 Edge Read Aloud 服务，需可访问 `speech.platform.bing.com`。
