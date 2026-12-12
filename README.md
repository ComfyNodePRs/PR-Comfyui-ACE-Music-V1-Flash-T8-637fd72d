# ACE Music V1 Flash for ComfyUI

**简体中文** · [English](README.en.md)　|　[模型下载](https://huggingface.co/t8star/ACE-Music-V1-Flash-Comfy) · [工作流](examples) · [使用手册](GUIDE.zh-CN.md)

通过 21 个原生 ComfyUI 节点使用 [ACE Music](https://acemusic.ai) v1 Flash。用文字和歌词生成歌曲，编辑 ABC 乐谱，或从已有录音转谱改编。17 组示例工作流覆盖生成、试听、暂停续作、局部重做和导出。

![ComfyUI 中文演唱工作流](samples/ComfyUI.png)

[试听钢琴三重奏 · 6 秒](samples/piano-trio.flac) · [Bossa Nova 改编 · 8 秒](samples/bossa-cover.flac) · [流式生成 · 65 秒](samples/stream.mp3)

## 安装

1. 在 ComfyUI Manager 中搜索 `ace-music-v1-flash-t8`，核对发布者 `t8star`。也可在 `ComfyUI/custom_nodes` 中手动安装。

```bash
git clone https://github.com/T8mars/Comfyui-ACE-Music-V1-Flash-T8.git ace-music-v1-flash-t8
```

2. 打开节点目录，用支持 pip 的 Python 3.10+ 安装独立推理环境。以下配置适用于 Windows、NVIDIA 显卡和 INT8 权重。权重约需 8.63 GiB，环境及缓存需另留空间。

```bash
python setup.py --install --backend vllm --download --precision int8 --verify --notation
```

3. 重启 ComfyUI，导入 [11 环境检查](examples/11-diagnostics.json)。确认 `installed` 和 `model.ready` 均为 `true`。打开 [01 快速生成](examples/01-quick-start.json)，填写风格和歌词，点击运行。纯器乐请留空歌词。

已下载模型时，将 `AMF_MODELS` 指向含 `config.json`、`dit/`、`decoder/` 和语言模型子目录的根目录，安装时省略 `--download`。详见 [模型目录和精度选择](https://huggingface.co/t8star/ACE-Music-V1-Flash-Comfy)。

## 常用工作流

| 目标 | 示例 |
| --- | --- |
| 中文演唱与批量生成 | [17 中文演唱](examples/17-chinese-vocal.json) · [06 中文批量](examples/06-batch-chinese.json) |
| 编辑和预览乐谱 | [04 编辑 ABC](examples/04-edit-abc.json) · [15 乐谱试听](examples/15-sheet-and-audio.json) |
| 从参考音频改编 | [05 转谱与改编](examples/05-transcribe-cover.json)，需另运行 `python setup.py --transcription` |
| 分段创作 | [07 恢复](examples/07-resume.json) · [08 从时间或小节重做](examples/08-retake.json) · [14 等待与导出](examples/14-wait-and-export.json) |

[API 工作流](examples/api) · [验证记录](VALIDATION.md) · [问题反馈](https://github.com/T8mars/Comfyui-ACE-Music-V1-Flash-T8/issues)

## 许可

节点代码按 [Apache-2.0](LICENSE) 发布。权重适用 [ACE Music v1 Flash 社区许可](licenses/ACE-Music-Community.txt)。可选转谱模型使用 CC BY-NC 4.0，详见 [第三方说明](NOTICE)。

## T8star

[B 站](https://space.bilibili.com/385085361) · [YouTube](https://www.youtube.com/@T8star-Aix/) · [Hugging Face](https://huggingface.co/t8star) · [免费画廊](https://www.openzhenzhen.com) · [ComfyUI 整合包](https://pan.quark.cn/s/264edb7e36bd) · [在线 AI 应用](https://www.runninghub.ai/zh-cn/user-center/1907375370302308353/userPost?inviteCode=rh-v1121) · [API 注册](https://api.seedance.nz/sign-up?aff=5f4w)

在线 AI 应用和 API 注册链接含邀请或推广参数。本地运行无需注册这些服务。
