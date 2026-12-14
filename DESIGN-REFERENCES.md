# 首页与 README 的设计参考

## README 的展示顺序

参考 [GitHub 官方 README 指南](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) 对「项目做什么、如何上手、在哪里获得帮助」的区分：用品牌封面和首屏链接吸引试玩，主文档保留视图入口与截图，具体反馈和 PR 步骤交给贡献指南。

参考 [Excalidraw 的仓库首页](https://github.com/excalidraw/excalidraw#readme) 的首屏链接组，以及 [Mermaid 的仓库首页](https://github.com/mermaid-js/mermaid#readme) 把 Live Editor 与贡献指南分开的做法。摸了么采用「项目名和一句话 → 可点的真实截图 → 快速体验 → 本地运行 → 贡献」的顺序。两张榜单并排展示新版的正负金额；没有已发布的版本或未确认的许可证声明，就不添加对应徽章。

## 在线首页与参与入口

- [Excalidraw README](https://github.com/excalidraw/excalidraw#readme) 把编辑器链接放在开头，与文档等资源并列。这里让在线演示成为 README 的第一个入口，让示意图也可以直接打开 App 演示。
- [Mermaid README](https://github.com/mermaid-js/mermaid#readme) 前置 Live Editor，并区分试用工具和参与贡献。这里同样把「先试一下」和「参加下一版」分开：用原海报带人进入打卡，用「一起做下一版」把有兴趣的人引到参与区。
- [Mermaid 在线编辑器](https://mermaid.live/) 是可立即使用的体验入口。这里保留首页上的可交互打卡作为主操作，将 GitHub 仓库放在顶部，反馈和支持动作放在参与区。
- [GitHub 的 Star 官方指南](https://docs.github.com/en/get-started/exploring-projects-on-github/saving-repositories-with-stars) 说明需要在仓库页使用 Star 按钮。这里通过普通链接打开仓库，不代替访客点 Star，也不加载第三方计数脚本。
