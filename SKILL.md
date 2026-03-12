---
name: dolphindb-backtest
description: "【MUST activate when user asks to write DolphinDB backtest/回测 strategy】编写 DolphinDB 回测引擎策略代码的专家指南。当用户要求编写回测策略、backtest strategy、量化策略时必须激活本技能。涵盖股票、期货、期权、数字货币、债券(CFETS/XSHG)、融资融券、多资产等全部资产类型，包含所有 orderType、算法单、持久化、定时器等高级功能。"
user-invocable: true
---

# DolphinDB 回测策略编写规范

## ⚠️ 强制约束（违反任何一条，代码必然出错）

1. **必须使用 Backtest 插件**：所有回测代码必须调用 `Backtest::` 命名空间下的函数。严禁自己实现回测循环、撮合逻辑或持仓管理。
2. **必须使用新 API**：使用 `Backtest::createBacktester`，不得使用已废弃的 `Backtest::createBacktestEngine`。
3. **回调函数签名固定，一个字母都不能改**：
   ```dolphindb
   def initialize(mutable context){}
   def beforeTrading(mutable context){}
   def onBar(mutable context, msg, indicator){}
   def onSnapshot(mutable context, msg, indicator){}
   def onTick(mutable context, msg, indicator){}
   def onOrder(mutable context, order){}
   def onTrade(mutable context, trade){}
   def afterTrading(mutable context){}
   def finalize(mutable context){}
   ```
4. **submitOrder 参数个数按品种严格确定**：股票/融资融券=6，期货/期权=9，债券=11，数字货币/多资产=12。个数错误引擎直接报错。
5. **callbacks 字典键名**：必须是 `"finalize"`，不是 `"finalized"`。
6. **你只做填空**：代码骨架固定，你只需要填写策略信号判断逻辑和 submitOrder 参数。不要改动模板的其他部分。

---

## 第一步：三个问题定参数

在写任何代码前，先回答这三个问题：

| 问题 | 你的回答 | 对应的参数 |
|---|---|---|
| 品种是什么？ | 股票/期货/期权/数字货币/债券CFETS/债券XSHG/融资融券/多资产 | → `strategyGroup` |
| 数据频率是什么？ | 分钟K线/日K线/快照/逐笔 | → `dataType` + 用哪个回调 |
| 需要 basicInfo 吗？ | 股票不需要，其他都需要 | → `createBacktester` 第5个参数 |

### 参数速查表

| 品种 | strategyGroup | 数据频率 | dataType | 写哪个回调 | 需要basicInfo |
|---|---|---|---|---|---|
| 股票 | `"stock"` | 分钟K线 | 3 | onBar | ❌ |
| 股票 | `"stock"` | 日K线 | 4 | onBar | ❌ |
| 股票 | `"stock"` | 快照 | 1 | onSnapshot | ❌ |
| 股票 | `"stock"` | 逐笔 | 0 | onTick + onSnapshot | ❌ |
| 期货 | `"futures"` | 分钟K线 | 3 | onBar | ✅ 8列 |
| 期货 | `"futures"` | 日K线 | 4 | onBar | ✅ 8列 |
| 期货 | `"futures"` | 快照 | 1 | onSnapshot | ✅ 8列 |
| 期权 | `"option"` | 分钟K线 | 3 | onBar | ✅ 14列 |
| 期权 | `"option"` | 快照 | 1 | onSnapshot | ✅ 14列 |
| 数字货币 | `"cryptocurrency"` | 分钟K线 | 3 | onBar | ✅ 13列(DECIMAL128) |
| 数字货币 | `"cryptocurrency"` | 快照 | 1 | onSnapshot | ✅ 13列(DECIMAL128) |
| 债券CFETS | `"CFETSBond"` | 快照 | 2 | onSnapshot | ✅ 5列 |
| 债券CFETS | `"CFETSBond"` | 日K线 | 4 | onBar | ✅ 5列 |
| 债券XSHG | `"XSHGBond"` | 快照 | 2 | **onTransaction** | ✅ 5列 |
| 融资融券 | `"securityCreditAccount"` | 分钟K线 | 3 | onBar | ✅ 10列(每日) |
| 融资融券 | `"securityCreditAccount"` | 日K线 | 4 | onBar | ✅ 10列(每日) |
| 融资融券 | `"securityCreditAccount"` | 快照 | 1 | onSnapshot | ✅ 10列(每日) |
| 多资产 | `"multiAsset"` | 分钟K线 | 3 | onBar | ✅ 合并+assetType |
| 多资产 | `"multiAsset"` | 日K线 | 4 | onBar | ✅ 合并+assetType |
| 多资产 | `"multiAsset"` | 快照 | 1 | onSnapshot | ✅ 合并+assetType |

