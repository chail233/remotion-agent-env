# Remotion Agent Env

这个工作区提供锁定版本的 Remotion 工具链、空合成入口和独立脚本。内容、风格和制作方式由当前视频任务决定。环境说明见 [AGENTS.md](AGENTS.md)。

A ready-to-use Remotion workspace intended for AI agents to author and render animations in.

## 快速开始

```bash
npm install
npx remotion browser ensure   # 下载 Chrome Headless Shell（约 120MB，渲染必需）
npm run dev                   # Studio，默认 http://localhost:3000
```

本机不需要装 Chrome，也不需要装系统 ffmpeg（Remotion 自带）。Windows / macOS / Linux 均可。`src/Root.tsx` 默认不注册合成，新片自行加 `<Composition>`；`npm run compositions` 报 0 个属正常。

## 命令

| 命令                               | 用途                                                     |
| ---------------------------------- | -------------------------------------------------------- |
| `npm run dev`                      | 启动 Studio（长驻进程）                                  |
| `npm run compositions`             | 列出已注册合成；0 个合成时报 `Array of 0 length`，属正常 |
| `npm run still -- <Id> out/x.png`  | 渲染单帧，最快的视觉验证                                 |
| `npm run render -- <Id> out/x.mp4` | 渲染视频；加 `--frames=0-60` 做短片验证                  |
| `npm run bundle`                   | 产出可嵌入的静态 bundle                                  |
| `npm run typecheck`                | 类型检查（覆盖 `src/` 与 Remotion 配置）                    |
| `npm run upgrade`                  | 升级 Remotion 全家桶（保持版本一致）                     |
| `npm run format`                   | Prettier 写入格式                                        |

新增 Remotion 生态包请用 `npx remotion add <pkg>`，再用 `npx remotion versions` 校验，避免版本漂移。

## 目录

```
src/index.ts             registerRoot 入口
src/Root.tsx             合成注册处（默认空，新片在这里注册）
remotion.config.ts       入口 / public 目录 / jpeg / ANGLE 光栅化
public/                  静态资源，代码里用 staticFile("...") 引用
out/                     渲染产物（已 gitignore）
scripts/                 素材、配音和批量预览脚本
recipes/                 外部创作资料
skills/                  Remotion 技术文档与外部组件资料
AGENTS.md                给 Agent 读的环境说明
```

## 独立脚本

素材获取、配音、时间轴生成和批量抽帧脚本可独立运行。参数和输出路径见 [脚本说明](scripts/AGENTS.md)。

## 外部参考

[外部资料索引](recipes/README.md) 记录上游文档的来源及路径。任务指定参考时可从索引定位。

## 环境要点

- Remotion 4.0.535：core + cli + bundler + renderer + player + transitions + google-fonts + media + lottie + sfx + shapes + three；React 19 / TypeScript 5.9 / zod 4.5.4（zod 由 Remotion 锁定）
- 已安装 `@remotion/three`、`three` 和 `@react-three/fiber`。3D 接口见 `skills/remotion-markup/3d.md`
- Chrome Headless Shell 落在 `node_modules/.remotion/`，ffmpeg 由 Remotion 自带
- 可从 `public/fonts/` 加载项目指定的字体

## 已知坑

- **黑屏 / 渲染崩溃**：把 `remotion.config.ts` 的 `setChromiumOpenGlRenderer("angle")` 改成 `"swiftshader"`。
- **字形缺失**时检查当前字体是否覆盖所需文字，再加载项目指定的字体。
- **代理网络**：脚本报 `UNABLE_TO_VERIFY_LEAF_SIGNATURE` 时，前缀 `NODE_OPTIONS=--use-system-ca` 用系统证书。

更多排查命令见 `AGENTS.md` 的「渲染异常排查」。
