# 地球日出 · 导演工具对比

本次只做内部视觉试验，保留 001 挂谷猜想原有文件。地球从远景推进到非洲和印度洋近景，左上方出现日光。每版 1080×1920，24 fps，144 帧，无声。转速、光照和相机运动均为艺术化设计，不对应真实观测时间。

## 技术差异

- [A](07_成片/A.mp4) 用 Python、NumPy 和 OpenCV 逐像素投影球面，叠加日夜、云和太阳光。
- [B](07_成片/B.mp4) 用 Manim 把地表和云层采样成经纬点阵。适合解释坐标、方向和运动。
- [C](07_成片/C.mp4) 用 Remotion 与 Canvas 投影海岸线和云层，叠加刻度和轨道图形，偏地图插画风。
- [D](07_成片/D.mp4) 用 Three.js 的球体、自定义光照着色器和 Remotion 导出。适合可重复调整的三维镜头。
- [E](07_成片/E.mp4) 用 Blender Cycles CPU 渲染球面与云层，OpenCV 合成太阳、辉光和星空。
- [F](07_成片/F.mp4) 用 GPT Image 生成的扁平世界贴图替换 D 的地表，云已画进贴图，使用 Three.js 真实球面和 Remotion 渲染。地貌是生成式近似，不作精确地理示意。

## 素材

[Three.js r180 行星贴图](https://github.com/mrdoob/three.js/tree/r180/examples/textures/planets) 对应 day.jpg、night.png、clouds.png。C 的海岸线来自 [Natural Earth 110m 陆地](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_110m_land.geojson)。星空由 space.py 生成。F 的原始生成图为 04_原画/imagined.png。公开发布前另核对外部素材授权和署名。

## 复现

从工作室根目录运行。work 是中间缓存，比较片只依赖六个 MP4。各片用不同技术实现同一创意，视角、艺术风格和光照有所差异。各版本并行渲染时负载不同，耗时仅用于估计这次制作成本，不能据此排名引擎性能。

```bash
source tools/activate.sh
cd experiments/01_地球日出/06_制作
mkdir -p ../07_成片 work
python space.py
python A.py
manim render --disable_caching -r 1080,1920 --fps 24 --media_dir work/B B.py Terra
cp "$(find work/B -name Terra.mp4 | head -1)" ../07_成片/B.mp4
bash web.sh C
bash web.sh D
python E.py
bash web.sh F
python compare.py
```

## 验收

六版与 [同步对比](07_成片/comparison.mp4) 均已逐帧解码，时长 6 秒、24 fps、无音轨。对比片 1620×1920。E 在第 87 帧附近断点续渲，已检查该段连续性。实际用时约 A 44 秒、B 26 秒、C 36 秒、D 35 秒、E 174 秒（仅累计 Cycles 渲染，不含合成和中断）、F 75 秒（不计 AI 出图）。仅记录最终一轮，未测功耗。
