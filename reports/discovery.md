# Steam 候选覆盖报告

扫描日期：2026-12-07（Asia/Shanghai）。

每个入口抽样前 100 条；多入口合并去重发现 651 款，本次新增 27 款。扫描是抽样防遗漏，不代表覆盖所有 Steam 游戏。

台账共 1035 款：正式收录 96 款，待核验 937 款，已排除 2 款。

类型标签只是发现线索；轻恐怖入口也可能返回重度恐怖作品，欢乐入口也不保证适合两人。待核验候选不出现在正式页面；已有排除状态与理由保持不变。

| 入口 | 状态 | 抽样数 | Steam 入口总数 |
| --- | --- | ---: | ---: |
| [双人合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685&term=two) | 成功 | 99 | 7410 |
| [在线合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3843) | 成功 | 100 | 12533 |
| [本地合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3841) | 成功 | 100 | 5602 |
| [双人解谜](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1664) | 成功 | 100 | 1717 |
| [双人对抗](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1775%2C7368) | 成功 | 100 | 3676 |
| [欢乐游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3859%2C4136) | 成功 | 100 | 6142 |
| [轻恐怖合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1667) | 成功 | 100 | 2332 |
| [热销游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=topsellers) | 成功 | 98 | 6619 |
| [热门新品](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularnew) | 成功 | 100 | 381 |
| [热门愿望单](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularwishlist) | 成功 | 100 | 5254 |

## 人工审核顺序

1. 核对 AppID、是否为已发行的游戏本体。
2. 从官方说明确认两名玩家能独立开始并完成主要玩法，记录人数、方式及双人限制。
3. 确认叙事符合项目范围，填写具体推荐理由、人数依据链接与核验日期。
4. 录入 catalogue.tsv 后运行 refresh 和 validate；排除时在候选台账写明原因。

## 本次新增候选（最多展示 40 条，完整清单在 data/candidates.tsv）

- [Dumpster Gang](https://store.steampowered.com/app/2870790/) — 在线合作、欢乐游戏、热销游戏、热门新品
- [The Spell Brigade](https://store.steampowered.com/app/2904000/) — 在线合作、热销游戏
- [Mayday Airways](https://store.steampowered.com/app/5460910/) — 在线合作、欢乐游戏、热销游戏
- [FreeStyle Football 2](https://store.steampowered.com/app/4004820/) — 在线合作
- [Put Out The Sun](https://store.steampowered.com/app/5575420/) — 在线合作、欢乐游戏、热销游戏
- [WE'RE ALL IN!](https://store.steampowered.com/app/4183130/) — 在线合作
- [Return to Campus II: Billionaire Heir Goes to School](https://store.steampowered.com/app/4676660/) — 双人合作
- [Warhammer 40,000: Dawn of War II - Anniversary Edition (Classic)](https://store.steampowered.com/app/15620/) — 双人合作
- [Puzzling Places - 3D Jigsaw Sim](https://store.steampowered.com/app/3530820/) — 双人解谜
- [Crypt of the NecroDancer](https://store.steampowered.com/app/247080/) — 本地合作
- [胡来！文字麻将](https://store.steampowered.com/app/5135870/) — 欢乐游戏
- [Tennis World Tour 2](https://store.steampowered.com/app/1223910/) — 双人对抗
- [GRIP: Combat Racing](https://store.steampowered.com/app/396900/) — 双人对抗
- [Prinny Party: Going Overboard!](https://store.steampowered.com/app/4509300/) — 双人对抗
- [Mewgenics](https://store.steampowered.com/app/686060/) — 热销游戏、热门新品
- [World of Tanks](https://store.steampowered.com/app/1407200/) — 热销游戏、热门新品
- [Crimson Banner: War of Liberation](https://store.steampowered.com/app/4168190/) — 热销游戏
- [No Such Person](https://store.steampowered.com/app/4922070/) — 热销游戏
- [Phoenix Wright: Ace Attorney Trilogy](https://store.steampowered.com/app/787480/) — 热销游戏
- [Legend of the Dragon King](https://store.steampowered.com/app/4773970/) — 热销游戏
- [SCRAPSCRAP](https://store.steampowered.com/app/5279840/) — 热销游戏
- [Buckshot Roulette](https://store.steampowered.com/app/2835570/) — 热销游戏
- [S.T.A.L.K.E.R. 2: Heart of Chornobyl](https://store.steampowered.com/app/1643320/) — 热销游戏、热门新品
- [Blind Descent](https://store.steampowered.com/app/1209970/) — 轻恐怖合作
- [Defilade](https://store.steampowered.com/app/5246700/) — 热门愿望单
- [Danganronpa 2x2](https://store.steampowered.com/app/3751230/) — 热门愿望单
- [DRAGON QUEST MONSTERS: The Withered World](https://store.steampowered.com/app/3681610/) — 热门新品
