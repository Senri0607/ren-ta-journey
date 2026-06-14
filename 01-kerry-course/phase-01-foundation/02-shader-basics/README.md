# 02 Shader 代码入门基础

> Kerry 课程第 02 讲
> 状态：🟡 进行中（1/7 已完成）
> 日期：2026-06-14

## 课程目标

（课程大纲：理解 Shader 的底层结构，能独立写出最基础的"贴图 Shader"）

- [x] 理解 Shader 的三层结构（ShaderLab → CGPROGRAM → 顶点/片段 Shader）
- [x] 掌握 Properties 五种参数类型与 CG 中变量的关联
- [x] 理解 MVP 变换的每一步，以及 Unity 的封装函数
- [x] 理解顶点 Shader 的自定义输出（v2f）为什么必须存在
- [x] 掌握语义标识（Semantics）的用途和 TEXCOORD 的本质
- [ ] 理解片段 Shader 的光照计算（待后续课程）

## 关键知识点

### 1. Unity Shader 的"两层语言"

| 层级 | 语言 | 作用 | 跨引擎吗 |
|------|------|------|----------|
| **外壳** | ShaderLab | 定义名称、Properties、SubShader、Pass 结构 | ❌ Unity 独有 |
| **内核** | CG / HLSL | 顶点/片段计算，真正的着色器逻辑 | ✅ HLSL 通用（UE 也用） |

### 2. MVP 变换的拆解

```
模型空间 (v.vertex)
    → M: mul(unity_ObjectToWorld, v.vertex)      → 世界空间
    → V: mul(UNITY_MATRIX_V, pos_world)          → 相机空间（相机坐标在这里！）
    → P: mul(UNITY_MATRIX_P, pos_view)           → 裁剪空间
```

- `UNITY_MATRIX_V` 是 Unity 自动传入的矩阵，内含相机的位置、旋转、朝向
- `UnityObjectToClipPos(v.vertex)` 就是这三步的打包函数

### 3. 顶点 Shader 的自定义输出（v2f）

```shader
struct v2f
{
    float4 pos : SV_POSITION;      // 必须！GPU 要知道这个顶点在屏幕哪
    float2 uv : TEXCOORD0;         // 自定义：把 UV坐标 传给片段 Shader
    float3 normal : TEXCOORD1;   // 自定义：把法线传给片段 Shader（如需光照）
};
```

> **为什么需要自定义输出？** 顶点 Shader 只执行 N 次（N=顶点数），片段 Shader 执行 M 次（M=像素数）。v2f 就是数据通道，让 GPU 把顶点数据插值后送到每个像素手里。
> 
> **TEXCOORD0~15 只是"数据通道"**，不是真的只能传 UV。通常 0 传 UV坐标，1 传法线/颜色/世界坐标等。

### 5. 精度类型选择

| 类型 | 精度 | 用途 |
|------|------|------|
| `fixed` | 8 位 | 颜色值（0~1） |
| `half` | 16 位 | UV、法线、向量 |
| `float` | 32 位 | 坐标点、复杂计算 |

## 跟做记录

| 步骤 | 操作 | 结果 | 备注 |
|------|------|------|------|
| 1 | 创建 `01-MiniShader.shader` | ✅ 完成 | 第一个手写 Shader，实现了贴图采样 |
| 2 | 修正 `pass` → `Pass` | ✅ 已修复 | ShaderLab 关键字大小写敏感 |
| 3 | 修正 Color 默认值 `(0.5,0.5,0,5,0.5)` → `(0.5,0.5,0.5,0.5)` | ✅ 已修复 | 手快把逗号误写为点，导致 5 个分量 |
| 4 | 处理换行符警告（CRLF / LF 混用） | ✅ 已修复 | VS Code 右下角切换为 LF 后保存 |
| 5 | 理解 MVP 变换中相机坐标在哪里 | ✅ 已理解 | 在 `UNITY_MATRIX_V` 矩阵里，自动传入 |
| 6 | 理解 v2f 自定义输出的用途 | ✅ 已理解 | 顶点数据 → 插值 → 片段 Shader |
| 7 | 整理 Shader 笔记到 `notes/shader-basics.md` | ✅ 已整理 | 见 `notes/` 目录 |

## 代码/节点截图

（关键 Shader 代码放在 `screenshots/` 里，或见笔记文件）

## 最终产出

- `01-MiniShader.shader`：最基础的贴图 Shader
- `notes/shader-basics.md`：结构化学习笔记

## 延伸思考

> **Q. Shader 代码写起来感觉像"无头苍蝇"，不知道为什么改了一个数就会变红/变蓝/变透明，没有 print() 可以调试，这种反直觉的感觉怎么破？**
> 
> **A.** 这种感觉是**正常的**，因为 Shader 的本质不是"写代码做计算"，而是"写一份**像素颜色的配方单**"。
> 
> **推荐适应路径：**
> 
> > **阶段一：不要理解，先让它跑起来**（Kerry 课程前 5 讲）
> > 跟做即可，不要纠结每一行。就像学做菜，先照着配方做 10 次，味道对了，再慢慢理解"为什么放盐"。
> >
> > **阶段二：每次只改一个参数，用眼睛去debug**
> > 你的眼睛是调试 Shader 的唯一武器。例如：
> > ```shader
> > return col;                      // 原样：显示贴图
> > return float4(1, 0, 0, 1);       // 只改这里 → 模型立刻变红
> > return col * _Color;             // 只改这里 → 滑块终于生效
> > o.uv = v.uv * 2;                 // 只改这里 → 贴图重复 2×2
> > ```
> > 每改一行，看屏幕变化，这就是你的 "print()"。
> >
> > **阶段三：对照渲染管线笔记**
> > `2026-06-14-rendering-pipeline.md` 里讲了顶点 Shader → 裁剪空间 → 片段 Shader → 颜色输出。现在手写的代码就是**那份笔记的代码实现**。
    `vert` 对应笔记里的"顶点 Shader 阶段"，`frag` 对应"片段 Shader 阶段"。
> **一句话总结：**
> 
> > Shader 学不会不是因为不够聪明，而是因为它要求的思维切换（从"计算"到"视觉"）需要时间。策略是——先跟着做，不要试图在第一个案例里搞懂全部。

## 参考链接

- **课程视频**：Kerry TA 实践 第 02 讲 — Shader 代码入门基础
- **Unity Shader 手册**：https://docs.unity.cn/cn/2022.3/Manual/SL-UnityShaderVariables.html
- **入门教程**：Unity Shader 入门教程：从零开始编写你的第一个 Shader — https://zhuanlan.zhihu.com/p/26771452323
- **相关笔记**：[notes/shader-basics.md](notes/shader-basics.md) — 结构化知识点整理
- **渲染管线笔记**：[02-notes/rendering-pipeline.md](../../../01-kerry-course\phase-01-foundation\01-rendering-pipeline\notes\rendering-pipeline.md) — MVP 变换、Phong 光照模型

## 后续计划

- 继续跟做 Kerry 课程第 2 讲剩余内容（1/7 之后的片段 Shader、光照计算）
- 尝试在 UE5 Material Editor 中复刻同样的节点逻辑（一课两练）
