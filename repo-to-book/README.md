# Repo to Book

在 Codex 中用 `$repo-to-research` 整理大纲、准备材料，再用 `$repo-to-write` 写样章和全书。两个技能可独立安装，也可以在不同模型中使用同一个专题目录。

## 在对话中使用

以下示例以请求处理流程为主题。把 `<仓库路径或 URL>` 换成你的源码位置，`./pipeline-book` 是存放大纲、材料和书稿的专题目录。

**1. 给出大概思路，先选骨架**

> $repo-to-research 我想给新加入的工程师讲清楚一个请求怎样穿过 pipeline，以及出错时应该先查哪里。源码在 `<仓库路径或 URL>`，专题目录用 ./pipeline-book。请先帮我整理大纲。

模型先复述主线，在对话中给出 2～3 道边界选择题和 2～3 种骨架，每章标明读者收获。你可以回复“读者选排障工程师，按请求走读，但把失败案例提前”。选定或混搭后，模型才整理成 `outline.md` 供确认；若你已有明确目录，模型直接整理并附结构边界检查意见。

**2. 确认大纲，开始调研**

> 大纲可以了，按这版深入调研。

模型按确认的大纲分析源码、核验证据，把各章材料和配图存入专题目录。调研完成后，你可以在当前会话或另一个模型中启动写作。

**3. 复用材料，评审一章完整样稿**

> $repo-to-write ./pipeline-book 用现有调研材料，把“请求执行链路”这一章写完整给我评审。

交稿前，编辑从初读者角度指出跳步与冗余，主写手定点修订并对照材料核实。样章附 2～3 组选择题，你可以直接选切入顺序、术语密度和难段的局部写法。省略章名时模型自选代表章。若你说“第一段拗口”，模型会先给几个改写版本，等你选中再写入正文。

**4. 确认样章风格，一次写完余章**

> 风格可以。后面都按“先走一个具体请求，再解释机制”的方式写，把剩余章节一次写完。

模型将通用风格偏好记入 `outline.md`，逐章对照样章写完余章，冷审各章及章间衔接，统稿并生成离线版 `dist/book.html`。需要 PDF 时，在确认消息中加上“同时生成 PDF”。

同一会话里，两次确认都可以直接用自然语言回复。换会话时，调用对应技能并指定同一个专题目录；换机器时，复制整个目录。写作模型可从 `writing-review.md` 读取样章评审进度。

## 专题目录结构

```text
专题目录/
├── outline.md                  # 全书约定和逐章大纲，唯一版本
├── START_HERE.md               # 另一模型接手时的四项核心说明
├── research.json               # 章节顺序、材料和配图路径、就绪状态
├── sources.md                  # 研究来源索引，供核对
├── review.md                   # 研究核验结果与已知缺口
├── evidence/                   # 多章共用的证据
├── chapters/
│   ├── 01-toolchain/
│   │   ├── materials.md        # 研究阶段写，按大纲小节组织（区分正文素材与核对底稿）
│   │   ├── assets/             # 本章实际使用的图片及可编辑源
│   │   └── manuscript.md       # 写作阶段写，本章正式正文
│   └── 02-architecture/
│       └── …
├── book.json                   # 写作阶段登记正文、结构图和构建配置
├── writing-review.md           # 写作统稿与渲染检查记录
└── dist/                       # 离线 HTML，按需生成 PDF
```

## 写作风格约定

写作风格独立维护在 [skills/repo-to-write/references/writing-style.md](skills/repo-to-write/references/writing-style.md)：

1. **标题直接陈述技术对象，不用引导式问题**（如用“算子融合与输出轴序”，不用“为什么系统要分成这几层？”）。
2. **保留必要英文术语，不要机械翻译**（如 `descriptor`、`tile`、`stride`、`pass`、`pipeline`、`fallback` 直接保留英文）。
3. **开门见山写因果，去 ChatGPT 腔**（删掉公关式开场与总结升华，不造抽象包装词，并列字段直接进表或图）。

## 常用脚本命令

```bash
# 安装技能到 ~/.agents/skills/
python scripts/install.py

# 阶段一：初始化与检查研究素材
python skills/repo-to-research/scripts/research.py init ./topic-dir --title "专题名称" --repo "<URL>"
python skills/repo-to-research/scripts/research.py check ./topic-dir

# 阶段二：同目录准备写作配置、检查与构建
python skills/repo-to-write/scripts/book.py prepare ./topic-dir
python skills/repo-to-write/scripts/book.py check ./topic-dir
python skills/repo-to-write/scripts/book.py check ./topic-dir --delivery
python skills/repo-to-write/scripts/book.py build ./topic-dir

# 运行回归测试与打包
python -m unittest discover -s tests -v
python scripts/package.py --out /tmp/release-out
```
