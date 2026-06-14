# Shader 基础笔记（Kerry 课程第 2 讲）

> 状态：🟡 进行中（仅整理前 1/7 内容）
> 日期：2026-06-14

---

## 一、Shader 的整体结构

Shader 由三大独立模块组成，每个模块职责分明：

| 模块 | 职责 | 类比 |
|------|------|------|
| **Properties** | 定义材质面板上的可调参数 | 汽车仪表盘的控制旋钮 |
| **SubShader** | 包含具体的渲染逻辑 | 引擎舱里的整套系统 |
| **Pass** | 实际编写 Shader 代码的地方 | 一次完整的引擎运转 |

> **多 Pass**：一个 SubShader 可以有多个 Pass，每个 Pass 代表一次完整渲染管线执行。Pass 越多，性能开销越大。

---

## 二、Properties：材质面板参数

### 2.1 五种常用参数类型

| 类型 | 语法 | 示例 | 面板效果 |
|------|------|------|----------|
| **Float** | `Float("显示名", Float) = 默认值` | `_Float("透明度", Float) = 0.5` | 数字输入框 |
| **Range** | `Range("显示名", 最小值, 最大值) = 默认值` | `_Range("亮度", Range(0,1)) = 0.5` | 滑条 |
| **Vector** | `Vector("显示名", Vector) = 默认值` | `_Vector("偏移", Vector) = (1,1,1,1)` | 四个数字输入框 |
| **Color** | `Color("显示名", Color) = 默认值` | `_Color("主色", Color) = (0.5,0.5,0.5,1)` | 颜色拾取器 |
| **Texture** | `2D("显示名", 2D) = "white"{}` | `_MainTex("主纹理", 2D) = "white"{}` | 贴图槽位 |

### 2.2 参数命名规范

```shader
_Color("主色", Color) = (0.5,0.5,0.5,1)
//  ↑       ↑          ↑
// 变量名  面板显示文本  默认值
```

- 变量名前通常加**下划线**（`_Color`），这是 CG/HLSL 的约定(内部变量、函数)
- 引号内是材质面板上显示的中文/英文
- 颜色默认值常用灰度值 `(0.5,0.5,0.5,1)`（RGBA）
- 贴图默认值 `"white"` 表示白色贴图，`"black"` 表示黑色贴图

---

## 三、Shader 的两大核心阶段

| 阶段 | 输入 | 执行次数 | 核心任务 |
|------|------|---------|----------|
| **顶点 Shader** | 模型顶点数据 | 模型顶点数 | 坐标变换（MVP），输出顶点属性 |
| **片段 Shader** | 顶点 Shader 的输出（插值后） | 屏幕像素数 | 计算最终颜色 |

---

## 四、顶点 Shader：坐标变换

### 4.1 变换流程（MVP）

```
模型空间（Model Space）
    → M（mul(unity_ObjectToWorld, v.vertex)）
    → 世界空间（World Space）
    → V（mul(UNITY_MATRIX_V, pos_world)）
    → 相机空间（View Space）
    → P（mul(UNITY_MATRIX_P, pos_view)）
    → 裁剪空间（Clip Space）
```

- **M**：模型自身的坐标 → 放入大世界场景的位置
- **V**：世界坐标 → 以相机为原点重新描述（相机会自动通过 `UNITY_MATRIX_V` 传入）
- **P**：相机坐标 → 透视投影，准备显示到屏幕

> **一步封装**：`UnityObjectToClipPos(v.vertex)` 内部就是依次做了 MVP 三步。

### 4.2 关键内置矩阵与变量

| 变量/矩阵 | 含义 | 用途 |
|-----------|------|------|
| `unity_ObjectToWorld` | 模型 → 世界矩阵 | M 变换 |
| `UNITY_MATRIX_V` | 世界 → 相机矩阵 | V 变换（内含相机位置） |
| `UNITY_MATRIX_P` | 相机 → 裁剪矩阵 | P 变换 |
| `UNITY_MATRIX_MVP` | 一步完成 MVP | 旧版写法，已被 `UnityObjectToClipPos` 替代 |
| `_WorldSpaceCameraPos` | 相机在世界空间的位置 | 距离计算、视线方向 |
| `unity_WorldToObject` | 世界 → 模型的逆矩阵 | 把世界向量转回模型空间 |

