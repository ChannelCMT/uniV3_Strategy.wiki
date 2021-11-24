# Process of uniV3 chi strategy

## 1. Status

Check account status


```
{
    "account": "2",
    "type": "status",
}
```

return

```
2021-11-24 01:42:32,480 | WARNING | [tWETH] 32.8899354806449
2021-11-24 01:42:32,480 | WARNING | [tUSDC] 59621.079660748415
2021-11-24 01:42:33,312 | WARNING | [POSITION 0] tick=[78720, 88320] price=[2621.773893, 6846.948992] L=0 tWETH=0.0 tUSDC=0.0
```

## 2. TWAP

```
{
    "account": "2", 
    "type": "twap",
    "params": {
        "token_in": "tUSDC", //swap时需要卖出的币 
        "qty": 10000, // 需要卖出的数量(Center EX)
        "price_limit": 4300, // 可以接受的卖出的最差价格(Center EX)
        "batch": 0, // 单次卖出量(0表示一次全部卖出)
        "duration": 60, // 批量操作间隔，default：60s
        "interval": 60, // 合约参数，default: 60s
        "slippageTolerance": 500 //最大滑点，可选：500(0.05%), 3000(0.3%), 10000(1%)。 低滑点可能导致合约调用失败。

    }
}
```