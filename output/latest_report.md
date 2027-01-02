# 自我进化轮巡

**本轮时间 UTC：** 2027-01-02T11:54:29Z
**版本：** 0.5.0-ave-cache-wallet-behavior-prep
**S0 时间锚点：** 2026-06-16T16:15:17+09:00

## 一句话结论
本轮从 149 个合并Token中筛出 5 个主观察候选。v0.5已在v0.4.1基础上增加AVE周缓存真实接口接入框架、Smart Wallet持久保存、wallet_behavior_latest.json，以及BSC Transfer级钱包行为样本。注意：BSC当前是Transfer样本，不等同完整Swap解码。
合约地址可用 25 个，缺失 0 个；缺失地址的候选不能进入后续链上精查。

## 本轮扫描摘要
| 指标 | 数量 |
|---|---:|
| 原始池子记录 | 319 |
| 合并后Token | 149 |
| 输出候选 | 25 |
| 主观察 | 5 |
| 次观察 | 3 |
| PVP风险池 | 8 |
| 成熟池观察 | 6 |
| 低优先观察 | 3 |
| 多池Token | 7 |
| 多池冲突 | 1 |
| Symbol桥接合并 | 1 |
| 合约地址可用 | 25 |
| 合约地址缺失 | 0 |
| Micro层 | 9 |
| Early层 | 5 |
| Liquid层 | 8 |
| Mature层 | 3 |
| 需要链上确认 | 17 |
| 紧急精查候选 | 5 |

## v0.5 数据确认状态
| 项目 | 状态 |
|---|---|
| AVE Smart Wallet周缓存 | active，钱包数 3742，刷新时间 2026-12-28T04:01:35Z，是否过期 否 |
| 链上预检 | 本轮检查 12 个，验证通过 12 个，失败 0 个 |
| Helius状态 | 未配置，SOL使用公共RPC或跳过增强解析 |
| 当前精查层级 | 0.5.0-chain-preflight-plus-wallet-behavior：地址/账户预检 + v0.5钱包行为样本，完整Swap留存仍待下一版 |
| 钱包行为样本 | 本轮检查 6 个，BSC Transfer样本 5 个，SOL签名级 1 个，AVE钱包命中 0 个 |

## 第一部分：生成结果表格

### A. 上次记录结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| [TROLL](https://dexscreener.com/solana/4w2cysotx6czaugmmwg13hdpy4qemg2czekyeqyk9ama) | SOL | [5UUH9R...TBhgH2](https://solscan.io/token/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | 主观察 | Score 90; Tier Liquid; LP $1.87M; Vol24H $560.2K; 24H -6.09%; V/LP 0.30x; 池数 2; 分项 L20/V12/B22/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| SKYAI | BSC | [0x92aa...3ffb10](https://bscscan.com/token/0x92aa03137385f18539301349dcfc9ebc923ffb10) | 主观察 | Score 86; Tier Liquid; LP $3.43M; Vol24H $6.36M; 24H +18.07%; V/LP 1.85x; 池数 1; 分项 L20/V17/B17/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 主观察 | Score 85; Tier Liquid; LP $1.31M; Vol24H $6.46M; 24H +1.76%; V/LP 4.92x; 池数 1; 分项 L19/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 主观察 | Score 85; Tier Liquid; LP $2.76M; Vol24H $1.81M; 24H -2.25%; V/LP 0.66x; 池数 1; 分项 L20/V16/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| WKC | BSC | [0x6ec9...128edb](https://bscscan.com/token/0x6ec90334d89dbdc89e08a133271be3d104128edb) | 主观察 | Score 82; Tier Liquid; LP $941.4K; Vol24H $337.7K; 24H +2.20%; V/LP 0.36x; 池数 1; 分项 L18/V10/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| BANK | BSC | [0x3aee...ebf2bf](https://bscscan.com/token/0x3aee7602b612de36088f3ffed8c8f10e86ebf2bf) | 次观察 | Score 76; Tier Early; LP $321.2K; Vol24H $878.1K; 24H -3.24%; V/LP 2.73x; 池数 1; 分项 L14/V13/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | 次观察 | Score 75; Tier Early; LP $621.9K; Vol24H $1.53M; 24H -14.00%; V/LP 2.47x; 池数 1; 分项 L16/V15/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [three](https://dexscreener.com/solana/5byl7mzolabynwmpzkpkjf4mgkz7febzranos19pre2z) | SOL | [FeMbDo...VJpump](https://solscan.io/token/FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump) | 次观察 | Score 71; Tier Early; LP $164.8K; Vol24H $99.1K; 24H -15.50%; V/LP 0.60x; 池数 1; 分项 L11/V7/B17/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [ZOGE](https://dexscreener.com/solana/uqsejnkhstusxkz3a33g9zt5f3yfn4haug1ayzmkfye) | SOL | [61ZExs...Yuf4A4](https://solscan.io/token/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | 次观察 | Score 69; Tier Early; LP $101.6K; Vol24H $63.2K; 24H -4.94%; V/LP 0.62x; 池数 2; 分项 L9/V5/B22/Buy12/Risk-3 | 钱包级数据不可用；当前仅代理指标；多池数据存在冲突，降置信度；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [VIN](https://dexscreener.com/bsc/0xde52cff316d8a70256bee647073312c1aa7ee2cf) | BSC | [0x85E4...06a988](https://bscscan.com/token/0x85E43bF8faAF04ceDdcD03d6C07438b72606a988) | 次观察 | Score 67; Tier Liquid; LP $1.45M; Vol24H $11.2K; 24H -1.59%; V/LP 0.01x; 池数 1; 分项 L20/V0/B22/Buy12/Risk-11 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |

