# Steam 候选覆盖报告

扫描日期：2026-12-14（Asia/Shanghai）。

每个入口抽样前 100 条；多入口合并去重发现 665 款，本次新增 48 款。扫描是抽样防遗漏，不代表覆盖所有 Steam 游戏。

台账共 1083 款：正式收录 96 款，待核验 985 款，已排除 2 款。

类型标签只是发现线索；轻恐怖入口也可能返回重度恐怖作品，欢乐入口也不保证适合两人。待核验候选不出现在正式页面；已有排除状态与理由保持不变。

| 入口 | 状态 | 抽样数 | Steam 入口总数 |
| --- | --- | ---: | ---: |
| [双人合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685&term=two) | 成功 | 98 | 7647 |
| [在线合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3843) | 成功 | 100 | 12987 |
| [本地合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3841) | 成功 | 100 | 5715 |
| [双人解谜](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1664) | 成功 | 100 | 1751 |
| [双人对抗](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1775%2C7368) | 成功 | 100 | 3764 |
| [欢乐游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=3859%2C4136) | 成功 | 100 | 6338 |
| [轻恐怖合作](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&tags=1685%2C1667) | 成功 | 99 | 2383 |
| [热销游戏](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=topsellers) | 成功 | 99 | 6455 |
| [热门新品](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularnew) | 成功 | 100 | 357 |
| [热门愿望单](https://store.steampowered.com/search/results/?query=&start=0&count=50&category1=998&infinite=1&cc=cn&l=english&filter=popularwishlist) | 成功 | 100 | 5279 |

## 人工审核顺序

1. 核对 AppID、是否为已发行的游戏本体。
2. 从官方说明确认两名玩家能独立开始并完成主要玩法，记录人数、方式及双人限制。
3. 确认叙事符合项目范围，填写具体推荐理由、人数依据链接与核验日期。
4. 录入 catalogue.tsv 后运行 refresh 和 validate；排除时在候选台账写明原因。

## 本次新增候选（最多展示 40 条，完整清单在 data/candidates.tsv）

- [Marathon](https://store.steampowered.com/app/3065800/) — 在线合作
- [Wartales](https://store.steampowered.com/app/1527950/) — 在线合作
- [It Takes Another Two](https://store.steampowered.com/app/4377440/) — 双人合作
- [Men of War II](https://store.steampowered.com/app/1128860/) — 双人合作
- [Toukiden 2](https://store.steampowered.com/app/551730/) — 双人合作
- [Purrfect Together: Two Cozy Cats](https://store.steampowered.com/app/5374710/) — 双人合作
- [GOD EATER 2 Rage Burst](https://store.steampowered.com/app/438490/) — 双人合作
- [Animal Shelter 2](https://store.steampowered.com/app/2658510/) — 双人合作
- [Into the Radius 2](https://store.steampowered.com/app/2307350/) — 双人合作
- [Fart Together](https://store.steampowered.com/app/5117550/) — 本地合作、欢乐游戏
- [LEGO® Party!](https://store.steampowered.com/app/1969370/) — 本地合作
- [Worms W.M.D](https://store.steampowered.com/app/327030/) — 本地合作
- [Dino Epoch: Fantasy Tale](https://store.steampowered.com/app/4528660/) — 双人解谜
- [Gaelic Football Laochra](https://store.steampowered.com/app/3115530/) — 双人对抗
- [Monster Jam™ Showdown](https://store.steampowered.com/app/2350280/) — 双人对抗
- [Red Rising](https://store.steampowered.com/app/4653530/) — 双人对抗
- [Cricket 26 - The Official Game of the Ashes](https://store.steampowered.com/app/3468650/) — 双人对抗
- [Stuck On Me](https://store.steampowered.com/app/5589670/) — 欢乐游戏、热销游戏、热门新品
- [The Poker Saint](https://store.steampowered.com/app/4413290/) — 欢乐游戏、轻恐怖合作
- [SEND MORE MEN](https://store.steampowered.com/app/5571410/) — 欢乐游戏
- [Meltdown Crew](https://store.steampowered.com/app/4824220/) — 欢乐游戏
- [Dear Passengers: Airline Chaos](https://store.steampowered.com/app/5303060/) — 欢乐游戏
- [CRYO](https://store.steampowered.com/app/2564910/) — 轻恐怖合作
- [Dead Rising 4](https://store.steampowered.com/app/543460/) — 轻恐怖合作
- [Hollow Knight: Silksong](https://store.steampowered.com/app/1030300/) — 热销游戏、热门新品
- [Assassin's Creed Valhalla](https://store.steampowered.com/app/2208920/) — 热销游戏、热门新品
- [Hollow Knight](https://store.steampowered.com/app/367520/) — 热销游戏、热门新品
- [MELTY BLOOD: TYPE LUMINA](https://store.steampowered.com/app/1372280/) — 热销游戏
- [Inscryption](https://store.steampowered.com/app/1092790/) — 热销游戏、热门新品
- [Abyssal Lapidary](https://store.steampowered.com/app/3797790/) — 热销游戏、热门新品
- [GEARSMITH](https://store.steampowered.com/app/5467120/) — 热销游戏
- [Dirt Town](https://store.steampowered.com/app/5275590/) — 热销游戏、热门新品
- [ARMORED CORE™ VI FIRES OF RUBICON™](https://store.steampowered.com/app/1888160/) — 热销游戏、热门新品
- [Warhammer 40,000: Rogue Trader](https://store.steampowered.com/app/2186680/) — 热销游戏、热门新品
- [鬼谷八荒 Tale of Immortal](https://store.steampowered.com/app/1468810/) — 热销游戏
- [Chinese Parents](https://store.steampowered.com/app/736190/) — 热销游戏
- [WRC 9 FIA World Rally Championship](https://store.steampowered.com/app/1267540/) — 热销游戏
- [Drink the Ocean](https://store.steampowered.com/app/3498670/) — 热销游戏
- [Witchfire](https://store.steampowered.com/app/3156770/) — 热销游戏
- [Voyagers of Nera](https://store.steampowered.com/app/2686630/) — 热销游戏
