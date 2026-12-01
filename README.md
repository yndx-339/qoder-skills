# Qoder Skills

自建 Qoder Skill 合集。每个技能一个目录，复制目录到 `~/.qoder-cn/skills/` 即可使用。

## 技能索引

| 技能 | 分类 | 用途 | 入口 |
| --- | --- | --- | --- |
| `windows-install-channel` | 工具技术 | Windows 软件安装通道与验收：winget 用户级/管理员级分工、UAC 预期、商店空壳别名、PATH 损坏检测 | [SKILL.md](windows-install-channel/SKILL.md) |

## 安装

```bash
cp -r windows-install-channel ~/.qoder-cn/skills/
```

重启会话或执行 `/skills reload` 后生效。

## 归档约定

- 分类沿用四类：学术写作 / 科研管理 / 工具技术 / 生活事务。
- 新增技能 = 新增同名目录 + 本表加一行。
- 每个技能自包含：`SKILL.md`（必需）+ `scripts/`、`references/`（按需）。
