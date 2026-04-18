# Codex Citation Workflow Skill

一个面向 Codex 的开源 Skill，用于把“论文引用文献补全与防幻觉工作流”固化为可复用能力。它适合处理如下任务：

- 清除原稿中的旧引用与旧参考文献列表
- 逐句识别哪些陈述需要外部文献支撑
- 联网检索真实文献并避免参考文献幻觉
- 回填编号引用并生成终稿
- 用三角色交叉审计做最终核验

## 仓库结构

- `anti-hallucination-citation-workflow/`
  真正的 Codex Skill 目录
- `install_to_codex.sh`
  将该 Skill 安装到本机 `~/.codex/skills/`

## 本地安装

```bash
cd /Users/panrui/Desktop/代码/Codex/codex-citation-workflow-skill
./install_to_codex.sh
```

安装后，Codex 可通过 `$anti-hallucination-citation-workflow` 调用该技能。

## 典型调用方式

```text
Use $anti-hallucination-citation-workflow to remove old citations from this draft, build a citation-needs report, find one real paper per sentence online, fill the references back in, and run the final anti-hallucination audit.
```

## 说明

- 这个 Skill 默认优先处理 `.txt` 和 `.md` 草稿。
- 如果源文件是 `.docx`，应与本机 `doc` Skill 联用，以保证 Word 版式和高亮更稳。
- 联网检索阶段需要实时核验，不允许离线臆造参考文献。
