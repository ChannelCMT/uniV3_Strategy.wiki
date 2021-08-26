# Uni_V3_流动性提供者的新时代
## 流动性收益轻松赚
**流动性收益**

中心化交易所提供了高并发和低时延的交易平台给买卖双方报价撮合从而赚取交易手续费，但如果平台上的买卖双方不够活跃，用户发出的买单或者卖单无法快速找到交易对手方进行撮合，就会出现长时间的挂单，交易效率低下，这时就出现了做市商。做市商的主要职责就是为市场提供流动性，即使用双边交易的方法同时进行买和卖两方的操作，赚取的是一对买和卖之间的微小价差，一般是通过使用大量的Limit Order来进行交易，同时获取部分交易所提供的做市商手续费优惠和激励。

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/TraditionalMM.png?raw=true)

在传统市场赚取流动性收益属于头部交易所与专业做市商的业务，这种收益来源对普通投资者来说并不容易获取，直到Uniswap的出现。

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/LP.jpg?raw=true)

Uniswap提出了一种通过智能合约实现自动化做市商（Automated Market Maker，AMM）来与用户进行交易的去中心化交易协议，用户资产完全由自己控制，而智能合约中锁定的做市资产也是公开可查，是一种更安全透明的交易方式。
1. AMM 流动性池：池子中有等价值的Token A和 Token B,Uniswap协议通过流动性池提供点对合约的交易撮合。
2. 交易者：有买卖需求的交易者支付一定的手续费进行Token A和 Token B的交易互换。
3. 流动性提供者： 将Token A和 Token B存储到池子中，提供流动性赚取手续费。

## Uni V1 到 V3 的功能
![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/uni_V1V2.png?raw=true)

2018年11月2日，Uniswap公开宣布上线并部署到以太坊主网，推出第一个版本Uniswap v1，但这个v1版本只能算是一个新型去中心化交易方式的概念验证，可实用性并不强。

2020年5月19日，Uniswap v2版本上线，增加了自由组合交易对、价格预言机、闪贷、最优化交易路径等功能，对v1版本进行了全面的技术升级。

2021年5月5日，Uniswap v3版本上线，提供了集中流动性、多重收费层次、高级价格预言机、流动性预言机等技术升级，核心是提升资本效率。

接下来会着重在流动性提供者的角度来分析V3的功能。

## 1. 最大化提高资金的使用效率

官网案例：https://uniswap.org/blog/uniswap-v3/#capital-efficiency

ETH目前的价格是1500 DAI

Alice和Bob都想在Uniswap v3上的ETH/DAI池中提供流动性。他们每人拥有100万美元。

Alice决定在整个价格范围内部署资金(就像她在Uniswap v2中所做的那样)。她存了50万DAI和333.33 ETH(总价值100万美元)。
相反，Bob创建了一个集中的头寸，只在价格1000到2250的范围内储蓄。他存了91751代和61.17以太币，总价值约为183,500美元。剩下的816,500美元归他自己，他愿意怎么投资就怎么投资。

虽然Alice押注的资本是Bob的5.44倍，但只要ETH/DAI价格保持在1000到2250之间，他们就能获得相同的手续费。

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/example_1.png?raw=true)

## 1_主动流动性管理
### 设置区间

ETH目前的价格是1500 DAI
X = 333.3, Y = 500000

```
L = sqrt(X*Y)

x = L * (p^-0.5 - upper^-0.5)

y = L * (p^0.5 - lower^0.5)
```



**1_扩大区间**

设置价格到750到3000的范围内储蓄

x = 97.62

y = 146439

`1000000/(x*p0+y)`

资金使用效益的倍数为3.414


**2_缩小区间**

设置价格到1250到1800的范围内

x = 29

y = 43562.36

`1000000/(x*p0+y)`

资金使用效益的倍数为11.48

区间越窄，资金使用效益越高，但超出区间范围的概率也越高，当价格超出区间范围后就不再有费用收入，此时流动性提供者可以选择等待或重置区间。

