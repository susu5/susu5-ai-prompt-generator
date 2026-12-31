![SUSU5 提示词工作台。按上次的标准，上次是哪一版？](assets/cover.png)

<p align="center"><strong><a href="https://susu5.cn/desktop/v1/SUSU5-Tauri-2.0.11-x64.msi">下载 Windows 桌面版 2.0.11</a></strong>　·　<a href="https://susu5.cn/prompt/">打开工作台</a>　·　<a href="https://susu5.cn/prompt/?collection=all#/library/community">逛逛社区词库</a>　·　<a href="https://susu5.cn/downloads/">下载与安装</a>　·　<a href="https://github.com/susu5/susu5-ai-prompt-generator/releases/tag/desktop-v2.0.11">更新日志</a></p>

每周都要写一份读书会通知。上次改了好几轮，AI 终于记住了「不要替我编报名时间」「别问孩子的个人信息」「家长群里只发 180 字」。

这周，报名满额了。我想加一句候补说明，却得先从一长串对话里找出上次能用的那一版。

**我做 SUSU5，就是想让反复打磨过的提示词，下次还能接着用。**

## 同一个项目，留住每次改过的地方

在「历史」里打开 **山岚书店 → 周末读书会通知**，三次修改都在一起。

| 版本 | 这次改了什么 |
| --- | --- |
| V1 | 缺少时间、地点或报名方式，就在对应位置写「待确认」。 |
| V2 | 满额后可以登记候补，别让人误以为已经报名成功。 |
| V3 | 临时改期时，把最新时间放在通知第一句。 |

![历史页面实拍。左侧选择项目和事项，中间切换版本，右侧查看这次修改的原文。](assets/history.png)

平时没有改期，可以把 V2 设成常用版。下周从 V2 继续改，V3 依然留着。想知道差别在哪，选两版对比就行。

## 已经有一句话，怎样改得更准确？

> 帮我把周会记录整理成行动清单，发到工作群。

谁负责、哪天交、还没定的事情怎么写？要是会议上只说了「建议下周做」，AI 会不会把它写成已经决定的任务？

进入 **生成 → 优化已有提示词**，粘贴原文，可以指定项目和事项，核对要参考的历史版本。优化后两边对照，确认无误再保存。

![周会行动清单实拍。优化后的指令与原稿并排，明确待确认事项、信息依据和输出边界。](assets/optimize.png)

## 从零开始，先把怎样算做完说清楚

从「一句话描述」说起，AI 会根据原话、资料和每次回答继续追问。手里有完整要求时，也可以直接填需求卡。核对背景、对象、目标、边界和验收条件后，再生成并审核。

例如，读书会的 **180 字** 限制的是最后发给家长的通知。写给 AI 的提示词可以更长，交代清楚哪些资料可以用、哪些内容不能猜。

![工作台实拍。读书会通知的提示词保留活动资料填空，并附审核结果。](assets/generate.png)

## 找到好写法，填完空就能复制

