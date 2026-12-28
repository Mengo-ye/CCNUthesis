# CCNUthesis（博士学位论文精简版）

本仓库基于开源项目 [xkwxdyy/CCNUthesis](https://github.com/xkwxdyy/CCNUthesis)（`v1.4.6`）精简定制，专为**华中师范大学博士学位论文**撰写整理为平铺目录工程，移除开发测试、历史归档及本/硕专用素材，做到开箱即用。

> [!WARNING]
> 本模板为非官方模板，与华中师范大学教务处、研究生院及各学院无官方合作关系。不同学院或年份的格式细则可能有所调整，请以学校及所在学院最新学位论文格式规范为准。

## 环境要求

- **TeX 发行版**：TeX Live（推荐较新版本，已内置 `xeCJK`、`biblatex`、`biblatex-gb7714-2015` 等宏包）
- **编译引擎**：`XeLaTeX` + `Biber`（项目已提供 `latexmkrc`，推荐使用 `latexmk`）
- **文件编码**：所有 `.tex` 与 `.bib` 文件请统一使用 **UTF-8** 编码

## 快速编译

在项目根目录执行：

```bash
# 推荐：使用 latexmk 自动完成 XeLaTeX + Biber 多轮编译
latexmk
```

如需手动分步编译：

```bash
xelatex main
biber main
xelatex main
xelatex main
```

清理编译产生的辅助文件：

```bash
latexmk -c   # 仅清理辅助文件，保留 main.pdf
latexmk -C   # 清理辅助文件及 main.pdf
```

## 目录结构

```text
.
├── main.tex                  # 论文主文件（文档类选项与章节组织）
├── ccnu-setup.tex            # 个人信息、封面与排版样式配置
├── CCNUthesis.cls            # 论文模板核心文档类
├── CCNUthesis-main.bib       # 参考文献 BibTeX 数据库
├── gb7714-CCNU.cbx           # 国标参考文献引用样式（GB/T 7714-2015）
├── latexmkrc                 # latexmk 编译配置（默认 XeLaTeX）
├── front/
│   ├── abstract.tex          # 中英文摘要
│   └── notation.tex          # 主要符号表（不需要可在 main.tex 中注释）
├── body/
│   ├── chapter0.tex          # 常用命令与环境示例章（正式写作时可注释）
│   └── chapter1.tex ~ 4.tex  # 正文章节
├── back/
│   ├── appendix.tex          # 附录
│   ├── publications.tex      # 攻读学位期间取得的研究成果（按需在 main.tex 中启用）
│   └── acknowledgements.tex  # 致谢
└── images/                   # 黑色校徽、博士页眉校徽与各版本版权声明页 PDF
```

## 常用配置说明

### 1. 文档类选项（`main.tex`）

在 `main.tex` 顶部 `\documentclass[...]{CCNUthesis}` 中按需组合以下选项：

```latex
% 默认电子版（无空白页）
\documentclass[type = doctor]{CCNUthesis}

% 使用 2023 年后的新版版权声明页
\documentclass[type = doctor, copyright-version = new]{CCNUthesis}

% 盲审版（隐去个人信息，保留版权页并将校名替换为 XXXXXX）
\documentclass[type = doctor, blind-version = blind-schoolname]{CCNUthesis}

% 博士双面打印版（含空白页）+ 新版版权声明页
\documentclass[type = doctor, copyright-version = new, version = print-doctor]{CCNUthesis}
```

常用键值说明：

| 选项 | 可选值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `type` | `doctor` | `doctor` | 学位类型（本仓库已精简为博士专用素材） |
| `version` | `electronic` \| `print-doctor` | `electronic` | `electronic` 无空白页；`print-doctor` 为博士双面打印版 |
| `blind-version` | `false` \| `true` \| `blind-schoolname` | `false` | `true` 隐去个人信息、校名与版权页；`blind-schoolname` 保留版权页但校名显示为 `XXXXXX` |
| `copyright-version` | `old` \| `new` | `old` | `old` 对应旧版声明页；`new` 对应 2023 年后的新版声明页 |

### 2. 个人信息与样式设置（`ccnu-setup.tex`）

- **个人信息（`info`）**：填写中英文题目、姓名、导师姓名与职称、学院、专业、研究方向及关键词（注意 `\ccnusetup{...}` 内部不要留空行）。
- **中文字体（`style.cjk-font`）**：默认 `fandol`（开源字体但存在一定缺字）；建议按操作系统选择：
  - macOS：`cjk-font = mac`
  - Windows：`cjk-font = windows`
  - Linux / 跨平台：`cjk-font = fandol` 或 `sourcehan`
- **封面与页眉（`style`）**：默认 `cover-type = math`（可切为 `word`），封面校徽与博士正文页眉校徽均已统一使用黑色版（`ccnulogo_black.png` / `doctorlogo_black.png`）。
- **博士研究成果页**：`main.tex` 中的 `\include{./back/publications.tex}` 默认被注释，正式写作时取消注释即可输出“攻读学位期间取得的研究成果”。

### 3. 参考文献引用

本模板默认启用 `bib-style = ccnu-doctor`（国标顺序编码制），正文提供两种引用命令：

- **上标引用**：`\cite{key}`（用于去掉引用后句子仍完整的场景）
- **行内引用**：`\parencite{key}`（用于“见文献 [1]”等句子结构依赖引用的场景）

## 致谢与协议

- 上游模板：[xkwxdyy/CCNUthesis](https://github.com/xkwxdyy/CCNUthesis)（基于 [stone-zeng/fduthesis](https://github.com/stone-zeng/fduthesis) 开发，参考文献样式基于 [hushidong/biblatex-gb7714-2015](https://github.com/hushidong/biblatex-gb7714-2015) 定制）
- 开源协议：遵循 [LPPL v1.3c](LICENSE) 协议