---

## 第二步：确认 submitOrder 格式（最容易出错！）

### 股票（6个元素）
```dolphindb
Backtest::submitOrder(engine, (symbol, tradeTime, orderType, price, qty, direction), "label")
// orderType: 0=市价, 5=限价
// direction: 1=买入, 2=卖出
```

### 期货 / 期权（9个元素）
```dolphindb
Backtest::submitOrder(engine, (symbol, symbolSource, tradeTime, orderType, price, stopPrice, qty, direction, validity), "label")
// symbolSource: "CFFEX"/"SHFE"/"DCE"/"CZCE"
// direction(期货): 1=买开, 2=卖开, 3=卖平, 4=买平
// validity: 0=当日有效
```

### 数字货币（12个元素）
```dolphindb
Backtest::submitOrder(engine,
    (symbol, symbolSource, tradeTime, orderType, price,
     upperLimit, lowerLimit, qty, direction, slippage, validity, expireTime),
    "label", 0, "spot")  // 最后参数: "spot"/"futures"/"option"
// 注意：price/qty 用 decimal128 类型！现货 direction 只允许 1(买开) 和 3(卖平)
```

### 债券 CFETS / XSHG（11个元素）
```dolphindb
Backtest::submitOrder(engine,
    (symbol, tradeTime, orderType, settlType, bidPrice, bidQty, askPrice, askQty, direction, channel, symbolSource),
    "label")
// direction: 1=买入(askPrice/askQty填0), 2=卖出(bidPrice/bidQty填0), 3=双边报价
// symbolSource: CFETS用"X_BOND", XSHG用"CFFEX_BOND"
```

### 融资融券（6个元素，格式同股票，但 direction 含义完全不同！）
```dolphindb
Backtest::submitOrder(engine, (symbol, tradeTime, orderType, price, qty, direction), "label")
// direction: 1=担保品买, 2=担保品卖, 3=融资买入, 4=融券卖出
//            5=直接还款, 6=卖券还款, 7=直接还券, 8=买券还券
```

### 多资产（统一12个元素，包括股票！）
```dolphindb
// 股票：
Backtest::submitOrder(engine,
    (symbol, string(), tradeTime, orderType, price, 0.0, 0.0, qty, direction, 0.0, 0, date()),
    "label", 0, "stock")
// 期货：
Backtest::submitOrder(engine,
    (symbol, symbolSource, tradeTime, orderType, price, stopPrice, 0.0, qty, direction, 0.0, 0, date()),
    "label", 0, "futures")
```

---

## 第三步：填写策略回调（唯一需要动脑的地方）

**回调内部的固定流程**（不管什么品种都一样）：
```
① 取引擎句柄和时间（固定写法）
② 遍历行情标的（固定写法）
③ 读取行情数据（K线用close/open/high/low，快照用lastPrice/bidPrice）
④ ★ 你的策略信号判断 ★（这里才是你写的东西）
⑤ 查持仓，决定买还是卖
⑥ 调用 submitOrder 下单（用第二步查到的格式）
```

### 模板A：K线回调（onBar）—— 适用于所有品种的分钟/日K线

```dolphindb
def onBar(mutable context, msg, indicator){
    engine = context["engine"]                // 固定
    tradeTime = context["tradeTime"]          // 固定

    for(istock in msg.keys()){                // 固定：遍历所有标的
        close  = msg[istock]["close"]         // 固定：取K线字段
        open   = msg[istock]["open"]
        high   = msg[istock]["high"]
        low    = msg[istock]["low"]
        volume = msg[istock]["volume"]

        // ===== 【填空：你的信号判断】 =====
        // 示例：ma5 > ma20 金叉买入
        // if(isNull(indicator[istock]["ma5"])){ continue }
        // buySignal = indicator[istock]["ma5"] > indicator[istock]["ma20"]
        // ===== 【填空结束】 =====

        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)

        // ===== 【填空：下单逻辑，submitOrder 格式见第二步】 =====
        if(longPos == 0){
            // 开仓：Backtest::submitOrder(engine, (...), "buy")
        } else {
            // 平仓：Backtest::submitOrder(engine, (...), "sell")
        }
        // ===== 【填空结束】 =====
    }
}
```

