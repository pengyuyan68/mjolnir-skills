# 浏览器操作 Agent Skills 参考

本目录记录适合 Agent 操作浏览器的开源项目入口与选型说明。内容是独立整理的索引，不包含第三方项目代码。请在采用前查看各项目的许可证、依赖、维护状态与安全说明。

## 候选项目

| 项目 | 侧重点 | 适合场景 |
|---|---|---|
| [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) | 面向 Agent 的浏览器操作 skill 项目 | 评估可复用的浏览器操作说明与工具集成方案 |
| [browser-act/skills](https://github.com/browser-act/skills) | 浏览器自动化相关 skills 集合 | 查看面向 Agent 的任务型 skill 组织方式 |
| [SawyerHood/dev-browser](https://github.com/SawyerHood/dev-browser) | 开发者浏览器自动化工具与 Agent 辅助 | 评估需要本地工具/运行时配合的工作流 |

## 在 ChatGPT 中使用的边界

把项目文件放进 GitHub 仓库并不会自动安装成 ChatGPT 插件或启用浏览器控制。ChatGPT 是否能操纵浏览器，取决于当前会话是否提供浏览器工具及其权限。可将本目录作为评估清单，随后按目标平台支持的 skill 安装方式部署。

## 评估与安装前检查

1. 阅读项目 README、许可证和最近维护记录。
2. 确认 skill 的运行时依赖、浏览器权限和数据处理方式。
3. 不要向未知脚本提供登录凭证、Cookie、访问令牌或敏感网页内容。
4. 在隔离环境用无敏感数据的页面先验证基本操作。
5. 按目标 Agent 平台要求安装 skill，并确认它实际出现在可用工具或 skills 列表中。

## 当前结论

本次通过已连接的 GitHub 工具检索了上述公开仓库。当前会话没有提供可交互浏览器控制工具，因此无法代替用户在 GitHub 页面中点击操作；GitHub API 连接可读写授权仓库。此文件已作为索引提交到本仓库。
