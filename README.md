# canstyle

**给中文学术汇报和答辩用的 Codex PPT 排版技能。** 把报告、原图或已有 PPT 交给 Codex，选一种风格，就能按同一套规则安排标题、公式、图表和结论。页数、章节、学校标识与保存位置由你决定。

| 学术简约风 | 学术线条风 |
| :--- | :--- |
| [![学术简约风 · 桥梁监测课题的封面、目录、曲线和公式示例](docs/images/minimal.jpg)](docs/images/minimal.jpg) | [![学术线条风 · 磁浮悬浮系统的封面、目录、模型和仿真示例](docs/images/linework.jpg)](docs/images/linework.jpg) |
| **适合文献汇报、理论推导、课程展示。** 白底黑标题，用对齐和间距组织图文，少量深红标出关键差异。 | **适合工程答辩、实验汇报、仿真对比。** 蓝色标题条写重点，虚线框划分区域，多组图表并排比较。 |
| [放大简约风示例](docs/images/minimal.jpg) · [阅读排版规则](skills/canstyle/references/B.md) | [放大线条风示例](docs/images/linework.jpg) · [阅读排版规则](skills/canstyle/references/C.md) |

## 安装到 Codex

在 Codex 对话框里发送下面这行命令。安装完成后，重新启动 Codex，再输入 `$canstyle` 调用。

```text
$skill-installer install https://github.com/CanWang-BJTU/canstyle/tree/main/skills/canstyle
```

也可以在仓库首页选择 **Code → Download ZIP**。解压后找到 [skills/canstyle](skills/canstyle) 文件夹，确认其中有 `SKILL.md` 和 `references`。把这个文件夹交给 Codex，告诉它“请把这个文件夹安装为个人技能 canstyle”。更多安装方法见 [OpenAI 技能安装说明](https://github.com/openai/skills#installing-a-skill)。

## 复制一句开始

**从报告制作答辩稿**　附上报告和清晰的图表原件。

```text
$canstyle 用学术线条风把这份报告做成 10 分钟的答辩 PPT。实物图、简化图和受力图分三栏，复杂框图通栏，优化前后的曲线左右对齐。每页用一句话概括主要发现，保留图例、单位和数据来源。
```

**整理已有 PPT**　适合沿用学校或课题组的母版。

```text
$canstyle 用学术简约风优化这份文献汇报。保留原有母版、页序和正文，统一标题、图题和段距，把公式与变量说明排在一起，重点检查投影时能否读清下标。
```

**只改几页**　可以指定页码和需要保留的内容。

```text
$canstyle 只调整第 6 到 9 页。沿用当前风格，裁掉曲线图外侧的空白，对齐绘图区，放大坐标和图例。保留原始数据与文字，其他页面保持原样。
```

## 使用提示

- **想沿用自己的学校模板？** 请同时附上母版或一份现有 PPT。示例中的校标、列车照片和课程名称只用于展示版式，安装包里没有学校母版或原始作业。
- **没有选风格？** 修改已有文件时优先沿用原设计。新稿可让 Codex 根据材料选择一种主风格。
- **曲线放大后仍然模糊？** 尽量提供矢量图、高清原图或可重绘的数据。只有低分辨率截图时，可以把复杂图单独放一页。
- **找不到技能或提示已安装？** 先确认安装的是直接包含 [SKILL.md](skills/canstyle/SKILL.md) 的文件夹。已有同名自定义版本时，先备份自己的改动，再决定是否更新。

## 分享与反馈

这是个人整理的排版规则。预览图保留原课题标题，使用示例署名。学校标识仅供展示，项目与相关学校没有官方隶属关系。

欢迎在 [Issues](https://github.com/CanWang-BJTU/canstyle/issues) 反馈排版问题。请注明使用的风格、页面类型和期望效果，附图前请遮去姓名、学号及未公开数据。
