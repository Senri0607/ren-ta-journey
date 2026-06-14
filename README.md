# ren-ta-journey

> 渲染向技术美术成长记录
> **主线课程**：Kerry 的技术美术实践课程（项目驱动式）
> **辅助参考**：GAMES101（底层原理查询）、Real-Time Rendering
> 起点：2026.06.13

## 目录结构

```
ren-ta-journey/
├── README.md                              # 项目总览
├── 01-kerry-course/                       # Kerry 课程主线（项目驱动）
│   ├── phase-01-foundation/               # 01-06: 基础
│   ├── phase-02-postfx-vfx/               # 07-16: 后处理 + 特效
│   ├── phase-03-advanced-character/       # 17-27: 高级特效 + 角色
│   └── phase-04-environment-scene/          # 28-35: 环境 + 场景
├── 02-notes/                              # 主题笔记（跨项目的知识沉淀）
├── 03-experiments/                        # 课程外的额外实验
├── 04-project/                            # 最终 Demo 项目
├── 05-references/                         # 参考资料（GAMES101 等）
└── 06-tools/                              # 脚本工具
```

## 学习理念

- **Kerry 课程为主**：每节课是一个项目，跟着做，产出放在对应目录里。
- **GAMES101 为辅**：遇到不懂的底层原理（如 MVP 矩阵推导、光栅化细节）时，再去查。
- **笔记按主题**：项目里的零散笔记放项目目录的 `notes/` 下；跨项目的通用知识沉淀到 `02-notes/` 下。

## 快速导航

- [Kerry 课程](01-kerry-course/) — 35个课程项目，每个项目一个目录
- [主题笔记](02-notes/) — 按知识点组织的独立笔记
- [参考资料](05-references/) — GAMES101、文章、收藏
- [工具脚本](06-tools/) — Python、Blender、UE 脚本

## 使用流程

1. 看 Kerry 第 N 讲视频 → 打开 `01-kerry-course/phase-XX/XX-项目名称/`
2. 跟做 → 记录要点到 `README.md`，截图到 `screenshots/`，产出到 `outputs/`
3. 遇到不懂的底层原理 → 去 `05-references/games101/` 查，或去 `02-notes/` 写主题笔记
4. 课程全部跟完后 → 用 `04-project/` 做自己的 Demo

## 提交规范

| 前缀 | 场景 |
|------|------|
| `kerry:` | 跟做了某个课程项目 |
| `notes:` | 写了主题笔记 |
| `exp:` | 做了课程外的额外实验 |
| `project:` | 主项目进度 |
| `tools:` | 脚本工具 |
| `ref:` | 参考资料整理 |
| `docs:` | 文档/结构更新 |

## 关键参考资源

- Kerry 技术美术实践课程（主线）
- GAMES101: https://www.bilibili.com/video/BV1X7411F744（底层原理查询）
- 3Blue1Brown 线性代数: https://www.bilibili.com/video/BV1ys411472E
- UE5 官方文档: https://docs.unreal.engine.com/5.0/en-US/
- 《Real-Time Rendering》第4版

## 进度记录

**2026年6月**
- 2026-06-13: 仓库初始化，推导 MVP 变换矩阵
- 2026-06-14: 重构目录结构，以 Kerry 课程项目驱动为主线
