# 自我进化轮巡

**本轮时间 UTC：** 2026-12-15T05:59:40Z
**版本：** 0.5.0-ave-cache-wallet-behavior-prep
**S0 时间锚点：** 2026-06-16T16:15:17+09:00

## 一句话结论
本轮从 129 个合并Token中筛出 4 个主观察候选。v0.5已在v0.4.1基础上增加AVE周缓存真实接口接入框架、Smart Wallet持久保存、wallet_behavior_latest.json，以及BSC Transfer级钱包行为样本。注意：BSC当前是Transfer样本，不等同完整Swap解码。
合约地址可用 25 个，缺失 0 个；缺失地址的候选不能进入后续链上精查。

## 本轮扫描摘要
| 指标 | 数量 |
|---|---:|
| 原始池子记录 | 226 |
| 合并后Token | 129 |
| 输出候选 | 25 |
| 主观察 | 4 |
| 次观察 | 10 |
| PVP风险池 | 8 |
| 成熟池观察 | 3 |
| 低优先观察 | 0 |
| 多池Token | 6 |
| 多池冲突 | 5 |
| Symbol桥接合并 | 1 |
| 合约地址可用 | 25 |
| 合约地址缺失 | 0 |
| Micro层 | 9 |
| Early层 | 10 |
| Liquid层 | 5 |
| Mature层 | 1 |
| 需要链上确认 | 22 |
| 紧急精查候选 | 2 |

## v0.5 数据确认状态
| 项目 | 状态 |
|---|---|
| AVE Smart Wallet周缓存 | active，钱包数 3431，刷新时间 2026-12-14T11:45:47Z，是否过期 否 |
| 链上预检 | 本轮检查 12 个，验证通过 12 个，失败 0 个 |
| Helius状态 | 未配置，SOL使用公共RPC或跳过增强解析 |
| 当前精查层级 | 0.5.0-chain-preflight-plus-wallet-behavior：地址/账户预检 + v0.5钱包行为样本，完整Swap留存仍待下一版 |
| 钱包行为样本 | 本轮检查 4 个，BSC Transfer样本 1 个，SOL签名级 3 个，AVE钱包命中 0 个 |

## 第一部分：生成结果表格