### 模板B：快照回调（onSnapshot）—— 适用于所有品种的快照数据

```dolphindb
def onSnapshot(mutable context, msg, indicator){
    engine = context["engine"]                // 固定
    tradeTime = context["tradeTime"]          // 固定

    for(istock in msg.keys()){                // 固定
        lastPrice  = msg[istock]["lastPrice"]     // 快照用 lastPrice
        bidPrice   = msg[istock]["bidPrice"]      // 买盘（数组）
        askPrice   = msg[istock]["offerPrice"]    // 卖盘（数组）
        upLimit    = msg[istock]["upLimitPrice"]
        downLimit  = msg[istock]["downLimitPrice"]

        // ===== 【填空：信号判断 + 下单，同模板A】 =====
        // ===== 【填空结束】 =====
    }
}
```

### 模板C：initialize 订阅技术指标（需要均线等指标时才写）

```dolphindb
@state
def myMA(price, window){ return mavg(price, window) }

def initialize(mutable context){
    d = dict(STRING, ANY)
    // ===== 【填空：需要哪些指标】 =====
    d["ma5"]  = <myMA(close, 5)>
    d["ma20"] = <myMA(close, 20)>
    // ===== 【填空结束】 =====
    Backtest::subscribeIndicator(context["engine"], "kline", d)
    // 快照用 "snapshot"，逐笔用 "tick"/"trade"/"entrust"
}
```

### 模板D：onOrder / onTrade（可选，用于跟踪订单状态）

```dolphindb
def onOrder(mutable context, order){
    // order.status: 4=已委托, 1=全部成交, 2=已撤销, -1=拒单
    if(order.status == -1){
        print("拒单: " + string(order.symbol))
    }
}

def onTrade(mutable context, trade){
    // trade.tradePrice, trade.tradeQty, trade.totalFee, trade.direction
}
```

---

## 第四步：basicInfo 模板（股票跳过此步骤）

### 期货（8列）
```dolphindb
basicInfo = table(100:0,
    `symbol`multiplier`marginRatio`tradeUnit`priceUnit`priceTick`commission`deliveryCommissionMode,
    [SYMBOL, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, INT])
// deliveryCommissionMode: 1=按手数计费, 2=按金额计费
// ===== 【填空：每行一个合约】 =====
insert into basicInfo values("IF2401.CFFEX", 300., 0.12, 0.01, 0.2, 0.2, 0.0023, 2)
// ===== 【填空结束】 =====
```

### 期权（14列）
```dolphindb
basicInfo = table(100:0,
    `symbol`underlyingAssetType`multiplier`type`strikePrice`marginRatio`tradeUnit`priceUnit`priceTick`commission`deliveryCommissionMode`lastTradingDay`exerciseDate`exerciseSettlementDate,
    [SYMBOL, INT, DOUBLE, INT, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, INT, DATE, DATE, DATE])
// underlyingAssetType: 1=商品, 2=股指, 3=ETF；type: 1=看涨, 2=看跌
insert into basicInfo values("IO2401-C-4000.CFFEX", 2, 100., 1, 4000., 0.15, 0.01, 0.1, 0.1, 15., 1, 2024.01.19, 2024.01.19, 2024.01.22)
```

### 数字货币（13列，全用 DECIMAL128(8)）
```dolphindb
basicInfo = table(100:0,
    `symbol`contractType`optType`strikePrice`contractSize`marginRatio`tradeUnit`priceUnit`priceTick`takerRate`makerRate`deliveryCommissionMode`lastTradeTime,
    [SYMBOL, INT, INT, DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), DECIMAL128(8), INT, TIMESTAMP])
