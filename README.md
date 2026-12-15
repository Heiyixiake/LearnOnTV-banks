# LearnOnTV-banks

LearnOnTV 共享题库仓库。`index.json` 列出所有题库（名称、学科、年级、题量、作者、许可、下载地址），题库文件放在 `banks/` 下，每份为 `{ "name": "...", "version": 1, "items": [ ... ] }`。

家长面板「题库 → 在线题库」会读取本仓库的 `index.json`，点一下即可添加。题目格式见 [question-format](https://github.com/Heiyixiake/LearnOnTV/blob/main/docs/question-format.md)。
