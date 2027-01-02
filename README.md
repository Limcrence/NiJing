# 拟境 NiJing

**写一句话，听见一个地方。**

在 Windows 上用中文生成音效，把几段声音叠出氛围，或给视频做一段配乐。拟境在你的电脑上运行，免费使用，无需注册。模型准备好后可以断网创作。

[下载安装版](https://github.com/Limcrence/NiJing/releases/download/v0.4.0/NiJing-0.4.0-setup.exe)　·　[下载免安装版](https://github.com/Limcrence/NiJing/releases/download/v0.4.0/NiJing-0.4.0-portable.zip)　·　[版本记录与校验值](https://github.com/Limcrence/NiJing/releases)　·　[反馈问题](https://github.com/Limcrence/NiJing/issues)

> **在 REAPER 里做拟音？** 框选两句台词之间的空档，输入「雨点敲在车窗上」，拟境会按选区时长生成声音，放到选区开头。  
> [在闲鱼查看拟境 VST3 插件版](https://www.goofish.com/item?id=1110951419643)（单独付费，搜「拟境 NiJing VST3」） · Windows 10/11 64 位，目前仅在 REAPER 实测。用剪映或只需导出 WAV，下载上面的免费独立版就够了。

![拟境的拟音工作区，正在展示一段 12 秒的松林风声](studio.png)

## 做一段林间清晨

1. **先有风。** 在「自定义拟音」里写下「山林微风吹过松林」，选 12 秒，点「生成」。也可以直接从左栏的 60 条预设里挑一个。
2. **再加溪水和脚步。** 把风声放进混音台，再加一轨溪水鸟鸣。把碎石路上的脚步拖到第 6 秒，稍微偏左，最后慢慢淡出。
3. **放回视频。** 导出 WAV，按住「按住拖进剪映」拖到时间线上。只需要一条音效时，试听后就能直接拖走。想留到下次再调，可以保存整个混音场景。

![混音台中的松风、溪水鸟鸣和脚步三条音轨](mixer.png)

## 第一次打开

- **系统**　Windows 10 / 11，64 位 x64。安装版运行安装程序，免安装版请先完整解压，再打开「拟境.exe」。
- **模型**　安装包带离线中译英组件。拟音、配乐模型另下。点左下角「模型」下载推荐的拟音模型，约 1.57 GB。已有对应的 GGUF 文件也可以直接导入。配乐模型按需安装，支持的模型还可以改编自己的曲子或重做一段。
- **设备**　没有独显也能用处理器。打开「设置 → 生成 → 测一测谁更快」，比较本机可用设备的速度，选「自动选择」即可优先使用实测最快的设备。
- **文件**　生成的声音默认保存在 Windows 的「音乐 → 拟境」文件夹。请下载上方的 EXE 或 ZIP。GitHub 自动生成的 Source code 压缩包只包含本页说明和截图。

## 使用与反馈

拟境是免费闭源软件。本仓库用于发布 Windows 成品、记录版本和收集反馈。拟境的原创代码保留版权，第三方组件遵循各自许可，详见程序内「设置 → 关于」与安装目录的 `resources/THIRD-PARTY-NOTICES.txt`。生成内容的使用范围请查看对应模型的协议。

感谢 [audio.cpp](https://github.com/0xShug0/audio.cpp)、[OPUS-MT](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en)、[Transformers.js](https://github.com/huggingface/transformers.js)、[ONNX Runtime](https://github.com/microsoft/onnxruntime) 和 [Electron](https://www.electronjs.org/)。

遇到问题，欢迎在 [Issues](https://github.com/Limcrence/NiJing/issues) 附上拟境版本、Windows 版本、所选设备和复现步骤。发截图或日志前请遮住个人信息。

作者爱发电主页：[https://ifdian.net/a/limewater](https://ifdian.net/a/limewater)（支持拟境持续更新）。
