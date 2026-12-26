# [Just Say It](https://github.com/stevenssup/JustSayIt)

Formerly VoiceBoard. Older apps use the original APK filename for in-app updates.

原名 VoiceBoard。为兼容旧版应用内更新，此仓库沿用原安装包文件名。

**Android voice keyboard · 安卓语音键盘**

[Download latest APK / 下载最新版](https://github.com/stevenssup/JustSayIt/releases/latest)　·　[All releases / 历史版本](https://github.com/stevenssup/VoiceBoard-Releases/releases)

## English

Just Say It supports mixed Mandarin and English dictation, spoken edits and translation. English typing and Chinese Pinyin work offline. Voice features require your own provider key.

### Install and update

Open **Settings → Check for updates → Download & install**. In versions 0.76–0.81, look under **About VoiceBoard**. Use **Settings → About → GitHub** for release notes and manual downloads. Just Say It verifies the APK and opens the Android installer directly. Confirm the update and allow installs from Just Say It if prompted. For first installs or if your previous version opens a website, follow the steps below.

1. On your phone, open **Download latest APK** above.
2. Expand **Assets** and install the file ending in `.apk`. Android 8.0 or later is required.
3. On first use, enable and select Just Say It in Android keyboard settings. Install updates over a previous version with the same signature to keep your settings and keys.

### Getting started

| Feature | How to use it |
| --- | --- |
| Dictation | Add a key under **Voice typing → API keys** and choose a matching voice model. Tap the mic to speak and ✓ to submit. |
| Polish | Choose Off, Auto, Light or Heavy under **Dictation polish**. ASR-only models need a Reply Model for polishing. |
| Editing | Select text, tap the mic and describe the change. With smart commands enabled, compatible models can also edit the previous dictation. |
| Translation | Open **Translate** in the tools menu for automatic Chinese–English translation or choose a target language. |
| Keyboards | Add layouts under **Languages → Add keyboard**. Tap the globe to cycle through layouts or hold the spacebar to switch input methods. |

The microphone animation shows the active mode. Smart commands show the detected action after you submit the recording.

**Privacy**　Keys are encrypted on your device. Submitting a recording sends audio to your selected provider. Editing, translation and polishing may send relevant text to a separate model. Provider charges may apply.

---

## 中文

Just Say It 支持中英文混合听写、语音编辑和翻译。英文键盘和中文拼音可离线使用。语音功能需要配置自己的模型服务密钥。

### 安装与更新

进入 **设置 → 检查更新 → 下载并安装**。0.76–0.81 版的更新入口在 About VoiceBoard 里。也可以从 **设置 → About → GitHub** 查看发布说明和手动下载安装包。Just Say It 校验安装包后会直接打开系统安装界面。按提示确认更新，首次使用时可能需要允许 Just Say It 安装应用。首次安装或旧版仍跳转网页时，请按以下步骤操作。

1. 用手机打开上方的「下载最新版」。
2. 展开 **Assets**，下载以 `.apk` 结尾的文件，点击安装。需要 Android 8.0 或更高版本。
3. 首次安装后，在系统的输入法设置中启用并选择 Just Say It。已有同签名版本可直接覆盖安装，保留设置和密钥。

### 开始使用

| 功能 | 操作 |
| --- | --- |
| 听写 | 在 **Voice typing → API keys** 添加密钥，选择相应服务的语音模型。点麦克风说话，点 ✓ 提交。 |
| 润色 | 在 **Dictation polish** 选择关闭、自动、轻度或深度。纯 ASR 模型需要另选 Reply Model 才能润色。 |
| 编辑 | 选中文字，点麦克风说出修改要求。开启智能指令后，兼容模型也能处理上一段听写。 |
| 翻译 | 从工具菜单打开 **Translate**，选择中英自动互译或指定目标语言。 |
| 键盘 | 在 **Languages → Add keyboard** 添加布局。点地球键切换语言，长按空格切换系统输入法。 |

麦克风动画显示当前模式。智能指令在提交录音、收到结果后显示识别出的操作。

**隐私**　密钥加密保存在本机。提交录音会将音频发送给所选服务。编辑、翻译和润色可能将相关文字发送给另选的模型。模型服务可能收费。
