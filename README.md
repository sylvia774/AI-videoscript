# ai-video-script-generator

一个基于 Streamlit 和 LangChain 的中文短视频脚本生成器。输入主题、设置目标时长和创意程度后，应用会结合中文维基百科的检索结果，生成视频标题和脚本。

## 使用方法

在项目目录下安装依赖并启动应用。

```bash
python3 -m pip install -r requirements.txt
python3 -m streamlit run main.py
```

在打开的网页侧边栏输入自己的 OpenAI API 密钥，填写视频主题，调整时长和创意程度，点击「生成脚本」。
