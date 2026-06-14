# 渲染管线概述

---
## 一、GPU 渲染管线总览
[应用阶段 (CPU)]
├── 视锥体剔除
├── 渲染排序
└── 提交Drawcall
↓
[几何阶段 (GPU)]
├── 顶点 Shader
├── 图元装配 & 裁剪
├── 透视除法 → NDC
├── 背面剔除
└── 视口变换 → 屏幕坐标
↓
[光栅化阶段 (GPU)]
├── 光栅化 (Rasterization)
└── 片段 Shader
↓
[输出合并阶段 (GPU)]
└── 帧缓冲
---


---

## 二、顶点 Shader 阶段

| 输入 | 处理 | 输出 |
|------|------|------|
| 3D 模型空间顶点 (Model Space) | 顶点变换 (MVP 矩阵) | **裁剪空间** (Clip Space) |

> **MVP 矩阵**：Model (模型) → View (视图) → Projection (投影)

---

## 三、图元装配与光栅化阶段

### 3.1 图元装配 (Primitive Assembly)
将顶点按指定拓扑组装为图元（点 / 线 / 三角形）。

### 3.2 裁剪 (Clipping)
在**裁剪空间**内，剔除位于视锥体 (View Frustum) 之外的图元，保留部分进行边界裁剪。

### 3.3 透视除法 & NDC 标准化设备坐标
将裁剪空间坐标 $(x, y, z, w)$ 执行透视除法：
$$
x_{ndc} = \frac{x}{w}, \quad y_{ndc} = \frac{y}{w}, \quad z_{ndc} = \frac{z}{w}
$$
映射到 **NDC (Normalized Device Coordinate)**，范围为 $[-1, 1]^3$ 的立方体。

### 3.4 背面剔除 (Back-face Culling)
根据顶点绕序 (Winding Order) 判断三角形朝向，剔除背向相机的面，减少无效渲染。

### 3.5 视口变换 & 屏幕坐标 (Screen Space)
将 NDC 坐标映射到屏幕像素坐标：
$$
\text{Screen}_x = \frac{x_{ndc} + 1}{2} \times \text{ViewportWidth}
$$

### 3.6 光栅化 (Rasterization)
将图元（三角形）离散化为**片段 (Fragment)**，即潜在的像素，随后进入片段 Shader。

---

## 四、片段 Shader 阶段

### 4.1 纹理技术

| 纹理技术 | 功能说明 |
|---------|---------|
| **纹理采样** | 根据 UV 坐标从纹理图像中读取颜色值，映射到当前片段 |
| **纹理过滤** | 处理 UV 为浮点数时的采样（最近邻 / 双线性 / 三线性），消除像素化或锯齿 |
| **Mipmap** | 预生成多级渐远纹理链，根据片段在屏幕上的像素密度选择合适层级，防止缩小失真和摩尔纹 |
| **纹理寻址 (Wrap Mode)** | 定义 UV 超出 $[0,1]$ 时的行为：Repeat / Clamp / Mirror 等 |
| **纹理压缩格式** | 将纹理压缩为 GPU 原生格式（DXT/BC、ASTC、ETC），减少显存占用与带宽 |

### 4.2 光照计算

#### 向量定义

| 向量 | 字母表示 | 方向说明 |
|------|---------|---------|
| **光源向量** | $\vec{l}$ | 表面点 $\to$ 光源 |
| **平面法向量** | $\vec{n}$ | 垂直于表面，朝外 |
| **反射光向量** | $\vec{r}$ | 表面点 $\to$ 镜面反射方向 |
| **视线向量** | $\vec{v}$ | 表面点 $\to$ 相机 / 眼睛 |

> **注**：方向一般定义为 `顶点/表面点 → 目标方向`。

#### 光照组成

- **直接光照**：光源直接照射到表面的光
- **间接光照**：经环境反射、折射后到达表面的光（全局光照 GI）

#### Phong 光照模型

Phong 模型认为物体表面光照由三部分组成：

$$
I = I_{\text{ambient}} + I_{\text{diffuse}} + I_{\text{specular}}
$$

---

##### (1) 环境光 (Ambient)

模拟间接光照的常数项，保证物体背光面不会纯黑：
$$
I_{\text{ambient}} = k_a \cdot I_a
$$

---

##### (2) 漫反射 (Diffuse)

计算光源与表面法线的点积：
$$
s = \vec{l} \cdot \vec{n}
$$

