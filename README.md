# 伴学师 SOP 整理（tutor-sop）

将教学案例、选题过程、聊天记录或旧稿整理成新人可以复现的教学 SOP，并通过飞书 CLI 创建云文档。

## 适用场景

- 还原老师的一次真实操作，补齐学情证据、选题依据、操作步骤和检查标准。
- 查找并核对具体试卷、题号，等待老师确认网上找到的题目。
- 将扫描件、手写作答、公式和表格转录为可编辑内容，保留学生原来的错答。
- 创建飞书 SOP，回读核验后交付文档链接。

仅需要解题时不必启用。

## 仓库内容

- [tutor-sop/SKILL.md](./tutor-sop/SKILL.md)：Skill 的完整规则，是后续迭代的主要文件。
- [tutor-sop/assets/example.xml](./tutor-sop/assets/example.xml)：飞书 DocxXML 语法示例，包含表格、公式和学生原答。
- [tutor-sop-lark-cli.zip](./tutor-sop-lark-cli.zip)：初始版本安装包；后续更新以源码目录为准。
- [CHANGELOG.md](./CHANGELOG.md)：变更记录。

## 安装与使用

下载源码或安装包，将 `tutor-sop` 文件夹放入 Codex 的 Skills 目录：

- Linux / macOS / WSL：`~/.codex/skills/tutor-sop/`
- Windows：`%USERPROFILE%\.codex\skills\tutor-sop\`

Botmux 在 WSL 中运行时，安装到运行 Agent 的 Linux 用户目录。安装后开启新的 Agent 会话。

也可以通过 Git 获取源码并安装，以下命令适用于 Linux / macOS / WSL：

```sh
git clone https://github.com/kunshanyep-beep/tutor-sop.git
cd tutor-sop
mkdir -p ~/.codex/skills
cp -R tutor-sop ~/.codex/skills/
```

创建飞书云文档需要在 Agent 的运行环境中安装并授权 `lark-cli`，具备相应的文档读取、创建或更新权限。本仓库不包含飞书账号配置和凭据。联网查题、OCR 等操作还需要 Agent 具备对应能力。

示例请求：

> 帮我把这次给学生选题的过程整理成新人能复现的 SOP，生成飞书文档。先读已有材料，只追问缺失的信息。

## 更新与迭代

修改 `tutor-sop/SKILL.md`；需要调整转录格式时，同时修改 XML 示例。在 `CHANGELOG.md` 中记录改动原因和行为变化，通过 Git 提交保存历史。涉及判断规则的改动，建议用一次真实案例检查是否还能按步骤复现。

仓库更新不会自动覆盖已经安装的 Skill。在本地仓库目录执行以下命令同步，再开启新的 Agent 会话：

```sh
git pull --ff-only
cp -R tutor-sop ~/.codex/skills/
```

如果本机 Skill 有尚未提交的修改，先将它们同步到仓库并保存，再执行更新。发布新的 ZIP 时，应从当前 `tutor-sop/` 目录重新打包，保持源码与安装包一致。