[社区词库](https://susu5.cn/prompt/?collection=all#/library/community) 首发收录 **220 条提示词**。有会议纪要、客户访谈、数据分析和编程等场景，也有参考 OpenAI、Gemini、Claude 公开指南整理的中文练习和模板。

试试搜索「周报」。填入本周的工作记录，一键复制完整提示词。收藏到「我的」后，可以按自己的习惯改写、分类或置顶。社区更新会保留你的个人副本。

![社区页面实拍。使用分类和关键词筛选，直接收藏、填写或复制。](assets/library.png)

以上为工作台实际页面，使用演示业务资料。版本示例包含三个客户端生成的测试稿。

## Windows 桌面版 2.0.11

**把好用的提示词，留给下一次。**

说出你的想法，让 AI 问清细节，写成提示词。把满意的版本存进项目，下次打开就能接着改。

**[下载 Windows 桌面版 2.0.11](https://susu5.cn/desktop/v1/SUSU5-Tauri-2.0.11-x64.msi)**　·　[GitHub 安装包](https://github.com/susu5/susu5-ai-prompt-generator/releases/download/desktop-v2.0.11/SUSU5-Tauri-2.0.11-x64.msi)　·　[更新日志](https://github.com/susu5/susu5-ai-prompt-generator/releases/tag/desktop-v2.0.11)

Windows x64 · MSI · 53.1 MB　｜　其他 AI 客户端请用 [技能包 3.2.3](https://github.com/susu5/susu5-ai-prompt-generator/releases/tag/v3.2.3)

### 这次更新了什么

**换个保存位置，先看看里面有什么。** 在「设置 → 数据与备份 → 更改位置」中，选中「SUSU5提示词工作台」文件夹或它的上一级，就能看到资料库路径和项目、事项、历史版本、收藏数量。

- **已有资料库**　核对后点击「切换到此资料库」才会切换。选中本机共享库时，会提示切换后将与其他客户端共用这份资料。取消后仍使用原位置。
- **空文件夹**　继续使用原来的迁移流程。复制并校验完成后才更改位置，原文件夹会保留。
- **更新设置**　精简了版本和检查信息，将「自动更新工作台」改为「自动更新核心模板」。

### 安装和升级

1. 下载 Windows x64 的 MSI 文件，双击安装。桌面版自带 Node.js，运行窗口需要 Microsoft Edge WebView2。
2. 首次打开时，选择资料文件夹。已有资料可选择原文件夹或它的上一级，核对位置和记录数量后继续。
3. 要使用本机 Codex，请先安装并登录 Codex。也可在模型设置里配置自己的 API。使用 AI 功能时，相关输入和所选资料会发送给当前模型。

**从旧版升级**　2.0.7 及以上版本可以打开「设置 → 更新」，检查更新并选择「备份并安装」。手动安装时，先导出完整备份，从系统托盘退出旧版，再用原 Windows 账户运行 MSI。

[查看安装说明与完整性校验值](https://susu5.cn/downloads/#install)　·　[下载 SHA-256 校验文件](https://github.com/susu5/susu5-ai-prompt-generator/releases/download/desktop-v2.0.11/SUSU5-Tauri-2.0.11-x64.msi.sha256)

### 给工作台换个风格

多种主题可选，支持浅色和深色模式，也可以换上自己的背景图。以下为桌面客户端实拍。

| 浅色 | 深色 |
| --- | --- |
| ![多彩漫游 · 山丘探险家](assets/desktop-2.0.9/roam-day.png) | ![多彩漫游 · 星夜观测员](assets/desktop-2.0.9/roam-night.png) |
| ![卡牌书桌 · 蝶羽鎏光](assets/desktop-2.0.9/deck-day.png) | ![卡牌书桌 · 星轨金狐](assets/desktop-2.0.9/deck-night.png) |
| ![专注工作台 · 竹影书房](assets/desktop-2.0.9/focus-day.png) | ![专注工作台 · 蓝调静湖](assets/desktop-2.0.9/focus-night.png) |

## 怎么开始写提示词

- **一句话描述**　写下要做的事，让 AI 追问遗漏的细节。
- **填写需求卡**　准备好目标、对象、参考资料和限制，核对后再生成。
- **优化已有提示词**　粘贴原稿，或从项目里引用上次的版本，说明这次想调整什么。

## 网页版和其他客户端

- **网页版**　[打开工作台](https://susu5.cn/prompt/)。浏览词库、关键词搜索、填空、复制和收藏可以直接使用。AI 功能需要连接可用模型。
- **技能包 3.2.3**　[下载统一技能包](https://github.com/susu5/susu5-ai-prompt-generator/releases/download/v3.2.3/SUSU5-v3.2.3.zip) 或 [按客户端选择](https://susu5.cn/downloads/#clients)。解压后按随包说明在本机任务中连接。统一安装器需要 Node.js 18+，本机归档需要 Python 3.10+。在当前对话中逐轮处理时，请保持任务运行。
- **保存与归档**　开启自动保存后，工作台生成的提示词会存入历史。外部成稿只从授权来源归档。如需定期归类，可在「同步 → 在 Codex 启用定时归档」里复制指令并在 Codex 确认。
- **换电脑**　通过「设置 → 数据与备份」导出完整备份，再在新电脑上导入。网页和客户端分别保存，切换时不会自动合并。备份包含附件原件，请妥善保管。

本仓库用于产品介绍、版本公告和安装包下载。请在 [Releases](https://github.com/susu5/susu5-ai-prompt-generator/releases) 中选择 Windows MSI 或客户端技能包。GitHub 自动生成的 Source code 压缩包只包含本仓库的介绍材料。