- $s > 0$：有漫反射光，强度与 $s$ 成正比
- $s \le 0$：无漫反射光（光源在背面）

**特性**：漫反射光强度与观察方向无关，从任何方向看亮度一致。

$$
I_{\text{diffuse}} = k_d \cdot I_d \cdot \max(0, \vec{l} \cdot \vec{n})
$$

---

##### (3) 镜面反射 / 高光 (Specular)

高光取决于反射方向 $\vec{r}$ 与视线方向 $\vec{v}$ 的夹角，**夹角越小，高光越明显**。

**反射向量 $\vec{r}$ 推导（向量分解法）**

**Step 1：分解入射向量**

将 $\vec{l}$ 分解为平行于法线 $\vec{n}$ 的分量 $\vec{l_\parallel}$ 和垂直于法线的分量 $\vec{l_\perp}$：

$$
\vec{l_\parallel} = (\vec{n} \cdot \vec{l}) \vec{n}
$$

$$
\vec{l_\perp} = \vec{l} - \vec{l_\parallel} = \vec{l} - (\vec{n} \cdot \vec{l}) \vec{n}
$$

**Step 2：应用反射定律重组**

根据反射定律：
- **平行于法线的分量**：方向**不变**
- **垂直于法线的分量**：方向**取反**

因此反射向量：
$$
\vec{r} = \vec{l_\parallel} - \vec{l_\perp}
$$

**Step 3：代入展开**

$$
\begin{aligned}
\vec{r} &= (\vec{n} \cdot \vec{l}) \vec{n} - \bigl[ \vec{l} - (\vec{n} \cdot \vec{l}) \vec{n} \bigr] \\
&= (\vec{n} \cdot \vec{l}) \vec{n} - \vec{l} + (\vec{n} \cdot \vec{l}) \vec{n} \\
&= 2(\vec{n} \cdot \vec{l}) \vec{n} - \vec{l}
\end{aligned}
$$

**最终公式：**
$$
\boxed{ \vec{r} = 2(\vec{n} \cdot \vec{l}) \vec{n} - \vec{l} }
$$

**Step 4：Phong 高光计算**

$$
I_{\text{specular}} = k_s \cdot I_s \cdot \max(0, \vec{r} \cdot \vec{v})^{\text{shininess}}
$$

其中 `shininess`（光泽度）越大，高光点越集中。

---

##### (4) Blinn-Phong 优化

直接计算反射向量 $\vec{r}$ 在计算机中开销较大。Blinn-Phong 引入**半角向量 (Halfway Vector)** $\vec{h}$ 替代 $\vec{r}$：

$$
\vec{h} = \frac{\vec{l} + \vec{v}}{|\vec{l} + \vec{v}|}
$$

高光项改为：
$$
I_{\text{specular}} = k_s \cdot I_s \cdot \max(0, \vec{n} \cdot \vec{h})^{\text{shininess}}
$$

**优势**：
- 计算量更小（无需计算 $\vec{r}$）
- 视觉效果与 Phong 几乎一致
- 现代图形 API（如 OpenGL 固定管线）默认采用此模型

---

## 五、输出合并 (Output Merger)

片段 Shader 输出的颜色进入输出合并阶段，由 GPU 固定功能执行：
### 重要概念:帧缓冲区
#### (1)颜色缓冲区
#### (2)深度缓冲区
#### (3)模板缓冲区

1. **模板测试 (Stencil Test)**：根据模板缓冲值进行掩码测试
2. **深度测试 (Depth Test / Z-test)**：比较片段深度与深度缓冲，决定是否丢弃
3. **颜色混合 (Alpha Blending)**：将片段颜色与帧缓冲已有颜色按混合公式（如 Alpha 混合）合并
4. **写入帧缓冲 (Frame Buffer)**：最终像素写入屏幕缓冲区

**总结**
> 渲染管线过程
1. CPU应用阶段: 剔除 -> 渲染排序 -> 提交drawcall
2. 几何阶段: 顶点着色器(MVP变换+自定义属性输出)
3. 图元处理阶段: 图元装配 -> 背面剔除 -> 裁剪 -> NDC -> 屏幕映射 -> 光栅化
4. 片段处理阶段: 片段着色器(纹理+光照+着色)
5. 输出合并阶段: 模板测试 -> 深度测试 -> 颜色混合 -> 写入帧缓冲