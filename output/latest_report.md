# 自我进化轮巡

**本轮时间 UTC：** 2026-12-27T17:15:08Z
**版本：** 0.5.0-ave-cache-wallet-behavior-prep
**S0 时间锚点：** 2026-06-16T16:15:17+09:00

## 一句话结论
本轮从 161 个合并Token中筛出 5 个主观察候选。v0.5已在v0.4.1基础上增加AVE周缓存真实接口接入框架、Smart Wallet持久保存、wallet_behavior_latest.json，以及BSC Transfer级钱包行为样本。注意：BSC当前是Transfer样本，不等同完整Swap解码。
合约地址可用 25 个，缺失 0 个；缺失地址的候选不能进入后续链上精查。

## 本轮扫描摘要
| 指标 | 数量 |
|---|---:|
| 原始池子记录 | 309 |
| 合并后Token | 161 |
| 输出候选 | 25 |
| 主观察 | 5 |
| 次观察 | 10 |
| PVP风险池 | 8 |
| 成熟池观察 | 2 |
| 低优先观察 | 0 |
| 多池Token | 9 |
| 多池冲突 | 5 |
| Symbol桥接合并 | 3 |
| 合约地址可用 | 25 |
| 合约地址缺失 | 0 |
| Micro层 | 9 |
| Early层 | 9 |
| Liquid层 | 6 |
| Mature层 | 1 |
| 需要链上确认 | 23 |
| 紧急精查候选 | 2 |

## v0.5 数据确认状态
| 项目 | 状态 |
|---|---|
| AVE Smart Wallet周缓存 | active，钱包数 3591，刷新时间 2026-12-21T03:20:21Z，是否过期 否 |
| 链上预检 | 本轮检查 12 个，验证通过 12 个，失败 0 个 |
| Helius状态 | 未配置，SOL使用公共RPC或跳过增强解析 |
| 当前精查层级 | 0.5.0-chain-preflight-plus-wallet-behavior：地址/账户预检 + v0.5钱包行为样本，完整Swap留存仍待下一版 |
| 钱包行为样本 | 本轮检查 6 个，BSC Transfer样本 4 个，SOL签名级 2 个，AVE钱包命中 0 个 |

## 第一部分：生成结果表格

### A. 上次记录结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| AT | BSC | [0x9be6...26c130](https://bscscan.com/token/0x9be61a38725b265bc3eb7bfdf17afdfc9d26c130) | 主观察 | Score 88; Tier Liquid; LP $781.2K; Vol24H $3.30M; 24H +4.67%; V/LP 4.22x; 池数 1; 分项 L17/V17/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 主观察 | Score 86; Tier Liquid; LP $1.48M; Vol24H $5.91M; 24H -6.78%; V/LP 4.00x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [neet](https://dexscreener.com/solana/5wnu5qhdprgrl37ffcd6tmmqzugqgxwafgz477rshthy) | SOL | [Ce2gx9...o3pump](https://solscan.io/token/Ce2gx9KGXJ6C9Mp5b5x1sn9Mg87JwEbrQby4Zqo3pump) | 主观察 | Score 84; Tier Liquid; LP $1.49M; Vol24H $255.6K; 24H -1.00%; V/LP 0.17x; 池数 1; 分项 L20/V10/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| POWER | BSC | [0x9dc4...ea1223](https://bscscan.com/token/0x9dc44ae5be187eca9e2a67e33f27a4c91cea1223) | 主观察 | Score 81; Tier Early; LP $564.9K; Vol24H $2.02M; 24H -3.85%; V/LP 3.57x; 池数 1; 分项 L16/V16/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [NOAF](https://dexscreener.com/solana/hxuwrzgynqwmynsfmshyq8vhix8m5smenwzl7uxpdprh) | SOL | [jY8DH3...47pump](https://solscan.io/token/jY8DH3P138xCXCEiYLC359TJRwUo2GviQbu6R47pump) | 主观察 | Score 78; Tier Early; LP $414.7K; Vol24H $174.7K; 24H +4.17%; V/LP 0.42x; 池数 1; 分项 L15/V9/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| GWEI | BSC | [0x3011...2f7d49](https://bscscan.com/token/0x30117e4bc17d7b044194b76a38365c53b72f7d49) | 次观察 | Score 78; Tier Early; LP $720.6K; Vol24H $5.26M; 24H -8.74%; V/LP 7.30x; 池数 1; 分项 L17/V17/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 次观察 | Score 77; Tier Liquid; LP $2.05M; Vol24H $127.2K; 24H -0.17%; V/LP 0.06x; 池数 1; 分项 L20/V8/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| CLAUDIA | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 次观察 | Score 74; Tier Early; LP $424.9K; Vol24H $299.0K; 24H -8.51%; V/LP 0.70x; 池数 2; 分项 L15/V10/B17/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [SOLC](https://dexscreener.com/solana/3eezxpgc5z3ezx1ymqmxyeko96hohke8dxpnqaq9qntc) | SOL | [9Dhqtq...AUSoLC](https://solscan.io/token/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | 次观察 | Score 73; Tier Early; LP $102.6K; Vol24H $264.9K; 24H -4.73%; V/LP 2.58x; 池数 5; 分项 L9/V10/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [ZOGE](https://dexscreener.com/solana/uqsejnkhstusxkz3a33g9zt5f3yfn4haug1ayzmkfye) | SOL | [61ZExs...Yuf4A4](https://solscan.io/token/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | 次观察 | Score 71; Tier Micro; LP $91.7K; Vol24H $97.1K; 24H +1.33%; V/LP 1.06x; 池数 3; 分项 L9/V7/B22/Buy12/Risk-3 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |

