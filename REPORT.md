# 答题网站改造实战复盘

唐韬 / 20263942 · 分支 `feat-answer-card`
仓库：https://github.com/ShengsiTT/homework-cpp-http-quiz-web

## 1. 我做了什么？

给答题页加答题卡：1~5 题号按钮，点击跳题；当前题蓝色，答过变绿。

改之前：![改之前](screenshots/before-quiz.png)

改之后：![改之后](screenshots/after-answer-card.png)

## 2. AI 做了什么？我做了什么？

- 提示词：“先只读 README.md、public/quiz.html、public/js/quiz.js，讲清切题和记答案的逻辑与数据流，给出计划；不改文件，等我确认。”
- AI 改了 3 个文件：`quiz.html`（题号容器）、`style.css`（按钮样式）、`quiz.js`（生成题号、点击跳题、状态同步）。
- 坑：旧 GCC 8.1 编译报错，换 GCC 16.2 后正常。

## 3. 我怎么验证？

点题号能跳题；选答案后题号变绿；切走再回来选项还在；交卷和“再来一组”正常。命令：`build.bat`、`run.bat`、`git diff`。

## 4. 收获

先让 AI 只读分析，我再确认方案；数据都在 `state` 里，页面按它来画。