### 4.3 语义标识（Semantics）

语义告诉 GPU "这个变量是什么数据"：

| 语义 | 数据类型 | 含义 | 常见用途 |
|------|---------|------|----------|
| `POSITION` | `float3/float4` | 顶点位置 | MVP 变换 |
| `NORMAL` | `float3` | 顶点法线 | 光照计算 |
| `TEXCOORD0` | `float2` | 第一套 UV | 贴图采样 |
| `TEXCOORD1~3` | `float2/float3` | 额外 UV 通道 | 传法线、颜色、世界坐标等 |
| `COLOR` | `float4` | 顶点颜色 | 模型自带颜色或渐变 |

> **注意**：最多支持 4 套 UV（`TEXCOORD0-3`）。`TEXCOORD` 本质是"数据通道"，不一定只传 UV。
> 缺少的分量自动补零，`w` 分量默认补 1（位置点）或 0（方向向量）。

### 4.4 精度类型

| 类型 | 精度 | 位数 | 适用场景 |
|------|------|------|----------|
| `fixed` | 低 | 8 位 | 颜色值（0~1） |
| `half` | 中 | 16 位 | UV、法线、向量 |
| `float` | 高 | 32 位 | 坐标点、复杂计算 |

> 在移动端，`fixed` 和 `half` 性能更好。PC 上三者差异不大。

### 4.5 贴图采样

```shader
// 需要声明 _MainTex_ST 变量控制 UV 缩放偏移（Tiling/Offset）
sampler2D _MainTex;
float4 _MainTex_ST;

// 在顶点 Shader 中计算变换后的 UV
o.uv = v.uv * _MainTex_ST.xy + _MainTex_ST.zw;
//               ↑ Tiling(xy)        ↑ Offset(zw)

// 在片段 Shader 中采样
float4 col = tex2D(_MainTex, i.uv);
```

### 4.6 代码结构规范

```shader
struct appdata      // 输入：从模型读取的原始数据
{
    float4 vertex : POSITION;
    float2 uv : TEXCOORD0;
};

struct v2f          // 输出：顶点 Shader → 片段 Shader 的"数据包裹"
{
    float4 pos : SV_POSITION;    // 必须！告诉 GPU 这个顶点在屏幕哪
    float2 uv : TEXCOORD0;       // 自定义输出：把 UV 传给像素
    // float3 normal : TEXCOORD1;  // 自定义输出：把法线传给像素（如需光照）
};

v2f vert(appdata v) // 顶点 Shader
{
    v2f o;
    o.pos = UnityObjectToClipPos(v.vertex);
    o.uv = v.uv * _MainTex_ST.xy + _MainTex_ST.zw;
    return o;
}
```

> **必须包含 `SV_POSITION`**：没有它，GPU 不知道这个顶点在屏幕的哪里，渲染直接失败。
> `v2f`（vertex to fragment）是命名惯例，不是强制关键字。

---

## 五、片段 Shader（待补充）

> 后续内容：颜色输出、贴图采样、简单光照计算、混合模式等。

---

## 六、关键理解（自我验证）

| 问题 | 答案 |
|------|------|
| Properties 里的 `_Color` 声明了，为什么 Shader 里没效果？ | 需要在 CG 代码里声明同名变量 `float4 _Color;`，并在片段 Shader 中 `return col * _Color;` 才能生效 |
| `pass` 小写为什么报错？ | ShaderLab 关键字大小写敏感，`Pass` 必须大写 P |
| `TEXCOORD0` 和 `TEXCOORD1` 有什么区别？ | 只是数据通道编号，通常 0 传 UV，1 传法线/颜色等自定义数据 |
| 顶点 Shader 的 `v2f` 里除了 `pos` 还能写什么？ | 任何你想传给片段 Shader 的数据（UV、法线、颜色、世界坐标、视线方向等），GPU 会自动插值 |
| 为什么片段 Shader 执行次数比顶点 Shader 多？ | 一个三角形可能覆盖 1000 个像素，但只有 3 个顶点。片段 Shader 按像素执行 |

---

## 参考链接

- Unity Shader 手册：https://docs.unity.cn/cn/2022.3/Manual/SL-UnityShaderVariables.html
- Kerry 课程视频：第 2 讲 — Shader 代码入门基础

---

> 待整理：片段 Shader 详解、光照计算