### B. 本轮扫描结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 主观察 | Score 86; Tier Liquid; LP $1.46M; Vol24H $5.29M; 24H -7.23%; V/LP 3.63x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| GWEI | BSC | [0x3011...2f7d49](https://bscscan.com/token/0x30117e4bc17d7b044194b76a38365c53b72f7d49) | 主观察 | Score 83; Tier Early; LP $725.7K; Vol24H $3.94M; 24H -7.62%; V/LP 5.42x; 池数 1; 分项 L17/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| POWER | BSC | [0x9dc4...ea1223](https://bscscan.com/token/0x9dc44ae5be187eca9e2a67e33f27a4c91cea1223) | 主观察 | Score 80; Tier Early; LP $563.8K; Vol24H $1.60M; 24H -4.80%; V/LP 2.83x; 池数 1; 分项 L16/V15/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | 主观察 | Score 80; Tier Early; LP $657.3K; Vol24H $1.04M; 24H +7.12%; V/LP 1.58x; 池数 1; 分项 L17/V14/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| pippin | SOL | [Dfh5Dz...mApump](https://solscan.io/token/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | 主观察 | Score 80; Tier Liquid; LP $2.48M; Vol24H $2.01M; 24H +16.72%; V/LP 0.81x; 池数 1; 分项 L20/V16/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [CLAUDIA](https://dexscreener.com/solana/fe7bpdycs74gqicuf14hwgumtopkv1d9mdyvx5btohfr) | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 次观察 | Score 79; Tier Early; LP $417.5K; Vol24H $270.0K; 24H -6.50%; V/LP 0.65x; 池数 4; 分项 L15/V10/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| [NOAF](https://dexscreener.com/solana/hxuwrzgynqwmynsfmshyq8vhix8m5smenwzl7uxpdprh) | SOL | [jY8DH3...47pump](https://solscan.io/token/jY8DH3P138xCXCEiYLC359TJRwUo2GviQbu6R47pump) | 次观察 | Score 78; Tier Early; LP $416.7K; Vol24H $174.7K; 24H +3.21%; V/LP 0.42x; 池数 1; 分项 L15/V9/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 次观察 | Score 77; Tier Liquid; LP $2.05M; Vol24H $148.0K; 24H -0.18%; V/LP 0.07x; 池数 1; 分项 L20/V8/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| [neet](https://dexscreener.com/solana/5wnu5qhdprgrl37ffcd6tmmqzugqgxwafgz477rshthy) | SOL | [Ce2gx9...o3pump](https://solscan.io/token/Ce2gx9KGXJ6C9Mp5b5x1sn9Mg87JwEbrQby4Zqo3pump) | 次观察 | Score 74; Tier Liquid; LP $1.51M; Vol24H $169.9K; 24H +1.51%; V/LP 0.11x; 池数 1; 分项 L20/V8/B22/Buy0/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [EMBER](https://dexscreener.com/solana/2y6pcqa4fep3jlifdan9jvmw7lsk8f3gwstfy8p7trae) | SOL | [5dvXTZ...k4QEC6](https://solscan.io/token/5dvXTZ5qwgafnHtwu3Ls3QrWx1U4LQsFeCuJgkk4QEC6) | 次观察 | Score 69; Tier Early; LP $223.4K; Vol24H $70.0K; 24H +3.63%; V/LP 0.31x; 池数 3; 分项 L12/V6/B22/Buy8/Risk-3 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| $1 | SOL | [GHichs...Djpump](https://solscan.io/token/GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump) | 次观察 | Score 69; Tier Early; LP $347.2K; Vol24H $1.75M; 24H +60.42%; V/LP 5.03x; 池数 1; 分项 L14/V15/B8/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [mihao](https://dexscreener.com/solana/ho1asg6wgh1ffxdehrk2f4ggt1hoxo9s5jclmdqeyebz) | SOL | [4CxjZy...8spump](https://solscan.io/token/4CxjZyMNoF1p6eXHXHv1TWpS2X47CuUmLwtGe18spump) | 次观察 | Score 68; Tier Early; LP $240.3K; Vol24H $87.7K; 24H -0.01%; V/LP 0.36x; 池数 1; 分项 L13/V6/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [VIN](https://dexscreener.com/bsc/0xde52cff316d8a70256bee647073312c1aa7ee2cf) | BSC | [0x85E4...06a988](https://bscscan.com/token/0x85E43bF8faAF04ceDdcD03d6C07438b72606a988) | 次观察 | Score 67; Tier Liquid; LP $1.52M; Vol24H $64.66; 24H +0.39%; V/LP 0.00x; 池数 1; 分项 L20/V0/B22/Buy12/Risk-11 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [ZOGE](https://dexscreener.com/solana/uqsejnkhstusxkz3a33g9zt5f3yfn4haug1ayzmkfye) | SOL | [61ZExs...Yuf4A4](https://solscan.io/token/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | 次观察 | Score 66; Tier Micro; LP $97.5K; Vol24H $119.2K; 24H +9.28%; V/LP 1.22x; 池数 3; 分项 L9/V7/B17/Buy12/Risk-3 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [67](https://dexscreener.com/solana/dmafl613xtipua3jfnyczavwt7xsiyf9cr3qmrmzqhb6) | SOL | [9Avytn...Chpump](https://solscan.io/token/9AvytnUKsLxPxFHFqS6VLxaxt5p6BhYNr53SD2Chpump) | 次观察 | Score 66; Tier Early; LP $216.9K; Vol24H $53.9K; 24H -5.06%; V/LP 0.25x; 池数 1; 分项 L12/V5/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |

