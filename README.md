# Remotion Agent Env

这个 Remotion 动画开发环境内置锁定版本的工具链、素材与配音脚本，以及 Agent 技能。新动画从空的合成入口开始，环境说明见 `AGENTS.md`。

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
recipes/                 外部镜头配方卡与审美准则
skills/                  Agent 技能库（Remotion 官方 + remotion-bits）
AGENTS.md                给 Agent 读的环境说明
```

## 素材与配音脚本

常用管线（在项目根运行，`--out` 相对当前目录）：

```bash
# 配音 → 词级时间戳 + 字幕 → 场景时间轴
node scripts/gen-vo.mjs              # vo/script.json → public/vo/*.mp3 + meta.json
node scripts/build-vo-timeline.mjs   # meta.json → src/vo.ts（SCENES/CAPS/WORDS/BEATS）

# 美术素材
node scripts/fetch-icons.mjs --icons lucide:rocket lucide:cpu   # → public/icons
node scripts/make-textures.mjs --seed 7                         # → public/textures
node scripts/fetch-lottie.mjs --url <json直链> --name x --license MIT
node scripts/fetch-sfx.mjs --q "notification" --name ding       # → public/sfx

# 批量抽预览帧
node scripts/stills.mjs --entry src/index.ts --comp <Id> 120 450
```

生成的素材不进 git，按需重跑再生成；来源与许可见各目录的 licenses.json / manifest.json。参数说明见 `scripts/AGENTS.md`。

## 创作参考

[镜头配方索引](recipes/README.md) 说明如何在本环境应用上游镜头卡，以及在哪里查找上游示例实现。

## 环境要点

- Remotion 4.0.535：core + cli + bundler + renderer + player + transitions + google-fonts + media + lottie + sfx + shapes + three；React 19 / TypeScript 5.9 / zod 4.5.4（zod 由 Remotion 锁定）
- 3D 用 `@remotion/three` + `three` + `@react-three/fiber`（R3F 9 对应 React 19），headless 渲染已验证；写法与确定性约束见 `skills/remotion-markup/3d.md`
- Chrome Headless Shell 落在 `node_modules/.remotion/`，ffmpeg 由 Remotion 自带
- 中文字体可选系统字体，也可将 Noto Sans SC 或 Noto Serif SC 放入 `public/fonts/` 后在合成中加载
- 配音用 `msedge-tts`，音效与配乐按合成准备

## 已知坑

- **黑屏 / 渲染崩溃**：把 `remotion.config.ts` 的 `setChromiumOpenGlRenderer("angle")` 改成 `"swiftshader"`。
- **动画不确定**：别用 `Math.random()` / `Date.now()`，用 `random(seed)` 与 `useCurrentFrame()` 推导时间。
- **中文字形**：`@remotion/google-fonts` 的 Inter 不含 CJK；用系统字体或把 CJK 字库放进 `public/fonts/`。
- **代理网络**：脚本报 `UNABLE_TO_VERIFY_LEAF_SIGNATURE` 时，前缀 `NODE_OPTIONS=--use-system-ca` 用系统证书。

更多排查命令见 `AGENTS.md` 的「渲染异常排查」。
