# 备份备注（mattpocock-skills）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 榜单来源：https://weixin.qq.com/sph/AMBX0ZNXsh（微信视频号「AI早咖啡」· Skill 安装榜 2026-12-10）

## 对应榜单条目

第 06 项 grilling + 第 07 项 grill-me + 第 10 项 grill-with-docs（同一个仓库，个人开发者 Matt Pocock：6,700 / 6,300 / 4,900 每天）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/mattpocock/skills |
| 备份仓库 | https://github.com/cenjinqing/jscode_mattpocock-skills |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 344,140（2026-12-10 查询） |
| 体积 | 2.6 MB |
| 语言 | Shell |
| 分支 / tag 页数 | 上游 2 / 1，备份 2 / 1（每页 100 条） |

## 用途

方案拷问系列：`grilling` 把方案拆成一轮轮问题；`grill-me` 用追问把方案问清楚；`grill-with-docs` 追问时顺手写下决策文档（术语表 + ADR）。

## 审计结论

无 `preinstall/postinstall/prepare` 钩子；4 个 workflow 为 check/needs-info/release/triage-label；主体是 `skills/` 下的 Markdown 与少量脚本。**干净**。

## 风险与注意事项

三项榜单条目共用此仓库，技能位置分别为 `skills/productivity/grilling`、`skills/productivity/grill-me`、`skills/engineering/grill-with-docs`。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/mattpocock/skills.git
git fetch upstream && git merge upstream/main
```