### C. PVP风险池明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| [TAPP](https://dexscreener.com/solana/hqoce93wzqivud65qcuzkjwtaow1d1herwsswqu4gbfn) | SOL | [2DJHA6...s3pump](https://solscan.io/token/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | 24H未过热但已明显波动；买卖略偏买入；LP未达主观察门槛；24H成交合格；LP偏薄；Volume/LP偏高 | Score 31; Tier Micro; LP $40.1K; Vol24H $790.2K; 24H -71.51%; V/LP 19.71x; 池数 2; 分项 L6/V13/B8/Buy8/Risk-28 | 只记录热度，不进入主榜 |
| Hedwig | SOL | [Hu7o93...Ctpump](https://solscan.io/token/Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；Volume/LP极端偏高 | Score 30; Tier Micro; LP $58.2K; Vol24H $2.99M; 24H +2305.78%; V/LP 51.38x; 池数 2; 分项 L7/V17/B0/Buy12/Risk-30 | 只记录热度，不进入主榜 |
| [PRECIOUS](https://dexscreener.com/solana/ggwjqahvx1jcctqpbgxfnylhqc5sveqs1rgy2gqtxb2a) | SOL | [svd6Af...A9pump](https://solscan.io/token/svd6AfM6VTQdQWvF81YXBGy1cSNYunPwdpxdUA9pump) | 24H未过热但已明显波动；买卖略偏买入；LP未达主观察门槛；24H成交合格；LP偏薄；Volume/LP极端偏高 | Score 23; Tier Micro; LP $49.6K; Vol24H $7.32M; 24H -68.87%; V/LP 147.57x; 池数 1; 分项 L6/V17/B8/Buy8/Risk-40 | 只记录热度，不进入主榜 |
| [didi](https://dexscreener.com/solana/85nimg2nbjwjvtlyh943d4yacndajetjt4epfgdgwvvr) | SOL | [9GC5eq...Frpump](https://solscan.io/token/9GC5eq7DFZsTaxni3443UTrNUdnH5X9VuudZwaFrpump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP偏高 | Score 18; Tier Micro; LP $20.9K; Vol24H $401.1K; 24H +310.00%; V/LP 19.23x; 池数 1; 分项 L3/V11/B0/Buy8/Risk-28 | 只记录热度，不进入主榜 |
| [Snape](https://dexscreener.com/solana/dvqumj4m3wk5rrnwaosg8tusvg3bpzutfhmramkkyszs) | SOL | [4xiJeo...Zcpump](https://solscan.io/token/4xiJeoxuZxuHURTLWfWtvbNdbhz1kEAPjPh7s7Zcpump) | 买卖基本均衡；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP偏高 | Score 15; Tier Micro; LP $38.8K; Vol24H $467.9K; 24H +661.00%; V/LP 12.07x; 池数 2; 分项 L5/V11/B0/Buy3/Risk-28 | 只记录热度，不进入主榜 |
| [1SOL](https://dexscreener.com/solana/7hyeea8bzokkjsruxfvmrcltstfovpejhzbbyqaju1tg) | SOL | [77jmiN...qipump](https://solscan.io/token/77jmiNVuizhaZeCeUpgqBicmg1U7sWxg5jDpUDqipump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 11; Tier Micro; LP $1.7K; Vol24H $1.47M; 24H -97.69%; V/LP 867.45x; 池数 2; 分项 L0/V15/B0/Buy12/Risk-40 | 只记录热度，不进入主榜 |
| [POPCZ](https://dexscreener.com/bsc/0xa2fcd5f78e8fad0940b30f3815e20b44ae1b4d74) | BSC | [0x1c04...167777](https://bscscan.com/token/0x1c049FBaEcec99a4A22c81C41A1cA882B5167777) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 10; Tier Micro; LP $23.9K; Vol24H $1.32M; 24H +256.00%; V/LP 55.44x; 池数 5; 分项 L3/V15/B0/Buy8/Risk-40 | 只记录热度，不进入主榜 |
| [TESTNET](https://dexscreener.com/solana/7xsa3xy83rkh2bbdo47mscyg8kxcxkyg7d3enyrnqqma) | SOL | [DSenzx...ogpump](https://solscan.io/token/DSenzxKkwWvsV1AFCmTuLVs6M5oiv1KUBkfvrmogpump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 7; Tier Micro; LP $20.4K; Vol24H $600.2K; 24H +289.00%; V/LP 29.37x; 池数 9; 分项 L3/V12/B0/Buy8/Risk-40 | 只记录热度，不进入主榜 |

### D. 成熟池观察明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| ARK | BSC | [0xcae1...618b9d](https://bscscan.com/token/0xcae117ca6bc8a341d2e7207f30e180f0e5618b9d) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；LP超过早期Alpha主榜上限；FDV超过早期Alpha主榜上限；成熟大池；成熟大市值 | Score 74; Tier Mature; LP $58.62M; Vol24H $6.57M; 24H +0.52%; V/LP 0.11x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| PIEVERSE | BSC | [0x0e63...0225a9](https://bscscan.com/token/0x0e63b9c287e32a05e6b9ab8ee8df88a2760225a9) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；FDV超过早期Alpha主榜上限；市值超过早期Alpha主榜上限；成熟大市值 | Score 74; Tier Liquid; LP $3.17M; Vol24H $5.20M; 24H +2.63%; V/LP 1.64x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |

### E. 链上确认/紧急精查表
| Token | 链 | 合约地址 | 是否需要链上确认 | 紧急精查 | 预检状态 | 原因 |
|---|---|---|---|---|---|---|
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| [NOAF](https://dexscreener.com/solana/hxuwrzgynqwmynsfmshyq8vhix8m5smenwzl7uxpdprh) | SOL | [jY8DH3...47pump](https://solscan.io/token/jY8DH3P138xCXCEiYLC359TJRwUo2GviQbu6R47pump) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| GWEI | BSC | [0x3011...2f7d49](https://bscscan.com/token/0x30117e4bc17d7b044194b76a38365c53b72f7d49) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| POWER | BSC | [0x9dc4...ea1223](https://bscscan.com/token/0x9dc44ae5be187eca9e2a67e33f27a4c91cea1223) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| pippin | SOL | [Dfh5Dz...mApump](https://solscan.io/token/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [CLAUDIA](https://dexscreener.com/solana/fe7bpdycs74gqicuf14hwgumtopkv1d9mdyvx5btohfr) | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；多池数据冲突，需链上/聚合源复核 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [neet](https://dexscreener.com/solana/5wnu5qhdprgrl37ffcd6tmmqzugqgxwafgz477rshthy) | SOL | [Ce2gx9...o3pump](https://solscan.io/token/Ce2gx9KGXJ6C9Mp5b5x1sn9Mg87JwEbrQby4Zqo3pump) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [EMBER](https://dexscreener.com/solana/2y6pcqa4fep3jlifdan9jvmw7lsk8f3gwstfy8p7trae) | SOL | [5dvXTZ...k4QEC6](https://solscan.io/token/5dvXTZ5qwgafnHtwu3Ls3QrWx1U4LQsFeCuJgkk4QEC6) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；多池数据冲突，需链上/聚合源复核 |

### F. 钱包行为 / AVE命中样本表
| Token | 链 | 合约地址 | 行为状态 | 行为层级 | AVE命中 | 判断 |
|---|---|---|---|---|---:|---|
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| [NOAF](https://dexscreener.com/solana/hxuwrzgynqwmynsfmshyq8vhix8m5smenwzl7uxpdprh) | SOL | [jY8DH3...47pump](https://solscan.io/token/jY8DH3P138xCXCEiYLC359TJRwUo2GviQbu6R47pump) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| GWEI | BSC | [0x3011...2f7d49](https://bscscan.com/token/0x30117e4bc17d7b044194b76a38365c53b72f7d49) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| POWER | BSC | [0x9dc4...ea1223](https://bscscan.com/token/0x9dc44ae5be187eca9e2a67e33f27a4c91cea1223) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| pippin | SOL | [Dfh5Dz...mApump](https://solscan.io/token/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |

## 第二部分：逻辑复盘表格

### A. 上次逻辑总结表
| 逻辑项 | 上次规则 | 本轮验证 |
|---|---|---|
| 主观察门槛 | LP >= $100K，且非PVP，且不过成熟 | v0.3继续保留，并新增LP层级避免不同阶段候选混在一起 |
| PVP过滤 | Volume/LP > 8x 降级，>20x 排除主榜 | v0.3增加PVP明细表，风险不再黑箱隐藏 |
| 多池处理 | symbol bridge合并，以最大LP池为代表 | v0.3保留，并继续标注多池冲突 |
| 合约地址 | v0.2未在主表强制展示 | v0.3强制展示合约地址；缺失时标注不可用 |
| Smart Money | AVE周缓存/本地钱包评分/代理指标分层 | v0.5已支持AVE周缓存接口框架与本地持久保存；缓存为空/过期时仍为低置信，命中后也要看链上行为 |

### B. 本轮逻辑总结表
| 逻辑项 | 本轮结果 | 判断 |
|---|---|---|
| 主观察候选 | 5 个 | 主榜继续稀缺，但必须结合合约地址进入链上确认 |
| PVP风险池 | 8 个 | v0.3已单独展示明细，便于判断噪声来源 |
| 成熟池观察 | 2 个 | 成熟资产不占早期Alpha主榜 |
| 合约地址覆盖 | 可用 25，缺失 0 | 地址缺失会阻断BSC RPC/Helius精查，需要优先补齐 |
| LP层级 | Micro 9 / Early 9 / Liquid 6 / Mature 1 | 下一步可以按层级分别设置进攻规则 |
| S0对比 | 尚未做精确历史回放 | 后续用GeckoTerminal OHLCV / 链上数据补齐 |
| 链上确认 | v0.5执行地址/账户预检 + BSC Transfer级钱包行为样本 | 可以初步看到活跃钱包/缓存命中，但仍不能替代完整Swap留存判断 |
| Smart Money | AVE周缓存 + 代理指标 | 无具体钱包映射前，不允许标记真实吸筹 |

### C. 本轮优化调整表
| 调整项 | 触发原因 | 对下轮筛选影响 |
|---|---|---|
| chain_verify_pipeline | 观察池候选需要链上Swap、钱包留存和大额买卖确认；v0.4.1已生成确认标记并强制落地chain_verify_latest.json | 下轮报告继续输出链上确认/紧急精查表，为接BSC RPC/Helius做准备 |
| emergency_precision_check_policy | 本轮出现满足LP、低波动、买盘占优、非多池冲突的高优先候选 | 下轮这类候选优先进入链上精查或AVE单币紧急刷新建议 |
| early_alpha_range_filter | 检测到成熟池候选，不能让大池成熟资产占用早期Alpha主榜 | 成熟大池进入成熟池观察，不作为底部MEME扫货主观察 |
| multi_pool_conflict_policy | 本轮存在多池数据冲突，不能用单池数据给高置信判断 | 多池价格/LP冲突的币降置信度，不直接升级主观察 |
| symbol_bridge_merge_policy | 本轮存在symbol桥接合并，说明重复输出问题正在被修正 | 减少同一Token在主观察/次观察中重复出现 |

### D. 挖掘策略调优表
| 项目 | 本轮判断 |
|---|---|
| 当前挖掘策略是否有效 | 部分有效：免费源可发现候选，v0.5能展示合约地址、PVP明细、成熟池明细、链上地址预检、AVE缓存状态和钱包行为样本 |
| 主要问题 | AVE接口已做可配置接入框架，BSC已做Transfer行为样本；仍缺完整Swap路径、钱包买后留存、Router/CEX出货和S0精确回放 |
| 假阳性风险 | 已降低，但代理指标仍可能误判买盘质量 |
| 漏筛风险 | 存在，DEXScreener/GeckoTerminal无法覆盖所有新池细节 |
| 候选来源调整 | 暂不新增高频外部源，下一步把v0.5 Transfer样本升级为完整Swap解析、钱包留存和Router/CEX路径 |
| 阈值调整 | 暂不改数值；先按Micro/Early/Liquid/Mature层级观察不同阶段表现 |
| 下轮挖掘方向 | 主观察必须有合约地址；优先对emergency_precision_check做完整Swap留存解析；AVE只周更保存Smart Wallet身份库，每小时只映射当前链上行为 |

## 第三部分：策略回写确认

| 项目 | 状态 |
|---|---|
| 是否已将本轮优化策略写回主定时策略 | 是 |
| 写回内容摘要 | 本轮确认结构性规则：合约地址强制展示、LP层级分离、PVP/成熟池明细、链上确认标记、早期Alpha过滤、多池冲突降置信 |
| 下轮是否生效 | 是 |
| 未写回原因 | - |

## 数据源状态
| 数据源 | 状态 |
|---|---|
| dexscreener_profiles | {'ok': True, 'count': 30, 'expanded': 30} |
| dexscreener_boosts | {'ok': True, 'count': 23, 'expanded': 23} |
| dexscreener_search | {'ok': True, 'count': 330} |
| geckoterminal_bsc_trending | {'ok': True, 'count': 20} |
| geckoterminal_solana_trending | {'ok': True, 'count': 20} |

## 数据限制
- This v0.4 scan uses free public sources plus lightweight chain address/account preflight when enabled.
- AVE Smart Money weekly cache structure is connected; real AVE API refresh is handled by the weekly workflow/cache file.
- S0 exact historical replay is not implemented yet; candidates are marked with current metrics only.
- Wallet-level buy/sell retention is not implemented yet; v0.4 only preflights token contract/account existence.
- v0.4 adds chain preflight status and Smart Wallet cache status on top of contract-address output, liquidity tiers, visible PVP/mature detail tables, and chain-verify flags.
- Contract addresses are extracted from DEXScreener baseToken or GeckoTerminal relationships when available; missing addresses are explicitly marked unavailable.