### A. 上次记录结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 主观察 | Score 86; Tier Liquid; LP $1.78M; Vol24H $9.26M; 24H +5.15%; V/LP 5.20x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 主观察 | Score 83; Tier Liquid; LP $2.72M; Vol24H $1.19M; 24H +1.06%; V/LP 0.44x; 池数 1; 分项 L20/V14/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| BASED | BSC | [0x1d28...958e4d](https://bscscan.com/token/0x1d28d989f9e3ccb8b15d0cec601734514f958e4d) | 主观察 | Score 82; Tier Liquid; LP $791.2K; Vol24H $1.84M; 24H +1.74%; V/LP 2.33x; 池数 1; 分项 L17/V16/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| Punch | SOL | [NV2RYH...FSpump](https://solscan.io/token/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | 主观察 | Score 79; Tier Early; LP $299.3K; Vol24H $2.35M; 24H -8.78%; V/LP 7.86x; 池数 4; 分项 L14/V16/B17/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [FODF](https://dexscreener.com/solana/6xzqx2stdqardadtp5us2trrtm9ni7iqakeld53gkc2m) | SOL | [vnnsWd...Pwpump](https://solscan.io/token/vnnsWdp2otPCqYc5MoZuNopN2K5Z7djQhi8CiPwpump) | 主观察 | Score 78; Tier Early; LP $379.3K; Vol24H $175.0K; 24H +4.64%; V/LP 0.46x; 池数 1; 分项 L15/V9/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 次观察 | Score 76; Tier Liquid; LP $2.05M; Vol24H $90.4K; 24H -0.19%; V/LP 0.04x; 池数 1; 分项 L20/V7/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 次观察，不直接进攻 |
| [CLAUDIA](https://dexscreener.com/solana/fe7bpdycs74gqicuf14hwgumtopkv1d9mdyvx5btohfr) | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 次观察 | Score 76; Tier Early; LP $510.0K; Vol24H $382.3K; 24H +1.90%; V/LP 0.75x; 池数 1; 分项 L16/V11/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 次观察，不直接进攻 |
| RATS | BSC | [0x69c9...1f6666](https://bscscan.com/token/0x69c98386f337109d5e3afc734a8c07c4251f6666) | 次观察 | Score 75; Tier Early; LP $142.5K; Vol24H $435.9K; 24H +22.00%; V/LP 3.06x; 池数 1; 分项 L11/V11/B17/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| AgenC | SOL | [5yC9BM...Jdpump](https://solscan.io/token/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | 次观察 | Score 70; Tier Early; LP $189.8K; Vol24H $1.22M; 24H +58.14%; V/LP 6.42x; 池数 1; 分项 L12/V14/B8/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [mihao](https://dexscreener.com/solana/ho1asg6wgh1ffxdehrk2f4ggt1hoxo9s5jclmdqeyebz) | SOL | [4CxjZy...8spump](https://solscan.io/token/4CxjZyMNoF1p6eXHXHv1TWpS2X47CuUmLwtGe18spump) | 次观察 | Score 69; Tier Early; LP $212.2K; Vol24H $155.3K; 24H -8.47%; V/LP 0.73x; 池数 1; 分项 L12/V8/B17/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存过期，不作高置信依据 | ave_weekly_cache_stale_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |

### B. 本轮扫描结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 主观察 | Score 85; Tier Liquid; LP $2.63M; Vol24H $1.90M; 24H -2.56%; V/LP 0.72x; 池数 1; 分项 L20/V16/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| AgenC | SOL | [5yC9BM...Jdpump](https://solscan.io/token/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | 主观察 | Score 83; Tier Early; LP $186.1K; Vol24H $671.3K; 24H -0.95%; V/LP 3.61x; 池数 1; 分项 L12/V13/B22/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [FODF](https://dexscreener.com/solana/6xzqx2stdqardadtp5us2trrtm9ni7iqakeld53gkc2m) | SOL | [vnnsWd...Pwpump](https://solscan.io/token/vnnsWdp2otPCqYc5MoZuNopN2K5Z7djQhi8CiPwpump) | 主观察 | Score 78; Tier Early; LP $387.4K; Vol24H $174.3K; 24H +4.45%; V/LP 0.45x; 池数 1; 分项 L15/V9/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 主观察 | Score 76; Tier Liquid; LP $2.05M; Vol24H $115.4K; 24H -0.19%; V/LP 0.06x; 池数 1; 分项 L20/V7/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| [USFF](https://dexscreener.com/solana/3l7bgujgy9sqp8yz5dtruieeu1m2rkzptaaybrbvpfpp) | SOL | [VDgrBy...Ltpump](https://solscan.io/token/VDgrByRNo2iJRodGD9XQerUVBHZ5uXUTM6JZuLtpump) | 次观察 | Score 74; Tier Early; LP $328.9K; Vol24H $98.2K; 24H +15.07%; V/LP 0.30x; 池数 1; 分项 L14/V7/B17/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| LAB | BSC | [0x7ec4...25593a](https://bscscan.com/token/0x7ec43cf65f1663f820427c62a5780b8f2e25593a) | 次观察 | Score 74; Tier Early; LP $468.2K; Vol24H $1.50M; 24H -22.84%; V/LP 3.20x; 池数 1; 分项 L15/V15/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [FISTKING](https://dexscreener.com/bsc/0xcb37a7f70da9fc39252adf60a51363cd930312ea) | BSC | [0xeb0d...a79999](https://bscscan.com/token/0xeb0d17d1f21D22a68Bfd3f0Ed7FEB84442a79999) | 次观察 | Score 73; Tier Early; LP $198.6K; Vol24H $81.0K; 24H -4.63%; V/LP 0.41x; 池数 1; 分项 L12/V6/B22/Buy12/Risk-3 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [CLAUDIA](https://dexscreener.com/solana/fe7bpdycs74gqicuf14hwgumtopkv1d9mdyvx5btohfr) | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 次观察 | Score 72; Tier Early; LP $470.1K; Vol24H $679.9K; 24H -12.71%; V/LP 1.45x; 池数 1; 分项 L15/V13/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| RATS | BSC | [0x69c9...1f6666](https://bscscan.com/token/0x69c98386f337109d5e3afc734a8c07c4251f6666) | 次观察 | Score 72; Tier Early; LP $133.8K; Vol24H $200.7K; 24H -9.21%; V/LP 1.50x; 池数 1; 分项 L10/V9/B17/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [mihao](https://dexscreener.com/solana/ho1asg6wgh1ffxdehrk2f4ggt1hoxo9s5jclmdqeyebz) | SOL | [4CxjZy...8spump](https://solscan.io/token/4CxjZyMNoF1p6eXHXHv1TWpS2X47CuUmLwtGe18spump) | 次观察 | Score 71; Tier Early; LP $212.3K; Vol24H $263.7K; 24H +5.68%; V/LP 1.24x; 池数 1; 分项 L12/V10/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [ZOGE](https://dexscreener.com/solana/uqsejnkhstusxkz3a33g9zt5f3yfn4haug1ayzmkfye) | SOL | [61ZExs...Yuf4A4](https://solscan.io/token/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | 次观察 | Score 70; Tier Micro; LP $70.0K; Vol24H $104.5K; 24H +7.81%; V/LP 1.49x; 池数 1; 分项 L8/V7/B22/Buy12/Risk-3 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| ACT | SOL | [GJAFwW...Unpump](https://solscan.io/token/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | 次观察 | Score 68; Tier Liquid; LP $912.3K; Vol24H $1.64M; 24H -37.48%; V/LP 1.80x; 池数 1; 分项 L18/V15/B8/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [Punch](https://dexscreener.com/solana/a6khmifzn9am7vkbtvp4fzny9bco2jp63r9dphaw1vrq) | SOL | [NV2RYH...FSpump](https://solscan.io/token/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | 次观察 | Score 67; Tier Early; LP $260.6K; Vol24H $1.06M; 24H -31.36%; V/LP 4.08x; 池数 6; 分项 L13/V14/B8/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| POWER | BSC | [0x9dc4...ea1223](https://bscscan.com/token/0x9dc44ae5be187eca9e2a67e33f27a4c91cea1223) | 次观察 | Score 64; Tier Early; LP $513.9K; Vol24H $6.46M; 24H -0.53%; V/LP 12.56x; 池数 1; 分项 L16/V17/B22/Buy3/Risk-18 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [BEIGHTS](https://dexscreener.com/solana/6g2xfqrfhwj8rxrg6vdhuey6vszzrypulelzzfdc2cha) | SOL | [8RinAU...kypump](https://solscan.io/token/8RinAUyF2GWjXWKn825STramYj5PN1ZJArJRLtkypump) | PVP风险池 | Score 29; Tier Micro; LP $68.4K; Vol24H $1.48M; 24H +1780.00%; V/LP 21.57x; 池数 1; 分项 L8/V15/B0/Buy12/Risk-30 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |

### C. PVP风险池明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| [BEIGHTS](https://dexscreener.com/solana/6g2xfqrfhwj8rxrg6vdhuey6vszzrypulelzzfdc2cha) | SOL | [8RinAU...kypump](https://solscan.io/token/8RinAUyF2GWjXWKn825STramYj5PN1ZJArJRLtkypump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；Volume/LP极端偏高 | Score 29; Tier Micro; LP $68.4K; Vol24H $1.48M; 24H +1780.00%; V/LP 21.57x; 池数 1; 分项 L8/V15/B0/Buy12/Risk-30 | 只记录热度，不进入主榜 |
| [WEIGHTS](https://dexscreener.com/solana/54nzyrgco2qrcmkxevmdenwprtpgftl1bn8xn532tcws) | SOL | [9vv3fT...j6pump](https://solscan.io/token/9vv3fTog9tHyUV14QyxoRf1zT8WaerH7pLfCbYj6pump) | 24H未过热但已明显波动；买卖略偏买入；LP未达主观察门槛；24H成交合格；LP偏薄；Volume/LP极端偏高 | Score 20; Tier Micro; LP $28.7K; Vol24H $1.99M; 24H -51.44%; V/LP 69.44x; 池数 2; 分项 L4/V16/B8/Buy8/Risk-40 | 只记录热度，不进入主榜 |
| [BI](https://dexscreener.com/solana/chhqjakpgkg8qqe4grxrfqwc2jzu7kjh11grgau4wyn6) | SOL | [DTpb42...w6pump](https://solscan.io/token/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 16; Tier Micro; LP $41.1K; Vol24H $987.6K; 24H +141.00%; V/LP 24.03x; 池数 3; 分项 L6/V14/B0/Buy12/Risk-40 | 只记录热度，不进入主榜 |
| [TWENIGHT](https://dexscreener.com/solana/euc2qraj8pkqn1hobgrbkqfpznlq9ohujjveww1wrudp) | SOL | [3vWQUN...UMpump](https://solscan.io/token/3vWQUNi1pgS4Dgx6yhXhmdSNUGRNc63T6yguj5UMpump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 13; Tier Micro; LP $20.6K; Vol24H $1.26M; 24H +304.00%; V/LP 61.06x; 池数 5; 分项 L3/V14/B0/Buy12/Risk-40 | 只记录热度，不进入主榜 |
| [HAMX](https://dexscreener.com/solana/h9kmtgwj8h9dj4sxwfvhybhmwc9szmunrvurglukaphs) | SOL | [Qs37PW...U6pump](https://solscan.io/token/Qs37PWxDELar6hguZk5yo7Tp1rmaPUrxbZ9b2U6pump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 12; Tier Micro; LP $23.9K; Vol24H $2.98M; 24H +331.00%; V/LP 124.29x; 池数 1; 分项 L3/V17/B0/Buy8/Risk-40 | 只记录热度，不进入主榜 |
| [BDOG](https://dexscreener.com/solana/37s7buoxfucbkxhbuvakmqshbefwr89prkguytrrnb1b) | SOL | [Ft6GmR...7QETCH](https://solscan.io/token/Ft6GmRyPbmxEY5hmsGzXdrm4iB2AQXTmEMDoDD7QETCH) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高；非主流报价池 | Score 9; Tier Micro; LP $35.9K; Vol24H $1.31M; 24H +234.00%; V/LP 36.44x; 池数 1; 分项 L5/V15/B0/Buy8/Risk-43 | 只记录热度，不进入主榜 |
| [BASILISK](https://dexscreener.com/solana/ebyamo9t74pp7wpbei1kdybq3veac8gkngfgaex1yfg9) | SOL | [9dx8ga...D8pump](https://solscan.io/token/9dx8gaSoreRFRWrpsPhgVd2GzpTdMyGco898fsD8pump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；Volume/LP偏高；年轻币短期暴拉 | Score 9; Tier Micro; LP $68.0K; Vol24H $630.7K; 24H +640.00%; V/LP 9.27x; 池数 2; 分项 L8/V12/B0/Buy8/Risk-43 | 只记录热度，不进入主榜 |
| [2HEARTS](https://dexscreener.com/solana/gaullfnn2ptvqpqogvwchc95mcrhq974knpxgkhffpmm) | SOL | [6Hwpem...UVpump](https://solscan.io/token/6HwpemtFrhdLXzrPtFLY9w4FkjbQCTvrkv4gDpUVpump) | 买入笔数占优；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高；年轻币短期暴拉 | Score 0; Tier Micro; LP $36.8K; Vol24H $860.7K; 24H +339.00%; V/LP 23.36x; 池数 3; 分项 L5/V13/B0/Buy12/Risk-65 | 只记录热度，不进入主榜 |

### D. 成熟池观察明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| SKYAI | BSC | [0x92aa...3ffb10](https://bscscan.com/token/0x92aa03137385f18539301349dcfc9ebc923ffb10) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；LP超过早期Alpha主榜上限 | Score 74; Tier Mature; LP $5.14M; Vol24H $8.16M; 24H +7.67%; V/LP 1.59x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| TRUMP | SOL | [6p6xgH...jfGiPN](https://solscan.io/token/6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；FDV超过早期Alpha主榜上限；市值超过早期Alpha主榜上限；成熟大市值 | Score 74; Tier Liquid; LP $3.07M; Vol24H $2.62M; 24H -5.12%; V/LP 0.85x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 24H波动可控；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；市值超过早期Alpha主榜上限 | Score 69; Tier Liquid; LP $1.83M; Vol24H $9.95M; 24H +9.87%; V/LP 5.45x; 池数 1; 分项 L20/V17/B17/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |

### E. 链上确认/紧急精查表
| Token | 链 | 合约地址 | 是否需要链上确认 | 紧急精查 | 预检状态 | 原因 |
|---|---|---|---|---|---|---|
| AgenC | SOL | [5yC9BM...Jdpump](https://solscan.io/token/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| [FODF](https://dexscreener.com/solana/6xzqx2stdqardadtp5us2trrtm9ni7iqakeld53gkc2m) | SOL | [vnnsWd...Pwpump](https://solscan.io/token/vnnsWdp2otPCqYc5MoZuNopN2K5Z7djQhi8CiPwpump) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [USFF](https://dexscreener.com/solana/3l7bgujgy9sqp8yz5dtruieeu1m2rkzptaaybrbvpfpp) | SOL | [VDgrBy...Ltpump](https://solscan.io/token/VDgrByRNo2iJRodGD9XQerUVBHZ5uXUTM6JZuLtpump) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| LAB | BSC | [0x7ec4...25593a](https://bscscan.com/token/0x7ec43cf65f1663f820427c62a5780b8f2e25593a) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [FISTKING](https://dexscreener.com/bsc/0xcb37a7f70da9fc39252adf60a51363cd930312ea) | BSC | [0xeb0d...a79999](https://bscscan.com/token/0xeb0d17d1f21D22a68Bfd3f0Ed7FEB84442a79999) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [CLAUDIA](https://dexscreener.com/solana/fe7bpdycs74gqicuf14hwgumtopkv1d9mdyvx5btohfr) | SOL | [2j5SaS...hnW2ZM](https://solscan.io/token/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| RATS | BSC | [0x69c9...1f6666](https://bscscan.com/token/0x69c98386f337109d5e3afc734a8c07c4251f6666) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [mihao](https://dexscreener.com/solana/ho1asg6wgh1ffxdehrk2f4ggt1hoxo9s5jclmdqeyebz) | SOL | [4CxjZy...8spump](https://solscan.io/token/4CxjZyMNoF1p6eXHXHv1TWpS2X47CuUmLwtGe18spump) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |

### F. 钱包行为 / AVE命中样本表
| Token | 链 | 合约地址 | 行为状态 | 行为层级 | AVE命中 | 判断 |
|---|---|---|---|---|---:|---|
| AgenC | SOL | [5yC9BM...Jdpump](https://solscan.io/token/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| [FODF](https://dexscreener.com/solana/6xzqx2stdqardadtp5us2trrtm9ni7iqakeld53gkc2m) | SOL | [vnnsWd...Pwpump](https://solscan.io/token/vnnsWdp2otPCqYc5MoZuNopN2K5Z7djQhi8CiPwpump) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| [PUMP](https://dexscreener.com/solana/7q2dqbjtxxp4dqmhec2nsgxwsytq8jaxdygswmag3pfp) | SOL | [9593dF...ysD6A1](https://solscan.io/token/9593dFjsLKKRAaz4LX1eK2DDEgrzfu3idb6yvMysD6A1) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |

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
| 主观察候选 | 4 个 | 主榜继续稀缺，但必须结合合约地址进入链上确认 |
| PVP风险池 | 8 个 | v0.3已单独展示明细，便于判断噪声来源 |
| 成熟池观察 | 3 个 | 成熟资产不占早期Alpha主榜 |
| 合约地址覆盖 | 可用 25，缺失 0 | 地址缺失会阻断BSC RPC/Helius精查，需要优先补齐 |
| LP层级 | Micro 9 / Early 10 / Liquid 5 / Mature 1 | 下一步可以按层级分别设置进攻规则 |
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
| dexscreener_boosts | {'ok': True, 'count': 18, 'expanded': 18} |
| dexscreener_search | {'ok': True, 'count': 331} |
| geckoterminal_bsc_trending | {'ok': True, 'count': 20} |
| geckoterminal_solana_trending | {'ok': True, 'count': 20} |

## 数据限制
- This v0.4 scan uses free public sources plus lightweight chain address/account preflight when enabled.
- AVE Smart Money weekly cache structure is connected; real AVE API refresh is handled by the weekly workflow/cache file.
- S0 exact historical replay is not implemented yet; candidates are marked with current metrics only.
- Wallet-level buy/sell retention is not implemented yet; v0.4 only preflights token contract/account existence.
- v0.4 adds chain preflight status and Smart Wallet cache status on top of contract-address output, liquidity tiers, visible PVP/mature detail tables, and chain-verify flags.
- Contract addresses are extracted from DEXScreener baseToken or GeckoTerminal relationships when available; missing addresses are explicitly marked unavailable.