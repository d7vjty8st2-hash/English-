# 英语闯关 EnglishQuest

面向中文用户的免费英语学习网站：从零基础（A0）到高级（C1）。**纯前端、单文件、无需注册登录、无需后端。**
A free, front-end-only English learning site for Chinese speakers (A0–C1). No sign-up, no server.

## 功能 Features
- 入门测评（词汇 / 语法 / 听力 / 阅读，12 题）→ 输出 A0–C1 等级和学习路线
- 6 个阶段（A0–C1）× 25 个小关卡 × 每关 20 题；答对 14 题过关，25 关通过后解锁下一阶段
- 所有题目均为 A/B/C/D 选项卡，不需要手动输入
- 听力题使用浏览器自带语音朗读（Web Speech API），可慢速播放
- 英文单词点击朗读；选项选择时有提示音并朗读选项；每个选项旁有 🔊 试听
- 错题本自动记录、中文解释、支持重练
- 经验值、积分、等级、阶段进度；进度保存在浏览器 localStorage（键名 `eq_v1`）
- 手机竖屏优先，兼容电脑；支持深色模式

## 使用 Usage
直接用浏览器打开 `index.html` 即可。部署到 GitHub Pages：
1. 把本仓库所有文件上传到 GitHub 仓库的 `main` 分支根目录
2. Settings → Pages → Source 选 `Deploy from a branch` → `main` / `(root)` → Save
3. 几分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`

## 目录结构 Structure
```
index.html            成品（可直接打开 / 部署）
src/template.html     页面模板（界面与逻辑，题库占位符 __BANK__）
src/bank.json         手写题库：入门测评 + 各阶段课程文字与手写题
scripts/build.py      生成模板题库并嵌入模板，输出 index.html
tests/smoke_test.py   浏览器冒烟测试（Playwright）
```

## 修改与构建 Build
```
python3 scripts/build.py      # 重新生成 index.html（题库随机种子固定，结果可复现）
```
- 改界面/逻辑：编辑 `src/template.html`，再运行构建
- 改手写题或课程文字：编辑 `src/bank.json`
- 改/加模板题：编辑 `scripts/build.py` 中的词表与句型

题目格式：`[类型, 难度0-5, 题干, [4个选项], 正确选项下标, 中文解释, 听力原文或阅读短文(可选)]`，类型 v=词汇 g=语法 l=听力 r=阅读。

## 已知限制 Limitations
- 题库约 6,800 题，大部分由模板批量生成，未逐题人工审校；B2/C1 题型较单一，A0 每关题库较小
- 听力使用浏览器语音合成，不同设备发音不同，没有 mp3 文件
- 题库经 base64 编码并禁用复制，但纯前端无法真正防止抓取；需要防抓取请加后端
- 进度仅存本机浏览器，清除浏览器数据会丢失
