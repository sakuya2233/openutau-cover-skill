# 参考项目与文献

本页列出这套工作流使用或可参考的上游项目、论文与技术标准。它们用于说明方法来源，不表示上游作者为本项目背书。不同版本的功能和命令行接口可能变化，安装时应以对应项目的当前文档为准。

## 工具与项目

| 环节 | 项目 | 在本工作流中的作用 |
|---|---|---|
| 工程与歌手渲染 | [OpenUtau](https://github.com/openutau/openutau) | 编辑 USTX、管理音素与曲线、调用歌声合成后端 |
| 歌声合成 | [OpenVPI DiffSinger](https://github.com/openvpi/DiffSinger) | 提供歌声合成模型、训练与推理实现；实际效果还取决于声库 |
| 音符转写 | [OpenVPI GAME](https://github.com/openvpi/GAME) | 从人声音频估计音符边界与 MIDI 音高；OpenUtau 中可见其[集成代码](https://github.com/openutau/openutau/blob/master/OpenUtau.Core/Analysis/Game.cs) |
| 人声分离 | [python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator) | 调用 MDX/UVR 等分离模型，生成参考人声与伴奏 |
| 歌词初识别 | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Whisper 的 CTranslate2 实现，可使用 CPU INT8 推理 |
| 原唱音高 | [RMVPE](https://github.com/Dream-High/RMVPE) | 提取复音背景下的歌声基频，并输出发声概率 |
| 音素对齐 | [OpenVPI TIFA](https://github.com/openvpi/TIFA) | 根据已知音素序列预测音素边界 |
| CPU 对齐引擎 | [tifa.cpp](https://github.com/KakaruHayate/tifa.cpp) | TIFA 的 GGML/C++ 推理实现；对齐前仍需准备音素序列 |
| 音频处理 | [FFmpeg](https://ffmpeg.org/) | 解码、重采样、滤波、混音、响度测量与导出 |
| 自动化渲染参考 | [openutau-mcp](https://github.com/r3coder/openutau-mcp) | 本机验证时使用的 OpenUtau 自动化桥接参考；不是本 skill 的必需依赖 |

## 论文

1. Liu, J., Li, C., Ren, Y., Chen, F., & Zhao, Z. (2022). **DiffSinger: Singing Voice Synthesis via Shallow Diffusion Mechanism**. *Proceedings of the AAAI Conference on Artificial Intelligence, 36*(10), 11020–11028. [DOI: 10.1609/aaai.v36i10.21350](https://doi.org/10.1609/aaai.v36i10.21350)；[arXiv:2105.02446](https://arxiv.org/abs/2105.02446)。
2. Radford, A., Kim, J. W., Xu, T., Brockman, G., McLeavey, C., & Sutskever, I. (2022). **Robust Speech Recognition via Large-Scale Weak Supervision**. [arXiv:2212.04356](https://arxiv.org/abs/2212.04356)。
3. Wei, H., Cao, X., Dan, T., & Chen, Y. (2023). **RMVPE: A Robust Model for Vocal Pitch Estimation in Polyphonic Music**. *Interspeech 2023*. [DOI: 10.21437/Interspeech.2023-528](https://doi.org/10.21437/Interspeech.2023-528)；[arXiv:2306.15412](https://arxiv.org/abs/2306.15412)。

## 响度与音频处理资料

- [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770)：节目综合响度与真峰值测量标准。工作流报告的 LUFS 和 dBTP 应以实际导出文件的测量结果为准。
- [EBU R 128](https://tech.ebu.ch/publications/r128)：EBU 响度规范化建议，用于理解响度目标、响度范围和真峰值等概念。
- [FFmpeg Filters: loudnorm](https://ffmpeg.org/ffmpeg-filters.html#loudnorm)：FFmpeg 的 EBU R128 响度规范化滤镜文档。
- [FFmpeg Filters: dynaudnorm](https://ffmpeg.org/ffmpeg-filters.html#dynaudnorm)：动态音频规范化滤镜文档。它能帮助稳定电平，也可能削弱自然动态或放大噪声，需结合试听调整。

## 本项目的经验与文献的边界

文献和上游项目解释底层算法、软件及测量方法；歌词校订、跨阶段时间轴管理、USTX 曲线组合、检查交付和常见故障排查则来自本工作流的实践整理。

`pitch_follow = 0.95`、`vocal_presence_db = 2.5`、`vocal_stability = 0.55`、约 `-14 LUFS / -1 dBTP` 等数值是已验证案例的**起始设置或交付目标**，不是上述论文给出的通用最优值，也不保证适合所有歌曲和声库。调整时应保留可编辑工程、实测导出结果并试听复核。
