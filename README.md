# 双语文献阅读 · bilingual-paper-reader

输入英文论文题名、论文网址或 DOI，Codex 会自行查找可访问的全文，并生成中英对照阅读页。也可以把 PDF、HTML 或粘贴的正文转换为一份可离线阅读的中英对照 HTML。阅读页沿用原文的章节标题、编号和顺序，支持逐段对照、术语释义和带备注的彩色标注。

## 安装

已安装 Git 的用户可在终端执行以下命令，将技能安装到 Codex 技能目录。

**Windows（PowerShell）**

```powershell
git clone https://github.com/yjiaeee/bilingual-paper-reader.git "$env:USERPROFILE/.agents/skills/bilingual-paper-reader"
```

**macOS / Linux**

```sh
git clone https://github.com/yjiaeee/bilingual-paper-reader.git ~/.agents/skills/bilingual-paper-reader
```

也可以在 GitHub 点击 **Code → Download ZIP**，解压后将包含 `SKILL.md` 和 `assets` 的文件夹命名为 `bilingual-paper-reader`，放入个人目录下的 `.agents/skills/`。[Codex 技能文档](https://developers.openai.com/codex/skills/)

## 使用

在 Codex 中给出论文题名、网址或 DOI，例如：

> 阅读 DOI 10.1109/TIP.2021.3061276，做成中英对照。

也可以直接附上论文：

> 把这篇论文做成中英对照阅读页。

也可以限定范围：

> 用 $bilingual-paper-reader 只做方法和结果两节，保留原节号，解释图中的英文标签和统计指标。

生成后，在浏览器中打开 HTML。英文原文和中文译文逐段配对；点击关键术语可查看中文释义，展开图下说明可查阅坐标轴、图例和缩写。期刊论文题头列出作者单位的中英文名称，并注明可核实的期刊影响因子、五年影响因子及指标年度。

## 阅读与标注

| 想做什么 | 操作 |
| --- | --- |
| 切换阅读布局 | 重复点击同一个对照按钮，在「左右对照」和「上下对照」之间切换；也可选择「仅中文」或「仅英文」。 |
| 标记原句 | 选中正文，点击「添加标注」，选择黄、绿、蓝、粉中的一种颜色，按需填写备注。 |
| 查看或修改笔记 | 点击已有高亮，或从「标注列表」选择原句。编辑框右上角的「放大／缩小」可调整书写空间。 |
| 保存并带走笔记 | 用桌面版 Edge 或 Chrome 打开本地 HTML，点击「保存到原文件」。首次保存时选择当前打开的 HTML 并允许写入；之后复制这份文件即可一并带走标注。 |
