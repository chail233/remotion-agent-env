# recipes/ — 外部创作配方与技能库（按需查阅）

本目录收录上游镜头配方与制作方法，按当前任务查阅。

## 在 RemotionEnv 中使用

1. 根据镜头需求选读配方里的动效、时序和参数，在 `src/` 中实现所需组件，并在 `src/Root.tsx` 注册合成。
2. 按需使用 [素材和配音脚本](../scripts/AGENTS.md)。素材放在 `public/`，在合成中通过 `staticFile()` 引用。
3. 用 `npm run dev` 预览，用 `npm run still -- <Id> out/check.png --frame=<帧号>` 检查转场或关键构图。用 `npm run render -- <Id> out/video.mp4` 渲染视频。

## shotcraft/ — 镜头配方卡 + 判例式审美准则

搬运自 [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)（Apache-2.0，见 LICENSE，提交 2026-11 时点）。

| 路径 | 内容 | 何时读 |
|---|---|---|
| `shots/<opening/rhythm/transition/typography/camera/ui-entrance/data/effects/interaction/outro>/xxx.md` | 124 张镜头配方卡：意图 / 动效核心 / **参数表（含"调节手感"列）** / 声音钉帧 / 已知坑 | 做某类镜头前查对应分类 1-2 张卡，照参数起点再调 |
| `aesthetic-rules.md` | 判例式审美准则：规则 + 判例（用户返工原话）+ 自检问题，编号 R/Q/S/C/P | 交付前逐条自检；有意违反须写进项目说明 |
| `music-beat-sync.md` | 拍点方法论：测 BPM → 网格验收门槛 → beatF 编排 | 配乐类视频分镜前 |
| `sequences/` | 全片骨架桥段（能量弧、段位时长占比） | 定整片结构时 |
| `pipeline.md`、`sound-design.md`、`sfx-sourcing.md` 等 | 流程 / 声音设计 / 素材来源 | 对应环节需要时 |

镜头卡的「参考实现」路径，以及流程文档里的 `demos/`、`template/`、`workbench/`、`assets/scripts/`、`jianying-export/` 和 `publish/`，相对于上游 video-shotcraft 仓库。需要查阅源码或运行上游工具时，在上游仓库中操作。

## 未搬运的来源

- **opus-video-prompts**（joeseesun/opus-video-prompts）：原项目未提供许可证。
- **motion-skills**（iart-ai/motion-skills，MIT）：meta 仓库，50 个技能包在外部子仓库，与 Remotion 直接相关的部分已由 shotcraft 卡覆盖；需要时再按包名克隆。
- **remocn**（Remocn/remocn，MIT）：上游 Remotion 组件源码库，可按需查阅实现。
