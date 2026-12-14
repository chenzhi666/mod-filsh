<p align="center">
  <a href="https://chenzhi666.github.io/mod-filsh/"><img src="readme-cover.svg" width="920" alt="Mod Fish：蓝黄海报和摸鱼船票，点击打开在线演示"></a>
</p>

<h1 align="center">摸了么 · Mod Fish</h1>

<p align="center"><strong>工作有进度条，休息也该有个按钮。</strong></p>

<p align="center">一个可以点、可以玩，也欢迎一起改的休息打卡实验。</p>

<p align="center">
  <a href="https://chenzhi666.github.io/mod-filsh/"><strong>打开在线演示</strong></a>
  · <a href="https://chenzhi666.github.io/mod-filsh/#promo">观看 30 秒宣传片</a>
  · <a href="https://chenzhi666.github.io/mod-filsh/?variant=A">直达 App</a>
  · <a href="CONTRIBUTING.md">参与贡献</a>
  · <a href="https://github.com/chenzhi666/mod-filsh/issues/new">提 Issue</a>
  · <a href="https://github.com/chenzhi666/mod-filsh">去 GitHub 点 Star</a>
</p>

## 30 秒认识「摸了么」

[![摸了么宣传片封面：工作有进度条，休息也该有个按钮。点击前往播放器。](promo-cover.png)](https://chenzhi666.github.io/mod-filsh/#promo)

[在线播放](https://chenzhi666.github.io/mod-filsh/#promo) · [下载 MP4](https://chenzhi666.github.io/mod-filsh/mod-fish-promo.mp4)

## 一个原型，三种玩法

| 入口 | 可以试玩什么 |
| --- | --- |
| [活动首页](https://chenzhi666.github.io/mod-filsh/) | 领取摸鱼通行证；点开「摸鱼船票」进入 GitHub 仓库或反馈。 |
| [手机 App](https://chenzhi666.github.io/mod-filsh/?variant=A) | 打卡、调整休息提醒、切换日／周／月／年榜单，试试模拟积分兑换。 |
| [团队战报](https://chenzhi666.github.io/mod-filsh/?variant=C) | 查看小队动态、模拟群警告，以及两张榜单的前 5 名。 |

> **这是一个原型，不是员工监控系统。** 奖金、保证金、设备状态、群通知和品牌福利均为模拟，不读取设备、不发消息，也不会发生真实交易。数据只保存在当前页面，刷新即重置。

## 先玩 30 秒

1. 打开 [App 演示](https://chenzhi666.github.io/mod-filsh/?variant=A)，点 **现在摸鱼**，选咖啡、散步、放空或下午茶。确认后，时长、积分和小队动态会更新。
2. 点底部 **排行**，切换日、周、月、年。摸鱼榜的 `+¥` 是预计分得的模拟奖金，内卷榜的 `−¥` 是个人预计扣减。
3. 点 **返回首页 → 查看团队战报**，看看同一份数据如何变成小队播报。

| 摸鱼榜：预计分得 | 内卷榜：预计扣减 |
| :---: | :---: |
| <img src="preview-fish-rank.png" width="250" alt="手机摸鱼榜，显示绿色正金额"> | <img src="preview-work-rank.png" width="250" alt="手机内卷榜，显示红色负金额"> |

[看活动首页截图](preview-poster.png) · [看打卡弹层](preview-app-dialog.png) · [看团队战报截图](preview-live.png)

## 本地运行

```sh
git clone https://github.com/chenzhi666/mod-filsh.git
cd mod-filsh
```

用浏览器打开 [index.html](index.html) 即可。三个演示视图、交互和模拟数据都在这个文件中，使用原生 HTML、CSS 和 JavaScript；不需要安装依赖、启动后端或配置 API 密钥。

## 下一版，想和你一起做

这个项目想回答一个问题：**怎么提醒团队按时休息，又不把休息变成另一场竞赛？** 不用先写代码，试完留下一个具体的想法，就是贡献。

| 如果你想做 | 可以从这里开始 |
| --- | --- |
| 反馈体验 | [提一个 Issue](https://github.com/chenzhi666/mod-filsh/issues/new)：写下你点了什么、实际发生了什么、你希望怎样。界面问题欢迎附截图。 |
| 改设计或文案 | 试试小屏或只用键盘操作；也可以写一条不公开点名的休息提醒。 |
| 写代码 | 试做可选的本地打卡历史，或给打卡和榜单切换补回归测试。 |

想提交代码？先[看看现有 Issues](https://github.com/chenzhi666/mod-filsh/issues)，或新开一个讨论改动范围。[贡献指南](CONTRIBUTING.md)列出了 Fork、提交 PR 和验证改动的步骤。

想以后回来看看？可以在 [GitHub 仓库](https://github.com/chenzhi666/mod-filsh)右上角点 **Star**。也欢迎把[在线演示](https://chenzhi666.github.io/mod-filsh/)发给那个总忘记休息的搭子。

**别只比谁更忙，来一起把休息设计得更好。**
