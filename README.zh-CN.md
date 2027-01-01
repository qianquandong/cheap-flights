# cheap-flights

[English](./README.md) | **中文**

一个 [Claude Code](https://claude.com/claude-code) skill：找出一条航线上真正可订的最低价，并告诉你它试过的省钱办法里哪些真起了作用。

你给它出发地、目的地、日期、舱位、人数和航司偏好。它先在 Google Flights 上查价，再把一个细心的人会手动做的灵活操作全跑一遍：临近机场、灵活日期、拆成两张单程，外加单独提醒你查一下 Google Flights 看不到的 Southwest。最后报告哪些操作压低了价格、哪些没有。

它不代订任何东西。

## 安装

```bash
git clone https://github.com/qianquandong/cheap-flights ~/.claude/skills/cheap-flights
pipx install flights && pipx inject flights click
```

`inject` 这步不能省：[`flights`](https://github.com/punitarani/fli) 0.9.0 声明了 `typer` 却没带上 `click`，直接安装的话第一次运行就报 `ModuleNotFoundError: No module named 'click'`。不需要 API key。

## 使用

中英文都行：

> 帮我找十月达拉斯飞上海的便宜机票，经济舱

也可以直接用 `fli`：

```bash
fli dates DFW PVG --from 2026-10-01 --to 2026-11-01 --round --duration 14
fli flights DFW PVG 2026-10-01 --return 2026-10-15 --bags 1 --exclude-basic --format json
```

## 它会查什么

- **日期灵活性**：通常是最大的杠杆，一条命令的事。
- **临近机场**：出发和到达城市圈的备选机场，以结果里的实际到达机场为准，不信查询回显。
- **Southwest**：标记出来让你自己查。Southwest 不在 Google Flights 上架，`fli` 看不到它。美国国内航线上，这是「最便宜」报错最常见的原因。skill 会提醒你，但不去操作它家的网站。
- **拆单程对比往返**：美国国内有时能省 15–30%，有时反而贵得多。查过才算数，不靠猜。
- **真实成本**：把入围航班按含行李、剔除 basic economy 重新算价。123 美元的票价加 60 美元的手提行李，并不比 150 美元带两件免费行李便宜。

## 限制

已知的坑，提前写明白，省得用的时候才发现。

- **数据源只有 Google**，所以它必须可访问。访问不了的地方（最典型是中国大陆）这个 skill 用不了，也不会硬撑，没有备用后端。
- **没有订票链接。** `fli` 没有 `booking` 子命令，JSON 里只有 `booking_token` 没有 URL，所以 skill 给你的是 Google Flights 的*搜索*链接，不是直达行程的深链。
- **只按一名乘客算价。** CLI 永远按单个成人查价。库里有 `PassengerInfo` 但没暴露出来，多人总价要到搜索页上确认。skill 不会拿单价乘人数，因为人多了可能落进下一个价格档。
- **Southwest 只是个提示，不是搜索。** 它家的深链会被剥到只剩出发机场，真要查价就得填表提交，这种浏览器自动化 skill 刻意不做。它告诉你去看，你自己去看。
- **没有浏览器兜底。** `fli` 挂了 skill 会直说，给你一个搜索链接，不会转头手动扒页面。
- Google Flights 只放出大约 11 个月的库存。查更远的日期不会报错，只是没数据。
- `fli` 是爬虫，Google 一改版就可能坏。skill 的兜底是用浏览器读页面，并且被明确要求：查价失败时绝不能拿记忆里的价格顶上。
- 8 个月开外的票价又少又飘，当趋势看，别当报价用。
- 不做积分和里程票，见 [borski/travel-hacking-toolkit](https://github.com/borski/travel-hacking-toolkit)。也不提供签证和过境规则建议：最便宜的航线不一定是你合法能走的那条。

## License

MIT。航班数据来自 [`fli`](https://github.com/punitarani/fli)（MIT），与 Google 无关联。

项目由 [Jack Qian](https://aimanjack.com/zh/) 维护。
