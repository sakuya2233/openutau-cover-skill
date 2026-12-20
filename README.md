# OpenUtau CPU 翻唱 Skill

这是一个给 Codex 等 AI 编程助手使用的 skill：把中文歌曲的参考人声拆解成可编辑的 OpenUtau / DiffSinger 翻唱工程，并完成混音交付。重点记录了纯 CPU 工作流、歌词与音素对齐、原唱音高和演唱表现跟随，以及“歌词错位、音高怪、人声太小或忽近忽远”等问题的排查经验。

Skill 本身提供工作方法，不包含模型、声库、OpenUtau 安装包或可直接运行的整套 GUI 程序。具体软件、模型和许可请从各自上游获取。完整流程见 [SKILL.md](SKILL.md) 和 [references/workflow.md](references/workflow.md)。

## 安装到 Codex

将仓库中的 `SKILL.md` 和 `references` 文件夹一起复制到个人 skills 目录：

```powershell
$dest = Join-Path $HOME '.codex\skills\openutau-cover'
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item .\SKILL.md $dest
Copy-Item .\references $dest -Recurse -Force
```

重启或新开 Codex 会话后，可直接说“用 openutau-cover 帮我规划这首歌的 CPU 翻唱流程”，也可以在支持显式调用的界面使用 `$openutau-cover`。

## 适用环境

主要面向 Windows 和没有独立显卡的电脑，也可按实际工具调整到其他系统。用户需要自行安装 OpenUtau、合适的歌手声库，以及所选的人声分离、歌词识别、音高提取、音素对齐和音频处理工具。CPU 推理可行，但处理速度受音频长度、模型大小、内存和处理器影响。

## 参考与致谢

这套方法建立在多个开源项目、论文和音频标准之上，主要包括：

- [OpenUtau](https://github.com/openutau/openutau) 与 [DiffSinger](https://github.com/openvpi/DiffSinger)：可编辑工程和歌声合成。
- [GAME](https://github.com/openvpi/GAME) 与 [RMVPE](https://github.com/Dream-High/RMVPE)：音符转写和原唱基频提取。
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)、[TIFA](https://github.com/openvpi/TIFA) 与 [tifa.cpp](https://github.com/KakaruHayate/tifa.cpp)：歌词初识别和音素对齐。
- [python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator) 与 [FFmpeg](https://ffmpeg.org/)：人声分离、音频处理和混音。

完整的项目链接、DiffSinger / Whisper / RMVPE 论文以及响度标准见[参考项目与文献](references/bibliography.md)。本仓库中的参数属于实践起点，不是论文给出的通用最优值。

## 许可

本仓库文档以 MIT License 发布。文中提及的第三方项目、模型、声库及商标仍受其各自的许可和条款约束。
