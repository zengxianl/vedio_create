# 视频制作环境

本机项目根目录为 vedio_create。用 Bash 或 Zsh 进入该目录，执行下列命令即可使用项目内的渲染工具。

```sh
source tools/activate.sh
npm run verify
deactivate
```

激活只改变当前终端，临时隔离 ROS 带入的 PYTHONPATH。退出后恢复。Python 使用 .venv，Node 依赖在 node_modules，Blender 与 FFmpeg 在 .tools。以上目录均不进入 Git。

## 冒烟测试

自检输出在 .tools/verify/，重新自检会更新测试文件。可单独运行 bash tools/smoke/check.sh 后接 math、web 或 blender。

- math 用 Manim 的 Text 和 Noto Sans CJK SC 生成中文动画。未安装额外的 TeX 发行版。
- web 用 Remotion 自带的 Chrome Headless Shell 和软件 WebGL 渲染 Three.js 方块。
- blender 在后台用 Cycles CPU 渲染 PNG。
- 完整自检额外编码并解码 H.264 测试视频，检查帧变化、尺寸、时长和静态图像。

## 同类主机重建

在 Ubuntu 24.04 x86_64 上，需预先具备有效的 APT 索引、系统 Python 3.12 及 apt、venv、开发头文件、C/C++ 编译工具、pkg-config、Node.js 22、npm、中文字体和桌面运行库。使用新检出的项目执行：

```sh
bash tools/install-media.sh
```

安装脚本通过 APT 索引中的 SHA-256 校验下载包，在项目内解包。部分库由宿主系统提供。Python 与 Node 版本分别见 requirements.txt、package-lock.json。npm ci 会重建本项目 node_modules。脚本不修改系统软件包或用户 shell 配置。之前样片使用的临时语音模型和绝对路径不属于这套安装。
