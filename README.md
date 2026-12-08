# LLM Wiki Maintainer

让 Agent 把散落的资料整理成有出处、能持续修订的 Markdown Wiki。**只需选一个本地目录就能开始，无需 Multica 账号。** 已有 Multica Docs 的团队也可以把知识库镜像到本地。每个工作区或独立本地根目录从三种模板中选择一种。

| 模板 | 首页入口 |
| --- | --- |
| A · 个人综合库 | 我的项目、产品线、主题和长期偏好 |
| B · 独立产品库 | 一个产品或产品族的版本、能力、使用方式和政策 |
| C · 团队产品组合库 | 团队目标、多条产品线的职责、交接与共享规范 |

## 在 Multica 中从 URL 导入

打开「从 URL 导入」，把下面的 skills.sh 地址粘贴到 **Skill URL**，点击「导入」，再将 Skill 绑定给 Agent。

```text
https://skills.sh/kinpoe-ray/llm-wiki-maintainer/llm-wiki-maintainer
```

也可以粘贴 GitHub 子目录地址：

```text
https://github.com/kinpoe-ray/llm-wiki-maintainer/tree/main/skills/llm-wiki-maintainer
```

如果看到 `SKILL.md not found at the root`，说明导入器查找的是仓库根目录。本仓库的入口位于 `skills/llm-wiki-maintainer/`，复制上面任一完整地址即可。

## 在本地终端安装

```sh
npx skills add kinpoe-ray/llm-wiki-maintainer --skill llm-wiki-maintainer
```

安装后对 Agent 说：「先预览三个模板。我想只在本地目录维护自己的知识库，给我看推荐的首页和原始资料放在哪里。」

独立本地模式用 Python 3 标准库创建 `Raw/`、`Wiki/`、`index.md`、`AGENTS.md` 和 `log.md`。跨工具交换时可参考 OKF 约定。有 Multica Docs 的团队还可以选用主库加本地镜像，同步需要已登录并具有相应访问权限的 `multica` CLI。文档解析可配合 [Firecrawl Local Docs](https://github.com/kinpoe-ray/firecrawl-local-docs) 使用。

[skills.sh 安装页](https://skills.sh/kinpoe-ray/llm-wiki-maintainer/llm-wiki-maintainer) · [Skill 说明](skills/llm-wiki-maintainer/SKILL.md) · [个人模板](skills/llm-wiki-maintainer/references/personal.md) · [产品模板](skills/llm-wiki-maintainer/references/product.md) · [团队模板](skills/llm-wiki-maintainer/references/team.md)