### B. 本轮扫描结果表
| Token | 链 | 合约地址 | 状态 | 核心指标 | 聪明钱包判断 | Smart Money数据来源 | 操作结论 |
|---|---|---|---|---|---|---|---|
| TROLL | SOL | [5UUH9R...TBhgH2](https://solscan.io/token/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | 主观察 | Score 90; Tier Liquid; LP $1.86M; Vol24H $631.1K; 24H -7.85%; V/LP 0.34x; 池数 2; 分项 L20/V12/B22/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| SKYAI | BSC | [0x92aa...3ffb10](https://bscscan.com/token/0x92aa03137385f18539301349dcfc9ebc923ffb10) | 主观察 | Score 86; Tier Liquid; LP $3.29M; Vol24H $7.83M; 24H +10.80%; V/LP 2.38x; 池数 1; 分项 L20/V17/B17/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 主观察 | Score 85; Tier Liquid; LP $1.32M; Vol24H $10.42M; 24H +6.95%; V/LP 7.89x; 池数 1; 分项 L19/V17/B22/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| WKC | BSC | [0x6ec9...128edb](https://bscscan.com/token/0x6ec90334d89dbdc89e08a133271be3d104128edb) | 主观察 | Score 83; Tier Liquid; LP $910.9K; Vol24H $422.3K; 24H -4.64%; V/LP 0.46x; 池数 1; 分项 L18/V11/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 主观察 | Score 79; Tier Liquid; LP $2.70M; Vol24H $1.78M; 24H -8.78%; V/LP 0.66x; 池数 1; 分项 L20/V15/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 保留主观察，等待链上钱包留存确认；不因代理指标直接买入 |
| CREPE | BSC | [0xeb2b...8d931d](https://bscscan.com/token/0xeb2b7d5691878627eff20492ca7c9a71228d931d) | 次观察 | Score 77; Tier Early; LP $454.7K; Vol24H $124.2K; 24H +5.21%; V/LP 0.27x; 池数 1; 分项 L15/V8/B22/Buy8/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 | ave_weekly_cache_available_plus_chain_behavior | 次观察，不直接进攻 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | 次观察 | Score 75; Tier Early; LP $620.3K; Vol24H $1.40M; 24H -8.26%; V/LP 2.25x; 池数 1; 分项 L16/V15/B17/Buy3/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| [GOF](https://dexscreener.com/solana/bsn4en1pm2dpbdeq8vif7kuqnay3jll2zj1ir4tgzq1) | SOL | [2tppDe...Zapump](https://solscan.io/token/2tppDeAK3hDK9Bgo9MCV15YDBzp1DdtEKRpKW3Zapump) | 次观察 | Score 66; Tier Early; LP $264.1K; Vol24H $173.8K; 24H +27.08%; V/LP 0.66x; 池数 1; 分项 L13/V9/B8/Buy12/Risk-0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 次观察，等成交/LP结构继续改善 |
| SIR | SOL | [9D1vMK...HUpump](https://solscan.io/token/9D1vMKCHxfQBju7bqTCMuYQTetGdkRZT4NZ3buHUpump) | PVP风险池 | Score 38; Tier Micro; LP $76.9K; Vol24H $2.40M; 24H +17.04%; V/LP 31.18x; 池数 2; 分项 L8/V16/B17/Buy3/Risk-30 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| [DIABLO](https://dexscreener.com/solana/6j5kchnakilm8b7zqe8hz71io2jg3xtzfc7zp3yurxym) | SOL | [A6oPdS...L2pump](https://solscan.io/token/A6oPdSiPfooesLHUaf6q5dc6Zssri7nFoGhNrYL2pump) | PVP风险池 | Score 23; Tier Micro; LP $54.4K; Vol24H $2.54M; 24H +623.00%; V/LP 46.69x; 池数 1; 分项 L7/V17/B0/Buy8/Risk-33 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| [CREATE](https://dexscreener.com/solana/2tazknl58y3oanjkjuequhps8x4gdayb2efejcqkdwsu) | SOL | [8sxXWB...Zopump](https://solscan.io/token/8sxXWBdybdDgbT34Pea2Rj2L6vtvJUPkNEdgdNZopump) | PVP风险池 | Score 21; Tier Micro; LP $58.3K; Vol24H $1.34M; 24H +685.00%; V/LP 23.04x; 池数 1; 分项 L7/V15/B0/Buy8/Risk-33 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| [Opium](https://dexscreener.com/solana/eyksrsluyrbaxgduooxsjvvcy1t1am24wa3cicq5kve) | SOL | [AfAVzw...Ctpump](https://solscan.io/token/AfAVzwz1m1wieeXu3w74AzqQvgisWN5WBPEkNTCtpump) | PVP风险池 | Score 13; Tier Micro; LP $23.1K; Vol24H $1.62M; 24H -37.21%; V/LP 69.99x; 池数 1; 分项 L3/V15/B8/Buy3/Risk-40 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| LM | SOL | [H85jjT...eMpump](https://solscan.io/token/H85jjTT6ixYy6vNB4N53Zz4tgdhvqgNLqoMk7zeMpump) | PVP风险池 | Score 8; Tier Micro; LP $24.1K; Vol24H $5.03M; 24H +340.69%; V/LP 208.90x; 池数 8; 分项 L4/V17/B0/Buy3/Risk-40 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| [LiveWar](https://dexscreener.com/solana/8lpkfaguprxsu4jnnzn7hzsjmefhbgug9dje9sn4tuf9) | SOL | [4q8Vxw...d2pump](https://solscan.io/token/4q8Vxw6gJvGbH7wuGsYVppEiCPfJ6KKvBhD2Vvd2pump) | PVP风险池 | Score 8; Tier Micro; LP $39.1K; Vol24H $2.42M; 24H +1069.00%; V/LP 61.74x; 池数 1; 分项 L5/V16/B0/Buy3/Risk-40 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |
| MARGARET | SOL | [2Qdssq...dWpump](https://solscan.io/token/2QdssqtHorHBGmAwa65TjJ6k8K5ub6omZAYNnfdWpump) | PVP风险池 | Score 8; Tier Micro; LP $12.2K; Vol24H $1.35M; 24H -65.64%; V/LP 111.11x; 池数 1; 分项 L1/V15/B8/Buy0/Risk-40 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射 | ave_weekly_cache_available_plus_chain_behavior | 只记录热度，不进入主榜 |

### C. PVP风险池明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| SIR | SOL | [9D1vMK...HUpump](https://solscan.io/token/9D1vMKCHxfQBju7bqTCMuYQTetGdkRZT4NZ3buHUpump) | 24H波动可控；买卖基本均衡；LP未达主观察门槛；24H成交合格；Volume/LP极端偏高 | Score 38; Tier Micro; LP $76.9K; Vol24H $2.40M; 24H +17.04%; V/LP 31.18x; 池数 2; 分项 L8/V16/B17/Buy3/Risk-30 | 只记录热度，不进入主榜 |
| [DIABLO](https://dexscreener.com/solana/6j5kchnakilm8b7zqe8hz71io2jg3xtzfc7zp3yurxym) | SOL | [A6oPdS...L2pump](https://solscan.io/token/A6oPdSiPfooesLHUaf6q5dc6Zssri7nFoGhNrYL2pump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；Volume/LP极端偏高；非主流报价池 | Score 23; Tier Micro; LP $54.4K; Vol24H $2.54M; 24H +623.00%; V/LP 46.69x; 池数 1; 分项 L7/V17/B0/Buy8/Risk-33 | 只记录热度，不进入主榜 |
| [CREATE](https://dexscreener.com/solana/2tazknl58y3oanjkjuequhps8x4gdayb2efejcqkdwsu) | SOL | [8sxXWB...Zopump](https://solscan.io/token/8sxXWBdybdDgbT34Pea2Rj2L6vtvJUPkNEdgdNZopump) | 买卖略偏买入；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；Volume/LP极端偏高；非主流报价池 | Score 21; Tier Micro; LP $58.3K; Vol24H $1.34M; 24H +685.00%; V/LP 23.04x; 池数 1; 分项 L7/V15/B0/Buy8/Risk-33 | 只记录热度，不进入主榜 |
| [Opium](https://dexscreener.com/solana/eyksrsluyrbaxgduooxsjvvcy1t1am24wa3cicq5kve) | SOL | [AfAVzw...Ctpump](https://solscan.io/token/AfAVzwz1m1wieeXu3w74AzqQvgisWN5WBPEkNTCtpump) | 24H未过热但已明显波动；买卖基本均衡；LP未达主观察门槛；24H成交合格；LP偏薄；Volume/LP极端偏高 | Score 13; Tier Micro; LP $23.1K; Vol24H $1.62M; 24H -37.21%; V/LP 69.99x; 池数 1; 分项 L3/V15/B8/Buy3/Risk-40 | 只记录热度，不进入主榜 |
| LM | SOL | [H85jjT...eMpump](https://solscan.io/token/H85jjTT6ixYy6vNB4N53Zz4tgdhvqgNLqoMk7zeMpump) | 买卖基本均衡；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 8; Tier Micro; LP $24.1K; Vol24H $5.03M; 24H +340.69%; V/LP 208.90x; 池数 8; 分项 L4/V17/B0/Buy3/Risk-40 | 只记录热度，不进入主榜 |
| [LiveWar](https://dexscreener.com/solana/8lpkfaguprxsu4jnnzn7hzsjmefhbgug9dje9sn4tuf9) | SOL | [4q8Vxw...d2pump](https://solscan.io/token/4q8Vxw6gJvGbH7wuGsYVppEiCPfJ6KKvBhD2Vvd2pump) | 买卖基本均衡；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 8; Tier Micro; LP $39.1K; Vol24H $2.42M; 24H +1069.00%; V/LP 61.74x; 池数 1; 分项 L5/V16/B0/Buy3/Risk-40 | 只记录热度，不进入主榜 |
| MARGARET | SOL | [2Qdssq...dWpump](https://solscan.io/token/2QdssqtHorHBGmAwa65TjJ6k8K5ub6omZAYNnfdWpump) | 24H未过热但已明显波动；LP未达主观察门槛；24H成交合格；卖出笔数占优；LP偏薄；Volume/LP极端偏高 | Score 8; Tier Micro; LP $12.2K; Vol24H $1.35M; 24H -65.64%; V/LP 111.11x; 池数 1; 分项 L1/V15/B8/Buy0/Risk-40 | 只记录热度，不进入主榜 |
| [Willow](https://dexscreener.com/solana/go5xrxpy2jsgqhw4herv55nktigpdqsjtbuguomyainp) | SOL | [8WnK5p...Mbpump](https://solscan.io/token/8WnK5psDf7sXY1fCWB6LyLH5pkZfGfTqw2ChkpMbpump) | 买卖基本均衡；LP未达主观察门槛；24H成交合格；24H涨跌幅过热；LP偏薄；Volume/LP极端偏高 | Score 7; Tier Micro; LP $36.8K; Vol24H $1.38M; 24H +1109.00%; V/LP 37.39x; 池数 1; 分项 L5/V15/B0/Buy3/Risk-40 | 只记录热度，不进入主榜 |

### D. 成熟池观察明细表
| Token | 链 | 合约地址 | 触发原因 | 核心指标 | 处理 |
|---|---|---|---|---|---|
| [RAY](https://dexscreener.com/solana/2axxcn6on9bbt5owwmth53c7qhuxvhleu718kqt8rvy2) | SOL | [4k3Dyj...QrkX6R](https://solscan.io/token/4k3Dyjzvzp8eMZWUXbBCjEvwSkkk59S5iCNLY3QrkX6R) | 24H接近横盘；买入笔数占优；LP达主观察门槛；24H成交合格；Volume/LP未失真；FDV超过早期Alpha主榜上限；市值超过早期Alpha主榜上限；成熟大市值 | Score 77; Tier Liquid; LP $1.15M; Vol24H $513.2K; 24H -5.23%; V/LP 0.45x; 池数 2; 分项 L19/V12/B22/Buy12/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| ARK | BSC | [0xcae1...618b9d](https://bscscan.com/token/0xcae117ca6bc8a341d2e7207f30e180f0e5618b9d) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；LP超过早期Alpha主榜上限；FDV超过早期Alpha主榜上限；成熟大池；成熟大市值 | Score 74; Tier Mature; LP $58.74M; Vol24H $7.43M; 24H +0.46%; V/LP 0.13x; 池数 1; 分项 L20/V17/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| [PUMP](https://dexscreener.com/solana/d4bq9ye4k36h89lxln4scybce8xy57pj8gbmkfeak6g4) | SOL | [Ba7tXK...His5re](https://solscan.io/token/Ba7tXKveHc2HmC6U5iAF1kkefaxDU5YZnvm52NHis5re) | 24H接近横盘；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；LP超过早期Alpha主榜上限；成熟大池 | Score 71; Tier Mature; LP $34.16M; Vol24H $1.18M; 24H +0.00%; V/LP 0.03x; 池数 2; 分项 L20/V14/B22/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| BTW | BSC | [0x4440...35acaa](https://bscscan.com/token/0x444045b0ee1ee319a660a5e3d604ca0ffa35acaa) | 24H波动可控；买卖基本均衡；LP达主观察门槛；24H成交合格；Volume/LP未失真；FDV超过早期Alpha主榜上限；市值超过早期Alpha主榜上限；成熟大市值 | Score 69; Tier Liquid; LP $1.68M; Vol24H $7.43M; 24H -14.20%; V/LP 4.43x; 池数 1; 分项 L20/V17/B17/Buy3/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| [BOME](https://dexscreener.com/solana/dsuvc5qf5ljhhv5e2td184ixotsncnwj7i4jja4xsrmt) | SOL | [ukHH6c...Z74J82](https://solscan.io/token/ukHH6c7mMyiWCf1b9pnWe25TSpkDDt3H5pQZgZ74J82) | 24H接近横盘；LP达主观察门槛；24H成交合格；Volume/LP未失真；卖出笔数占优；LP超过早期Alpha主榜上限 | Score 65; Tier Mature; LP $8.06M; Vol24H $358.7K; 24H -6.22%; V/LP 0.04x; 池数 3; 分项 L20/V11/B22/Buy0/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |
| [MET](https://dexscreener.com/solana/gyqytuxsix3gapucklmy4jerr3matyauqqhd32d45g5y) | SOL | [METvsv...n6mWQL](https://solscan.io/token/METvsvVRapdj9cFLzq4Tr43xK4tAjQfwX76z3n6mWQL) | 24H接近横盘；买卖略偏买入；LP达主观察门槛；24H成交合格；Volume/LP未失真；FDV超过早期Alpha主榜上限；市值超过早期Alpha主榜上限；成熟大市值 | Score 61; Tier Early; LP $144.8K; Vol24H $159.8K; 24H -7.39%; V/LP 1.10x; 池数 1; 分项 L11/V8/B22/Buy8/Risk-12 | 成熟池观察，不占用早期Alpha主榜 |

### E. 链上确认/紧急精查表
| Token | 链 | 合约地址 | 是否需要链上确认 | 紧急精查 | 预检状态 | 原因 |
|---|---|---|---|---|---|---|
| TROLL | SOL | [5UUH9R...TBhgH2](https://solscan.io/token/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| SKYAI | BSC | [0x92aa...3ffb10](https://bscscan.com/token/0x92aa03137385f18539301349dcfc9ebc923ffb10) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| WKC | BSC | [0x6ec9...128edb](https://bscscan.com/token/0x6ec90334d89dbdc89e08a133271be3d104128edb) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| CREPE | BSC | [0xeb2b...8d931d](https://bscscan.com/token/0xeb2b7d5691878627eff20492ca7c9a71228d931d) | 是 | 是 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认；满足紧急精查候选：LP合格、低波动、买盘占优、非多池冲突 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| RIVER | BSC | [0xda7a...4252b3](https://bscscan.com/token/0xda7ad9dea9397cffddae2f8a052b82f1484252b3) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| [PUMP](https://dexscreener.com/solana/d4bq9ye4k36h89lxln4scybce8xy57pj8gbmkfeak6g4) | SOL | [Ba7tXK...His5re](https://solscan.io/token/Ba7tXKveHc2HmC6U5iAF1kkefaxDU5YZnvm52NHis5re) | 是 | 否 | verified / address_preflight_v0.4 | 多池数据冲突，需链上/聚合源复核 |
| [GOF](https://dexscreener.com/solana/bsn4en1pm2dpbdeq8vif7kuqnay3jll2zj1ir4tgzq1) | SOL | [2tppDe...Zapump](https://solscan.io/token/2tppDeAK3hDK9Bgo9MCV15YDBzp1DdtEKRpKW3Zapump) | 是 | 否 | verified / address_preflight_v0.4 | 观察池候选需要链上Swap/钱包留存确认 |
| SIR | SOL | [9D1vMK...HUpump](https://solscan.io/token/9D1vMKCHxfQBju7bqTCMuYQTetGdkRZT4NZ3buHUpump) | 是 | 否 | verified / address_preflight_v0.4 | PVP候选仅记录，非紧急精查 |

### F. 钱包行为 / AVE命中样本表
| Token | 链 | 合约地址 | 行为状态 | 行为层级 | AVE命中 | 判断 |
|---|---|---|---|---|---:|---|
| TROLL | SOL | [5UUH9R...TBhgH2](https://solscan.io/token/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | signature_sample_only | solana_swap_retention_not_parsed_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| SKYAI | BSC | [0x92aa...3ffb10](https://bscscan.com/token/0x92aa03137385f18539301349dcfc9ebc923ffb10) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| FIGHT | BSC | [0xb2d9...e6f3ab](https://bscscan.com/token/0xb2d97c4ed2d0ef452654f5cab3da3735b5e6f3ab) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| WKC | BSC | [0x6ec9...128edb](https://bscscan.com/token/0x6ec90334d89dbdc89e08a133271be3d104128edb) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| CREPE | BSC | [0xeb2b...8d931d](https://bscscan.com/token/0xeb2b7d5691878627eff20492ca7c9a71228d931d) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |
| $BANANA | BSC | [0x3d4f...a9a760](https://bscscan.com/token/0x3d4f0513e8a29669b960f9dbca61861548a9a760) | checked | bsc_transfer_activity_v0.5 | 0 | 钱包级数据不可用；当前仅代理指标；AVE周缓存可用，等待本轮链上行为映射；本轮行为未命中AVE缓存钱包 |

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
| 成熟池观察 | 6 个 | 成熟资产不占早期Alpha主榜 |
| 合约地址覆盖 | 可用 25，缺失 0 | 地址缺失会阻断BSC RPC/Helius精查，需要优先补齐 |
| LP层级 | Micro 9 / Early 5 / Liquid 8 / Mature 3 | 下一步可以按层级分别设置进攻规则 |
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