等待即超出后等待价格回到区间内，这种操作可以避免频繁建池的Gas费，但很难预测价格多久后才会回到区间内，甚至可能再也不会回到区间内。
重置即根据价格的变动重新构建池子，这种操作可以保证资金可以持续收取费用，但频繁操作会消耗大量的Gas费成本。

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/allocation.png?raw=true)

图片来源： https://arxiv.org/pdf/2106.12033.pdf

因此如何有效合理地设置区间范围和做多区间组合是新时代流动性提供者的核心技能。

## 2. 弹性的手续费设置
0.05%/0.3%/1%

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/DAI_USDT.png?raw=true)

稳定币对波动集中，一般都会选择0.05%


![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/ETH_USDT.png?raw=true)

ETH/USDT可以再交易量活跃波动大的时期选择0.3%，反之在波动区间很小的时候选择0.05%
## 3. 建池成本
主要成本来自2个地方，分别是兑换币和创建撤销池子的Gas费。
兑换币有两种方式，第一种是在中心化交易所购买后转账到链上，这样的成本是两次链上转账和一次中心化交易，第二种是直接在去中心化交易所上SWAP兑换,中心化交易所挂单手续费在0.075%-0.1%左右，去中心交易所是0.3%左右，而转账费用是固定的，因此如果金额较大建议是在中心化交易所挂单购买后分两次转账比较划算。

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/spplyL.png?raw=true)

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/removeL.png?raw=true)

图片来源： https://crypto.com/defi/dashboard/gas-fees 2021.8.26

至于创建撤销池子的Gas费，这个取决于当前区块的拥堵情况与建池的次数，假设目前Gas费是100USDT，投入资金是10000USDT那成本就是1%，假如投入金额是30000USDT就是0.33%，如果是100000USDT那就是0.1%，因此金额越大，Gas费占比越低，小资金适合以基金的模式来管理；再来是建池撤池提取手续费都需要提交Gas费，因此不适合小资金和高频率挂撤池子。

## 4. 无常损失_impermanence
无常损失是指资金在流动性池中面临的损失。 这种损失通常发生在流动性池中代币的比例变得不平衡时。这种损失通常是通过比较流动性池中代币的价值与简单持有它们的价值来计算的。

### **根据前面的例子，Alice 选择的是全范围的池子，无常损失的公式是简单的:**

```
divergence_loss = 2 * sqrt(price_ratio) / (1+price_ratio)-1

L = sqrt(ETH*Dai)

ETH = L/sqrt(price)

Dai= L*sqrt(price)
```

eth_liquidity_pool = 333.3

dai_liquidity_pool = 500000

ETH_Price_t0 = 1500

AliceL = 12909.3

**a_1.25x price change results in a ？% loss relative to HODL**

ETH_Price_Ta = 1500*1.25 = 1875

HODL = 333.33*1875 + 500000 = 1124993.75

LP = 298.127*1875 + 558989 = 1117977.125

HODL/LP-1 = 2 * sqrt(price_ratio) / (1+price_ratio)-1 = -0.62%

**b_0.75x price change results in a ？% loss relative to HODL**

ETH_Price_Tb = 1500*0.75 = 1125

HODL = 333.33*1125 + 500000 = 874996.25

LP = 384.89*1125 + 433009.197 = 866010.45

HODL/LP-1 = 2 * sqrt(price_ratio) / (1+price_ratio)-1 = -1%

### **Bob 在ETH1500的时候只在价格1000到2250的范围内储蓄存了91751代和61.17以太币。**

**a_1.25x price change results in a ？% loss relative to HODL**

```
x1 = L*(p1**-0.5-upper**-0.5)

y1 = L*(p1**0.5-lower**0.5)

loss = (x1*p1+y1)/(x0*p1+y0)-1
```

p1 = 1875

lower = 1000

upper = 2250

L = 12909.3

x1 = 25.975

y1 = 150761.18

loss = -3.34%

### **b_0.75x price change results in a ？% loss relative to HODL**

