# 岩石贴图授权说明

本目录的两张 WebP 均由 Rob Tuytel 制作的 Aerial Rocks 04 转换而来。原素材采用 CC0 1.0，可商用、修改和再分发。[Poly Haven 素材页](https://polyhaven.com/a/aerial_rocks_04) · [Poly Haven 授权说明](https://polyhaven.com/license) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

下载日期为 2026-12-10（上海时间）。下表记录下载后、转换前的 JPG 文件 MD5。

| 用途 | 原始文件 | 原始 MD5 | 项目文件 |
|---|---|---|---|
| 颜色 | [aerial_rocks_04_diff_1k.jpg](https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/aerial_rocks_04/aerial_rocks_04_diff_1k.jpg) | `7ca11c8d520150d14c193056420ac086` | `rock_diff.webp` |
| OpenGL 法线 | [aerial_rocks_04_nor_gl_1k.jpg](https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/aerial_rocks_04/aerial_rocks_04_nor_gl_1k.jpg) | `ba53584e58dcb1c43eb2435465dfa13d` | `rock_nor_gl.webp` |

## 转换参数

两张图均保留原始尺寸 1024 × 1024，以 Pillow 调用 libwebp 1.5.0 编码为有损 WebP，编码参数 method=6。为满足体积上限，编码前以 Pillow GaussianBlur 轻度平滑。

| 项目文件 | 滤镜半径 | 编码质量 | 文件大小 |
|---|---:|---:|---:|
| `rock_diff.webp` | 0.60 像素 | 80 | 198,654 字节 |
| `rock_nor_gl.webp` | 0.90 像素 | 90 | 286,390 字节 |

法线图在平滑后将 RGB 解码到 [-1, 1]，逐像素将三维向量归一化，再映射回 8 位 RGB，保留 OpenGL 法线方向。
