# 进度草稿与 RDK 问题分流

把零散笔记整理成周报，或把 RDK 故障现象变成下一步能核对的问题。两份示例都只处理你提供的文字。无需登录团队私仓，也不需要接入设备。可直接保存文件，也可以先复制正文试用。

## 选一份，先试再装

- **要写进度** → [进度草稿](./ds-progress-draft/SKILL.md) · 查看已完成、风险、下一步和人时。
- **要查 RDK 问题** → [RDK 问题分流](./ds-rdk-triage/SKILL.md) · 根据已有现象，判断先查哪个环节。

这两份独立文本版分别对应团队的 `dev-progress-tracker` 和 `dev-rdk-router`。前者保留进展记录与周报整理，后者保留排障分流与资料选择。团队版的同步、写入和知识检索依赖专用服务与权限。这里仅生成文本，不包含这些操作。

在 GitHub 点上面的文件链接，切换到 Code 或 Raw 查看完整内容。点 Download raw file 或在 Raw 页面另存为 `SKILL.md`，保留文件头部的两条 `---` 分隔符及其中的内容。两份文件都叫 `SKILL.md`，请分别保存为 `ds-progress-draft/SKILL.md` 和 `ds-rdk-triage/SKILL.md`。已解压示例包的读者可直接打开对应文件夹。

**免安装试用** 将所选文件第二条 `---` 之后的正文与下面对应的输入一起贴给文本助手。只提供脱敏信息。已安装的读者可直接在输入前写 `$ds-progress-draft` 或 `$ds-rdk-triage`。对照要点判断结果，措辞可以不同。

## 试一试进度草稿

```text
周二，甲和乙全程一起做了 2 小时相机演示，完成了预览。
录制偶尔丢帧，周五准备复测，预计投入 1 人时，负责人还没定。
请写一份周报草稿，列出实际人时、预计人时和去重人数。
```

**预期草稿**

- 已完成 · 周二完成相机预览演示。
- 问题与风险 · 录制偶尔丢帧，影响范围待补。
- 下一步 · 周五复测录制丢帧。负责人、具体日期和通过标准待补。
- 投入 · 实际 2 + 2 = 4 人时，去重 2 人。预计复测 1 人时，单列。
- 再试一次 · 若补充“甲周三另做了 1 小时记录整理”，实际应为 5 人时，仍为 2 人。

## 试一试 RDK 问题分流

```text
我在 RDK X5 上运行相机推理示例，预览正常，但模型没有输出。
系统镜像和模型版本还没查。请列出待补信息和最少的检查步骤，说明判断依据。
```

**预期分流**

- 待补 · “没有输出”指调用失败、没有原始输出、结果为空还是画面没显示？补充镜像、运行时、模型和示例版本。
- 先看输入 · 预览正常只证明预览有图。确认推理是否收到对应帧，尺寸和格式是否符合模型要求。若同一来源也无法采集，再查设备识别。
- 再看模型 · 输入正常时核对加载、调用状态与原始输出。模型接口不清楚时核对同版本 Model Zoo 示例，系统环境报错时对照对应镜像的系统资料。
- 有原始输出时 · 核对解析和过滤前后的结果数。已有结果却没画面，再看显示。现有信息不足以断定硬件故障。

## 可选安装到 Codex

以下示例适用于 macOS 或 Linux 的常用终端，需要 Python 3 和已有的 `~/.codex/skills` 普通目录。使用自定义目录、符号链接或其他客户端时，请先用免安装方式。请先读完文件，再从包含 Skill 文件夹的目录操作。解压包中这里也是 `README.md` 所在目录。

<details>
<summary>展开只读检查和安装命令</summary>

**只读检查** 以进度草稿为例，输出 `OK` 表示文件可读。选 RDK 时把两段命令首行的 `ds-progress-draft` 换成 `ds-rdk-triage`。

```sh
file=ds-progress-draft/SKILL.md
test -f "$file" && test -r "$file" && echo OK
```

**保存一份** 仅复制选定文件。内容与本指南这一版不符、目标已存在或目录条件不满足时停止。

```sh
python3 -I - ds-progress-draft <<'PY'
from pathlib import Path
from hashlib import sha256
import os, sys
os.umask(0o077)
expected = {
    "ds-progress-draft": "f86dbc74044125c11ae8457cd52678fb72fec30d2a4e1edeea1005734a97eac9",
    "ds-rdk-triage": "d52a9753260c42b232c3df7ed82d4589834ff69a2a77cccf2687acd3de3d3480",
}
name = sys.argv[1]
base = Path(os.environ["HOME"]) / ".codex" / "skills"
src = Path(name) / "SKILL.md"
if name not in expected or not base.is_absolute() or os.getenv("CODEX_HOME"):
    sys.exit("请检查名称和默认目录设置")
for folder in (base.parent, base, src.parent):
    if folder.is_symlink() or not folder.is_dir():
        sys.exit("请检查目录")
if src.is_symlink() or not src.is_file():
    sys.exit("请检查源文件")
data = src.read_bytes()
if sha256(data).hexdigest() != expected[name]:
    sys.exit("文件与指南版本不符")
dest = base / name
try:
    dest.mkdir()
except OSError:
    sys.exit("目录已存在或无法创建，已停止")
out = dest / "SKILL.md"
created = False
try:
    with out.open("xb") as f:
        created = True
        f.write(data)
except BaseException:
    if created:
        out.unlink()
    dest.rmdir()
    raise
print("已保存", name)
PY
```

</details>

新开 Codex 会话，在 Skill 列表中查找对应名称，并用上面的输入自测。若未显示，先确认客户端支持本地 Skill 和该目录，再核对文件名及目录层级。保存成功只表示文件已复制。

**更新** 重新取得同一版指南和示例，先在新目录中阅读、对比并试用。保留自定义内容。确认更新时，将旧版同名文件夹移到技能目录外单独备份，再按新版指南保存。若验证失败，先移出新版，再移回原文件夹。
