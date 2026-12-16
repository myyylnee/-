# 土豆题库

在自己的电脑上导入题目、练习和复习错题。支持顺序练习、乱序练习、模拟组卷和打乱选项。每个题库单独记录错题、收藏和答题进度。

[下载 ZIP](https://github.com/myyylnee/-/archive/refs/heads/main.zip) 后先解压。双击 `index.html` 可以直接试做 4 道示例题。要导入自己的题库，请按下面的步骤启动。

## 让 GPT 帮你启动

把下面这段发给能操作你电脑的 GPT 或 Codex。

> 请把 https://github.com/myyylnee/- 下载到我的电脑，按 README 启动土豆题库。检查 Python 3 环境和端口，使用本地普通识别，打开题库首页。首次使用时导入 example.txt，核对有 2 道单选和 2 道多选。保留我已有的题库和进度。最后告诉我下次如何启动。

## 自己启动

安装 Python 3.10 或更新版本。基础功能只用 Python 标准库。在解压后的文件夹中打开终端，运行对应命令。

| 系统 | 启动命令 |
| --- | --- |
| Windows | `py -3 server.py --open` |
| macOS 或 Linux | `python3 server.py --open` |

浏览器会打开 [本地题库](http://127.0.0.1:8088/#/banks)。刷题时保持终端运行，结束时按 Ctrl+C。下次在原文件夹内运行同一条命令。若 8088 已被占用，可以设置环境变量 `PORT`，按终端打印的地址访问。

## 导入自己的题目

1. 在首页点「导入题库」，先试试仓库中的 [example.txt](example.txt)。
2. 按示例整理自己的题目，保存为 UTF-8 文本或 DOCX。每个选项占一行，单选答案写一个字母，多选写连续的字母。
3. 导入后核对题量，进入题库选择练习模式。用不同文件名区分题库，替换同名文件会重置该题库的记录。

普通识别在本机运行。PDF 需要 Poppler 的 pdfinfo、pdftotext 和 pdftoppm。扫描件和图片还需要 Tesseract 及中文、英文语言包。旧版 DOC 可用 antiword，macOS 也支持 textutil。将这些命令加入 PATH 后重启程序。

可选的 AI 识别和解析需要在启动服务前设置环境变量 `DEEPSEEK_API_KEY`。选用这些功能时，程序会向 DeepSeek 发送相应的题目文字，联网相关题还会使用搜索服务。日常练习和普通识别均可离线使用。

## 进度和快捷键

本地服务仅监听 127.0.0.1。题库和记录保存在 `data/quiz.db`，浏览器通过 Cookie 识别档案。请用同一浏览器和地址进入，清除站点数据或使用隐私窗口可能会打开新档案。备份时先关闭服务，再复制整个 `data` 文件夹。

| 按键 | 操作 |
| --- | --- |
| W / S 或 ↑ / ↓ | 移动到上一个或下一个选项 |
| 空格 | 选中或取消当前选项 |
| Enter | 提交，已答时进入下一题 |
| A / D 或 ← / → | 上一题或下一题 |
| R | 收藏或取消收藏 |

开发者可运行 `python3 -m unittest parser_regression_test persistence_test` 检查解析和存储。项目使用 [markdown-it](vendor/markdown-it.LICENSE) 渲染解析内容。
