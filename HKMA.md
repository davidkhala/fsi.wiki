# Hong Kong Interbank Clearing Limited (HKICL)
- HKMA和HKAB（香港银行公会）共同持有
- 提供CCASS資金結算服務
  - 此CCASS非HKEX的CCASS系统，而是HKICL自营的的一个结算服务类型
## ECG
电子清算系统

## Real-Time Gross Settlement (RTGS)
- HKICL负责运营
- HKMA监管
- 所有持牌銀行必須參與，并在HKMA开设港元结算账户

香港即時全額結算系統
- 用于跨银行大额资金转拨
- 股票交收，用于[CCASS](https://github.com/davidkhala/fsi/wiki/HKEX#ccass)
- 债券市场结算，用于CMU
- 外汇交易同步交收，用于CLS

|貨幣類型 | 結算機構 | 推出年份 | 備註
|-- | -- | -- | --
|港元 | 香港金融管理局（HKMA） | 1996年 | 又稱 CHATS
|美元 | 香港上海滙豐銀行有限公司 | 2000年 | 處理美元支票、股票支付等
|歐元 | 渣打銀行（香港）有限公司 | 2003年 | 支援歐元銀行間支付
|人民幣 | 中國銀行（香港）有限公司 | 2007年 | 與中國人民銀行系統技術互通，但受港法監管


# Faster Payment System (FPS)转数快

## ECFPS
Enhanced Clearing and Settlement Mechanism for FPS


## Faster Payment System Discount Window Repurchase Facility
special liquidity tool
- aka. FPS DW Repo
- support banks in managing HKD liquidity during the post-CHATS settlement window(service unavailable).
- operation period: Daily 17:30 - 18:30
- Funds borrowed via this system can only be used within the FPS system, which operates 24/7 for real-time payments.
- **Collateral**: Banks must pledge Exchange Fund Bills and Notes (EFBNs) as collateral under the Master Sale and Repurchase Agreement.

# Stored Value Facilities(SVF) 儲值支付工具
- 持牌授权要求
  - 资本至少2500万港币
- e.g. 八达通卡

# Central Moneymarkets Unit (CMU)
- est. 1990
- 用于处理外汇基金票据及债券的结算交收
- 与澳门MCSD互联