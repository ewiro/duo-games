# Steam 候选覆盖报告

扫描日期：2026-12-21（Asia/Shanghai）。

每个入口抽样前 100 条；多入口合并去重发现 654 款，本次新增 13 款。扫描是抽样防遗漏，不代表覆盖所有 Steam 游戏。

台账共 1096 款：正式收录 96 款，待核验 998 款，已排除 2 款。

类型标签只是发现线索；轻恐怖入口也可能返回重度恐怖作品，欢乐入口也不保证适合两人。待核验候选不出现在正式页面；已有排除状态与理由保持不变。

| 入口 | 状态 | 抽样数 | Steam 入口总数 |
| --- | --- | ---: | ---: |
| [双人合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685&term=two) | 成功 | 98 | 7905 |
| [在线合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3843) | 成功 | 100 | 13488 |
| [本地合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3841) | 成功 | 100 | 5819 |
| [双人解谜](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1664) | 成功 | 100 | 1782 |
| [双人对抗](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1775%2C7368) | 成功 | 100 | 3845 |
| [欢乐游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3859%2C4136) | 成功 | 100 | 6563 |
| [轻恐怖合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1667) | 成功 | 99 | 2442 |
| [热销游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=topsellers) | 成功 | 99 | 6932 |
| [热门新品](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularnew) | 成功 | 100 | 420 |
| [热门愿望单](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularwishlist) | 成功 | 100 | 5296 |

## 人工审核顺序

1. 核对 AppID、是否为已发行的游戏本体。
2. 从官方说明确认两名玩家能独立开始并完成主要玩法，记录人数、方式及双人限制。
3. 确认叙事符合项目范围，填写具体推荐理由、人数依据链接与核验日期。
4. 录入 catalogue.tsv 后运行 refresh 和 validate；排除时在候选台账写明原因。

## 本次新增候选（最多展示 40 条，完整清单在 data/candidates.tsv）

- [Kitchen Simulator 2](https://store.steampowered.com/app/688020/) — 双人合作
- [Did You See That?](https://store.steampowered.com/app/4830110/) — 双人解谜
- [PBA Pro Bowling 2027](https://store.steampowered.com/app/4522670/) — 双人对抗
- [Street League Football](https://store.steampowered.com/app/5610820/) — 双人对抗
- [Planet Coaster](https://store.steampowered.com/app/493340/) — 欢乐游戏
- [Act Normal](https://store.steampowered.com/app/4929280/) — 欢乐游戏
- [Dub Night Live](https://store.steampowered.com/app/5099290/) — 欢乐游戏
- [Yakuza Kiwami](https://store.steampowered.com/app/3717330/) — 热销游戏
- [Slime Rancher](https://store.steampowered.com/app/433340/) — 热销游戏
- [DJMAX RESPECT V](https://store.steampowered.com/app/960170/) — 热销游戏
- [Yakuza Kiwami 2](https://store.steampowered.com/app/3717340/) — 热销游戏
- [ARMORED CORE PRISONER'S VIGIL](https://store.steampowered.com/app/4413800/) — 热门愿望单
- [Stage Fright](https://store.steampowered.com/app/3260750/) — 热门愿望单