p1 = 1125

lower = 1000

upper = 2250

L = 12909.3

x1 = 112.73

y1 = 24763.18

loss = -5.56%

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/impermanentLossV3Chart.png?raw=true)

图片来源：https://arxiv.org/ftp/arxiv/papers/2106/2106.14404.pdf

|% move/range|lower|upper|-25%|initial|25%|
|---|---|---|---|---|---|
|[0%, inf]|0|inf|-1.00%|0|-0.62%|
|[0%, 200%]|0|3000|-1.50%|0|-1.00%|
|[25%, 175%]|375|2625|-2.63%|0|-1.73%|
|[50%, 150%]|750|2250|-4.17%|0|-2.67%|
|[75%, 125%]|1125|1875|-8.40%|0|-5.24%|


## 5. 对冲方案
由于在价格大幅波动时，链上交易的GAS费手续费加上交易时区块确认的延时，最好的方案是在中心交易所内进行合约对冲，锁定手续费的收益。
Bob有100万美金，他的目标是赚取流动性收益并且用美金结算，假设他投入80万美金作为流动池，20万美金作为对冲资金，这时候收益就取决于价格在他设置的边界范围内的时间内收取的手续费用。

从以上的案例，构建一个简单的越界对冲场景：
目前ETH是1500元，Bob设置的边界是1000-2250，假设手续费平均每日的平均收益是0.05%，上涨锁定利润，但当下跌到1000时进行对冲，计算跌到1000时的亏损，再推算最少需要多长时间池子在范围内可达盈亏平衡？
一开始，Bob有400000 Dai 和 266.67 ETH

```
y0 = 400000
p0 = 1500
p1Lower = 1000
p1Upper = 2250
dailyFee = 0.05

def cal_daiPct(p1, lower, upper):
    L = y0/ (p0**0.5 - lower**0.5)
    x0 = L*(p0**-0.5-upper**-0.5)
    x1 = L*(p1**-0.5-upper**-0.5)
    y1 = L*(p1**0.5-lower**0.5)
    daiPct = ((x1*p1+y1)/(x0*p0+y0)-1)*100
    print('L:', L, 'daiPct:', daiPct)
    return daiPct

lossDaiPct = cal_daiPct(1000, 1000, 2250)
rebalanceDay = lossDaiPct /dailyFee
```

lossDaiPct = -25.84%
rebalanceDay = 516.8

假如池子能在516.8天内不跌破1000，后面的时间就算跌破也能锁定利润（此计算不包含Gas费与对冲成本），然而这样的池子回本周期太长，因此一方面需要预测价格的波动区间，另一方面需要对可能大跌的环境进行提前对冲锁定利润，预测区间与择时对冲是属于量化投资的范畴，以后的文章会陆续介绍。

## 6. 资金安全
Uniswap是一个去中心化的交易所，可以在自我保管的钱包之间进行交易。由于该交易所没有订单簿，也不持有资产，与传统交易所相比，它非常安全。在Uniswap交易时，最大的风险是因诈骗项目或购买诈骗代币而下跌。

因此需要以下几方面的安全措施：
1. 选择安全易用的托管钱包
2. 保管与备份好钱包的私钥
3. 尽量避免大量购买诈骗币

## 7. 总结

Uni_V3的出现带来了流动性提供者的新时代，一方面，资金的使用效率大大提升，流动性提供者可以通过主动投资管理构建流动性组合池，获得合理预期的投资报酬。另一方面，投资的风险回报比取决于主动投资管理者的成本控制，风险管理与预测能力，这方面会吸引更多的专业投资机构加入来提供相关的投资服务。

参考资料：

https://altonomy.medium.com/uniswap-v3-9b388e2fe272

https://pintail.medium.com/uniswap-a-good-deal-for-liquidity-providers-104c0b6816f2

https://zhuanlan.zhihu.com/p/380749685

https://www.zhihu.com/search?type=content&q=%E5%81%9A%E5%B8%82%E5%95%86%E7%AD%96%E7%95%A5