# Steam 候选覆盖报告

扫描日期：2026-11-30（Asia/Shanghai）。

每个入口抽样前 100 条；多入口合并去重发现 648 款，本次新增 32 款。扫描是抽样防遗漏，不代表覆盖所有 Steam 游戏。

台账共 1008 款：正式收录 96 款，待核验 910 款，已排除 2 款。

类型标签只是发现线索；轻恐怖入口也可能返回重度恐怖作品，欢乐入口也不保证适合两人。待核验候选不出现在正式页面；已有排除状态与理由保持不变。

| 入口 | 状态 | 抽样数 | Steam 入口总数 |
| --- | --- | ---: | ---: |
| [双人合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685&term=two) | 成功 | 98 | 7288 |
| [在线合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3843) | 成功 | 100 | 12305 |
| [本地合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3841) | 成功 | 100 | 5546 |
| [双人解谜](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1664) | 成功 | 100 | 1697 |
| [双人对抗](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1775%2C7368) | 成功 | 100 | 3627 |
| [欢乐游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3859%2C4136) | 成功 | 100 | 6035 |
| [轻恐怖合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1667) | 成功 | 100 | 2309 |
| [热销游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=topsellers) | 成功 | 100 | 6563 |
| [热门新品](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularnew) | 成功 | 100 | 391 |
| [热门愿望单](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularwishlist) | 成功 | 100 | 5255 |

## 人工审核顺序

1. 核对 AppID、是否为已发行的游戏本体。
2. 从官方说明确认两名玩家能独立开始并完成主要玩法，记录人数、方式及双人限制。
3. 确认叙事符合项目范围，填写具体推荐理由、人数依据链接与核验日期。
4. 录入 catalogue.tsv 后运行 refresh 和 validate；排除时在候选台账写明原因。

## 本次新增候选（最多展示 40 条，完整清单在 data/candidates.tsv）

- [No Asteroids](https://store.steampowered.com/app/5527800/) — 在线合作、欢乐游戏、热销游戏、热门新品
- [SHRED A BILLION](https://store.steampowered.com/app/5472080/) — 在线合作
- [Assetto Corsa Competizione](https://store.steampowered.com/app/805550/) — 在线合作
- [Goobies 2](https://store.steampowered.com/app/3565090/) — 双人合作
- [Battlefleet Gothic: Armada 2](https://store.steampowered.com/app/573100/) — 双人合作
- [Terminus: Zombie Survivors 2](https://store.steampowered.com/app/4416380/) — 双人合作
- [Pixel Gun 2](https://store.steampowered.com/app/3456950/) — 双人合作
- [Circle Empires 2](https://store.steampowered.com/app/3093020/) — 双人合作
- [Sniper: Ghost Warrior 2](https://store.steampowered.com/app/34870/) — 双人合作
- [Ultimate Fishing® Simulator 2](https://store.steampowered.com/app/1136380/) — 双人合作
- [Door Kickers: Action Squad](https://store.steampowered.com/app/686200/) — 本地合作
- [Rayman Legends Retold](https://store.steampowered.com/app/4084710/) — 本地合作
- [The LEGO® NINJAGO® Movie Video Game](https://store.steampowered.com/app/640590/) — 本地合作
- [Me and You](https://store.steampowered.com/app/4933500/) — 本地合作、双人解谜
- [Nine Parchments](https://store.steampowered.com/app/471550/) — 本地合作
- [Split Brain Samsara](https://store.steampowered.com/app/4370210/) — 双人解谜
- [Door Kickers](https://store.steampowered.com/app/248610/) — 双人解谜
- [Strange Brigade](https://store.steampowered.com/app/312670/) — 双人解谜
- [Monster Energy Supercross - The Official Videogame 6](https://store.steampowered.com/app/2058750/) — 双人对抗
- [Shark Mart](https://store.steampowered.com/app/4704000/) — 欢乐游戏
- [One More Lawn](https://store.steampowered.com/app/5378110/) — 欢乐游戏
- [Grave Mistakes](https://store.steampowered.com/app/4635290/) — 欢乐游戏、轻恐怖合作
- [SILENT HILL f](https://store.steampowered.com/app/2947440/) — 热销游戏、热门新品
- [Morimens](https://store.steampowered.com/app/3052450/) — 热销游戏
- [SILENT HILL 2](https://store.steampowered.com/app/2124490/) — 热销游戏、热门新品
- [Sakura Arms ~Radiant Duels~](https://store.steampowered.com/app/3446770/) — 热销游戏
- [Hades II](https://store.steampowered.com/app/1145350/) — 热销游戏、热门新品
- [Reshine](https://store.steampowered.com/app/4253570/) — 热销游戏
- [Cities: Skylines](https://store.steampowered.com/app/255710/) — 热销游戏、热门新品
- [Hades](https://store.steampowered.com/app/1145360/) — 热销游戏、热门新品
- [lucky me](https://store.steampowered.com/app/5052710/) — 热销游戏
- [Expedition: Into Darkness](https://store.steampowered.com/app/3126410/) — 热门愿望单
