## Chi Strategy LP_MarektResearch_(2021.12.10-2021.12.17)
1. 本周绝对收益_Absolute Gains: 0%
2. 本周相对收益_Relative Gains： +0.05%

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/excess_return_3000.png?raw=true)



## Environment Indicators
### 1. USDC/ETH 手续费数据 Data of transaction fee
![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/Fee1218.png?raw=true)
手续费在过去一周维持中等水平，有持续不错的交易量，但由于池子目前属于避险持有USDT的状态，因此无法获取这部分收益。

### 2. 趋势分析_Trend Analysis(MA, Breadth)
上升趋势为价格在50日均线上方，反正为下降趋势。而Breadth指标为统计目前UNI链上交易较为活跃的币(ETH, BTC, UNI, LINK, MATIC, AXS)在50日均线上方的比例，指标值越接近1代表趋势越强，反之越接近-1代表整体市场越弱。

![过去一个月的走势图](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/Candle_MA50_Breadth_Vol_Month.png?raw=true)
过去一个月有多次上下穿均线的信号，目前行情属于较弱的下降趋势中。

### 3. Volatility Status

![过去一周的走势图](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/Candle_MA50_Breadth_Vol_Week.png?raw=true)
过去一周的市场波动率处于中等较大的位置，而今年从6月后波动率已经接近半年没有持续放大，接下来时间需要继续观察波动率是否会持续放大。

### 4. Correlation Status

![币币间相关性](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/corr.png?raw=true)

市场币币间的相关性代表目前投资者、投机客与散户的行为是否具有一致性，而往往在大波动与大行情前相关性会极高，由图可见，ETH与BTC在过去一周的相关性极高，而ETH对其他几个币的平均相关性也偏高，目前适合谨慎观望。

### 5. Volume Profile

![](https://github.com/ChannelCMT/uniV3_Strategy/blob/main/TickVolume.png?raw=true)
根据过去的成交量分布可见，过去一周交易量最大的价格区间为4025-4075，第二大的区间为3800-3850，如果价格突破在3800-3850以下，行情有可能进一步下跌，然而如果行情能站稳在4075以上就可以根据信号准备建池，提供流动性。

## Impermanent Loss of USDT Standard
### 1. Down Trend Risk
在下跌趋势中会空仓规避下跌带来的美金损失，下一阶段将使用链上杠杆衍生品对冲，确保在下跌中也能收取UNI_V3交易手续费。
### 2. Volatility
目前在下跌趋势中，波动率在阶段性放大，需要等待波动收敛后或趋势恢复上升后再建池。
### 3. Gas Fee
ETH在12.3-12.10价格较其他币强势，多次触发建池信号，Gas Fee会根据建池的次数收取固定的费用，因此规模越大Gas Fee 占比越低。
### 4. Spread
目前设计了根据时间间隔与追踪中心化交易所价格变动的算法下单，避免大规模金额进场影响价格，降低滑点与隐藏暴露买入意图。

## USDT Standard Pool Percentage:
1. USDC/ETH： 0%
2. WBTC/ETH： 0%
3. USDC/USDT： 100%

## 提供流动性的合适的时机
### 1. 市场发生恐慌后，观察波动率指标的收敛建池
巴菲特的经典语录：在别人恐惧时我贪婪，在别人贪婪时我恐惧
而CHI策略会在别人恐惧后，市场趋向理性时在开始建池进场，根据目前数据来看，并未产生较大的恐慌，链上锁仓量TVL也只是发生了小幅的调整，但整体市场处于弱势，需要继续观察等待市场的变化。
### 2. 上升趋势的开始，观察Breadth趋势强弱指标建池
目前相关性较高，并且大多数的币都处于下降趋势，需要继续等待市场回暖后买入建池。