// contractType: 0=现货, 1=交割, 2=永续, 3=期权
insert into basicInfo values("BTCUSDT", 0, 0, decimal128(0,8), decimal128(1,8), decimal128("0.1",8), decimal128("0.00001",8), decimal128("0.01",8), decimal128("0.01",8), decimal128("0.001",8), decimal128("0.001",8), 2, 2099.01.01T00:00:00.000)
```

### 债券 CFETS / XSHG（5列）
```dolphindb
basicInfo = table(100:0,
    `symbol`couponRate`valueDate`maturityDate`frequency,
    [SYMBOL, DOUBLE, DATE, DATE, INT])
insert into basicInfo values("230210", 0.0285, 2023.02.21, 2033.02.21, 2)
```

### 多资产（合并各资产 basicInfo，增加 assetType 列）
```dolphindb
// assetType: 0=股票, 1=期货, 2=商品期权, 3=股指期权, 4=ETF期权, 6=债券
futureBI = select symbol, 1 as assetType, multiplier, marginRatio, tradeUnit, priceUnit, priceTick, commission, deliveryCommissionMode from futureBasicInfo
// optionBI = select symbol, 2 as assetType, ... from optionBasicInfo
basicInfo = futureBI  // 或 unionAll(futureBI, optionBI)
```

---

## 第五步：配置字典（查表填值）

```dolphindb
userConfig = dict(STRING, ANY)
userConfig["startDate"]      = ____          // 填日期，如 2024.01.02
userConfig["endDate"]        = ____          // 填日期，如 2024.12.31
userConfig["strategyGroup"]  = "____"        // 第一步查到的值
userConfig["cash"]           = ____          // 初始资金（数字货币和多资产必须用dict，见下）
userConfig["commission"]     = ____          // 佣金率，如 0.00015
userConfig["tax"]            = ____          // 印花税，股票用 0.001，其他通常 0.
userConfig["dataType"]       = ____          // 第一步查到的值
userConfig["frequency"]      = 0             // 通常不改
userConfig["msgAsTable"]     = false         // 通常不改
userConfig["matchingMode"]   = 1             // 1=下一bar撮合, 2=当前bar撮合, 3=见价成交
```

**cash 特殊格式（数字货币和多资产必须用 dict）：**
```dolphindb
// 数字货币
userConfig["cash"] = dict(["spot", "futures", "option"], [100000., 100000., 100000.])
// 多资产
userConfig["cash"] = dict(["stock", "futures", "option"], [100000., 100000., 100000.])
// 多资产共享资金池写法：
userConfig["cash"] = dict(["stock,futures,option"], [100000000.])
```

**各品种额外配置：**
```dolphindb
// 期权
userConfig["maintenanceMargin"] = 0.8

// 债券（CFETS/XSHG）
userConfig["depth"] = 6

// 融资融券
userConfig["lineOfCredit"]               = 1000000.
userConfig["marginTradingInterestRate"]  = 0.08
userConfig["secuLendingInterestRate"]    = 0.10
userConfig["maintenanceMargin"]          = [1.45, 1.30, 1.20]   // [预警, 追保, 强平]

// 需要逐笔订阅（dataType=0/5/6）
userConfig["enableSubscriptionToTickQuotes"] = true
```

---

## 第六步：完整代码骨架（直接复制，只改填空区）

```dolphindb
// ===== 1. 加载插件（固定，直接复制）=====
try{loadPlugin(getHomeDir()+"/plugins/Backtest/PluginBacktest.txt")}catch(ex){print ex};go
try{Backtest::dropBacktestEngine("myEngine")}catch(ex){};go

// ===== 2. 回调函数（第三步写好的粘贴到这里）=====
def initialize(mutable context){
    // 第三步模板C（如果需要指标）
}
def beforeTrading(mutable context){}

// ← 根据 dataType，选 onBar / onSnapshot / onTick
def onBar(mutable context, msg, indicator){
    // 第三步模板A
}

def onOrder(mutable context, order){}
def onTrade(mutable context, trade){}
def afterTrading(mutable context){}
def finalize(mutable context){}      // 注意：是 finalize，不是 finalized

// ===== 3. basicInfo（股票跳过，其他品种用第四步模板）=====
// basicInfo = ...

// ===== 4. 配置字典（第五步填好的）=====
userConfig = dict(STRING, ANY)
userConfig["startDate"]     = ____
userConfig["endDate"]       = ____
userConfig["strategyGroup"] = "____"
userConfig["cash"]          = ____
userConfig["commission"]    = ____
userConfig["tax"]           = ____
userConfig["dataType"]      = ____
userConfig["frequency"]     = 0
userConfig["msgAsTable"]    = false
userConfig["matchingMode"]  = 1

// ===== 5. 注册回调（改行情回调名即可）=====
callbacks = dict(STRING, ANY)
callbacks["initialize"]   = initialize
callbacks["beforeTrading"]= beforeTrading
callbacks["onBar"]        = onBar       // ← 根据 dataType 改为 "onSnapshot" 或 "onTick"
callbacks["onOrder"]      = onOrder
callbacks["onTrade"]      = onTrade
callbacks["afterTrading"] = afterTrading
callbacks["finalize"]     = finalize

// ===== 6. 创建引擎=====
// 股票（无 basicInfo）：
engine = Backtest::createBacktester("myEngine", userConfig, callbacks, false)
// 其他品种（有 basicInfo）：
// engine = Backtest::createBacktester("myEngine", userConfig, callbacks, false, basicInfo)

// ===== 7. 灌入数据（固定模板）=====
Backtest::appendQuotationMsg(engine, data);go
endFlag = select top 1 * from data order by tradeTime desc
update endFlag set symbol = "END"     // tick数据(dataType=0/5/6)用: msgType = "END"
Backtest::appendQuotationMsg(engine, endFlag)

// 多资产必须用 dict 包装：
// dict_msg = dict(STRING, ANY)
// dict_msg["multiAsset"] = data
// Backtest::appendQuotationMsg(engine, dict_msg);go
// endFlag = select top 1 * from data order by tradeTime desc
// update endFlag set symbol = "END"
// dict_end = dict(STRING, ANY)
// dict_end["multiAsset"] = endFlag
// Backtest::appendQuotationMsg(engine, dict_end)

// ===== 8. 获取结果（固定）=====
tradeDetails    = Backtest::getTradeDetails(engine)
returnSummary   = Backtest::getReturnSummary(engine)
dailyPortfolios = Backtest::getDailyTotalPortfolios(engine)
```

---

## 完成前必做检查清单

生成代码后，逐项确认：

- [ ] `Backtest::createBacktester` 而不是 `createBacktestEngine`？
- [ ] `callbacks["finalize"]`，不是 `callbacks["finalized"]`？
- [ ] submitOrder tuple 元素个数：股票6 / 期货期权9 / 债券11 / 数字货币多资产12？
- [ ] 数字货币/多资产的 `cash` 是 dict 而不是标量？
- [ ] 期货/期权/数字货币/债券/融资融券/多资产 传了 basicInfo？
- [ ] 多资产的 `appendQuotationMsg` 用了 dict 包装？
- [ ] endFlag 构造正确？（tick 用 `msgType="END"`，其他用 `symbol="END"`）
- [ ] `loadPlugin` 后面有 `;go`？
- [ ] 期货 direction：1/2/3/4（买开/卖开/卖平/买平），不是股票的1/2？
- [ ] 数字货币现货不能用 direction=2 或 direction=4？
- [ ] 回调函数签名里有 `mutable` 关键字？

---

## 常用策略积木

### 积木1：均线金叉买入 / 死叉卖出（股票 K线示例）

```dolphindb
@state
def myMA(price, window){ return mavg(price, window) }

def initialize(mutable context){
    d = dict(STRING, ANY)
    d["ma5"]  = <myMA(close, 5)>
    d["ma20"] = <myMA(close, 20)>
    Backtest::subscribeIndicator(context["engine"], "kline", d)
}

def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        ma5  = indicator[istock]["ma5"]
        ma20 = indicator[istock]["ma20"]
        if(isNull(ma5) || isNull(ma20)){ continue }

        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)

        if(ma5 > ma20 && longPos == 0){
            Backtest::submitOrder(engine, (istock, tradeTime, 5, msg[istock]["close"], 100, 1), "金叉买入")
        } else if(ma5 < ma20 && longPos > 0){
            Backtest::submitOrder(engine, (istock, tradeTime, 5, msg[istock]["close"], longPos, 2), "死叉卖出")
        }
    }
}
```

### 积木2：期货开平仓（买开→卖平）

```dolphindb
def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        close = msg[istock]["close"]
        symbolSource = msg[istock]["symbolSource"]
        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)

        if(longPos == 0){
            // 买开（direction=1）
            Backtest::submitOrder(engine, (istock, symbolSource, tradeTime, 5, close, 0., 1, 1, 0), "买开")
        } else {
            // 卖平（direction=3）
            Backtest::submitOrder(engine, (istock, symbolSource, tradeTime, 5, close, 0., longPos, 3, 0), "卖平")
        }
    }
}
```

### 积木3：固定止盈止损

```dolphindb
def initialize(mutable context){
    context["entryPrice"] = dict(STRING, DOUBLE)
    context["stopLoss"]   = 0.05    // 5% 止损
    context["takeProfit"] = 0.10    // 10% 止盈
}

def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        close = msg[istock]["close"]
        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)

        if(longPos > 0){
            entryPrice = context["entryPrice"].get(istock, close)
            pnlRatio = (close - entryPrice) / entryPrice
            if(pnlRatio <= -context["stopLoss"] || pnlRatio >= context["takeProfit"]){
                Backtest::submitOrder(engine, (istock, tradeTime, 5, close, longPos, 2), "止盈止损")
                context["entryPrice"].erase!(istock)
            }
        }
    }
}

def onTrade(mutable context, trade){
    if(trade.direction == 1){
        context["entryPrice"][trade.symbol] = trade.tradePrice
    }
}
```

### 积木4：多资产按 assetType 分派下单

```dolphindb
def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        close = msg[istock]["close"]
        assetType = msg[istock]["assetType"]

        if(assetType == 0){        // 股票
            Backtest::submitOrder(engine,
                (istock, string(), tradeTime, 5, close, 0.0, 0.0, 100, 1, 0.0, 0, date()),
                "买入", 0, "stock")
        } else if(assetType == 1){ // 期货
            Backtest::submitOrder(engine,
                (istock, msg[istock]["symbolSource"], tradeTime, 5, close, 0.0, 0.0, 1, 1, 0.0, 0, date()),
                "买开", 0, "futures")
        }
    }
}
```

### 积木5：价格突破前高买入

```dolphindb
def initialize(mutable context){
    context["prevHigh"] = dict(STRING, DOUBLE)
}

def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        high  = msg[istock]["high"]
        close = msg[istock]["close"]
        prevHigh = context["prevHigh"].get(istock, 0.0)

        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)

        if(close > prevHigh && prevHigh > 0 && longPos == 0){
            Backtest::submitOrder(engine, (istock, tradeTime, 5, close, 100, 1), "突破买入")
        }
        context["prevHigh"][istock] = max(prevHigh, high)
    }
}
```

---

## 完整代码模板（可直接运行）

### 模板1：股票快照回测

```dolphindb
try{loadPlugin(getHomeDir()+"/plugins/Backtest/PluginBacktest.txt")}catch(ex){print ex};go
try{Backtest::dropBacktestEngine("stockDemo")}catch(ex){};go

def initialize(mutable context){}
def beforeTrading(mutable context){}

def onSnapshot(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        lastPrice = msg[istock]["lastPrice"]
        pos = Backtest::getPosition(engine, istock)
        if(pos.rows() == 0 || pos["longPosition"][0] == 0){
            Backtest::submitOrder(engine, (istock, tradeTime, 5, lastPrice, 100, 1), "buy")
        }
    }
}

def onOrder(mutable context, order){}
def onTrade(mutable context, trade){}
def afterTrading(mutable context){}
def finalize(mutable context){}

userConfig = dict(STRING, ANY)
userConfig["startDate"]    = 2024.01.02
userConfig["endDate"]      = 2024.01.31
userConfig["strategyGroup"]= "stock"
userConfig["cash"]         = 1000000.
userConfig["commission"]   = 0.00015
userConfig["tax"]          = 0.001
userConfig["dataType"]     = 1
userConfig["frequency"]    = 0
userConfig["msgAsTable"]   = false
userConfig["matchingMode"] = 1

callbacks = dict(STRING, ANY)
callbacks["initialize"]    = initialize
callbacks["beforeTrading"] = beforeTrading
callbacks["onSnapshot"]    = onSnapshot
callbacks["onOrder"]       = onOrder
callbacks["onTrade"]       = onTrade
callbacks["afterTrading"]  = afterTrading
callbacks["finalize"]      = finalize

engine = Backtest::createBacktester("stockDemo", userConfig, callbacks, false)

Backtest::appendQuotationMsg(engine, data);go
endFlag = select top 1 * from data order by tradeTime desc
update endFlag set symbol = "END"
Backtest::appendQuotationMsg(engine, endFlag)

tradeDetails    = Backtest::getTradeDetails(engine)
returnSummary   = Backtest::getReturnSummary(engine)
dailyPortfolios = Backtest::getDailyTotalPortfolios(engine)
```

### 模板2：期货分钟K线回测

```dolphindb
try{loadPlugin(getHomeDir()+"/plugins/Backtest/PluginBacktest.txt")}catch(ex){print ex};go
try{Backtest::dropBacktestEngine("futuresDemo")}catch(ex){};go

def initialize(mutable context){}
def beforeTrading(mutable context){}

def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        close = msg[istock]["close"]
        pos = Backtest::getPosition(engine, istock)
        longPos = iif(pos.rows() > 0, pos["longPosition"][0], 0)
        if(longPos == 0){
            Backtest::submitOrder(engine, (istock, "CFFEX", tradeTime, 5, close, 0., 1, 1, 0), "买开")
        } else {
            Backtest::submitOrder(engine, (istock, "CFFEX", tradeTime, 5, close, 0., longPos, 3, 0), "卖平")
        }
    }
}

def onOrder(mutable context, order){}
def onTrade(mutable context, trade){}
def afterTrading(mutable context){}
def finalize(mutable context){}

basicInfo = table(100:0,
    `symbol`multiplier`marginRatio`tradeUnit`priceUnit`priceTick`commission`deliveryCommissionMode,
    [SYMBOL, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, INT])
insert into basicInfo values("IF2401.CFFEX", 300., 0.12, 0.01, 0.2, 0.2, 0.0023, 2)

userConfig = dict(STRING, ANY)
userConfig["startDate"]    = 2024.01.02
userConfig["endDate"]      = 2024.01.31
userConfig["strategyGroup"]= "futures"
userConfig["cash"]         = 1000000.
userConfig["commission"]   = 0.0023
userConfig["tax"]          = 0.
userConfig["dataType"]     = 3
userConfig["frequency"]    = 0
userConfig["msgAsTable"]   = false
userConfig["depth"]        = 5

callbacks = dict(STRING, ANY)
callbacks["initialize"]    = initialize
callbacks["beforeTrading"] = beforeTrading
callbacks["onBar"]         = onBar
callbacks["onOrder"]       = onOrder
callbacks["onTrade"]       = onTrade
callbacks["afterTrading"]  = afterTrading
callbacks["finalize"]      = finalize

engine = Backtest::createBacktester("futuresDemo", userConfig, callbacks, false, basicInfo)

Backtest::appendQuotationMsg(engine, data);go
endFlag = select top 1 * from data order by tradeTime desc
update endFlag set symbol = "END"
Backtest::appendQuotationMsg(engine, endFlag)

tradeDetails  = Backtest::getTradeDetails(engine)
returnSummary = Backtest::getReturnSummary(engine)
```

### 模板3：多资产日K线回测

```dolphindb
try{loadPlugin(getHomeDir()+"/plugins/Backtest/PluginBacktest.txt")}catch(ex){print ex};go
try{Backtest::dropBacktestEngine("multiDemo")}catch(ex){};go

def initialize(mutable context){}
def beforeTrading(mutable context){}

def onBar(mutable context, msg, indicator){
    engine = context["engine"]
    tradeTime = context["tradeTime"]
    for(istock in msg.keys()){
        close = msg[istock]["close"]
        assetType = msg[istock]["assetType"]
        if(assetType == 1){  // 期货
            Backtest::submitOrder(engine,
                (istock, msg[istock]["symbolSource"], tradeTime, 5, close, 0.0, 0.0, 1, 1, 0.0, 0, date()),
                "买开", 0, "futures")
        } else if(assetType == 0){  // 股票
            Backtest::submitOrder(engine,
                (istock, string(), tradeTime, 5, close, 0.0, 0.0, 100, 1, 0.0, 0, date()),
                "买入", 0, "stock")
        }
    }
}

def onOrder(mutable context, order){}
def onTrade(mutable context, trade){}
def afterTrading(mutable context){}
def finalize(mutable context){}

// 合并 basicInfo（期货示例）
basicInfo = table(100:0,
    `symbol`multiplier`marginRatio`tradeUnit`priceUnit`priceTick`commission`deliveryCommissionMode,
    [SYMBOL, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, DOUBLE, INT])
futureBI = select symbol, 1 as assetType, 0 as optType, 0.0 as strikePrice, multiplier, marginRatio,
    tradeUnit, priceUnit, priceTick, commission, deliveryCommissionMode,
    date() as lastTradingDay, date() as exerciseDate, date() as exerciseSettlementDate
    from basicInfo
// 如需合并多类资产：basicInfo = unionAll(futureBI, stockBI, ...)

cashDict = dict(STRING, DOUBLE)
cashDict["futures"] = 100000000.
cashDict["stock"]   = 100000000.

userConfig = dict(STRING, ANY)
userConfig["startDate"]    = 2024.01.02
userConfig["endDate"]      = 2024.01.31
userConfig["strategyGroup"]= "multiAsset"
userConfig["cash"]         = cashDict
userConfig["dataType"]     = 4
userConfig["msgAsTable"]   = false
userConfig["frequency"]    = 0
userConfig["depth"]        = 5
userConfig["commission"]   = 0.
userConfig["tax"]          = 0.

callbacks = dict(STRING, ANY)
callbacks["initialize"]    = initialize
callbacks["beforeTrading"] = beforeTrading
callbacks["onBar"]         = onBar
callbacks["onOrder"]       = onOrder
callbacks["onTrade"]       = onTrade
callbacks["afterTrading"]  = afterTrading
callbacks["finalize"]      = finalize

engine = Backtest::createBacktester("multiDemo", userConfig, callbacks, false, futureBI)

dict_msg = dict(STRING, ANY)
dict_msg["multiAsset"] = data
Backtest::appendQuotationMsg(engine, dict_msg);go

endFlag = select top 1 * from data order by tradeTime desc
update endFlag set symbol = "END"
dict_end = dict(STRING, ANY)
dict_end["multiAsset"] = endFlag
Backtest::appendQuotationMsg(engine, dict_end)

tradeDetails = Backtest::getTradeDetails(engine, "futures")
```

---

## 参考：context 内置变量

```dolphindb
context["engine"]     // 引擎句柄（每个回调里都需要）
context["tradeTime"]  // 当前行情时间 TIMESTAMP
context["tradeDate"]  // 当前交易日 DATE
context["BarTime"]    // K线时间
context["timestamp"]  // 数字货币快照用此字段代替 tradeTime
```

## 参考：常用查询接口

```dolphindb
Backtest::getPosition(engine)                    // 全部持仓
Backtest::getPosition(engine, symbol)            // 指定标的持仓
Backtest::getAvailableCash(engine)               // 可用资金
Backtest::getOpenOrders(engine)                  // 未成交订单
Backtest::cancelOrder(engine, symbol)            // 撤单
Backtest::getTradeDetails(engine)                // 成交明细
Backtest::getReturnSummary(engine)               // 收益概览
Backtest::getDailyTotalPortfolios(engine)        // 每日组合
Backtest::setUniverse(engine, symbols)           // 设置标的池

// 多资产/数字货币需要指定账户：
Backtest::getPosition(engine, symbol, "futures")
Backtest::getAvailableCash(engine, "spot")
```

## 参考：订单状态码

| status | 含义 |
|---|---|
| 4 | 已委托（等待撮合） |
| 0 | 部分成交 |
| 1 | 全部成交 |
| 2 | 已撤销 |
| -1 | 拒单（资金不足/超限价/持仓不足） |
| -2 | 撤单请求 |
| -3 | 日终未成交（自动撤销） |

