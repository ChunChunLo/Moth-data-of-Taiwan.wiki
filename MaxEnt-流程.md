
1. SDM 針對 2010-2019期間物種紀錄 (處理流程請參閱 [MaxEnt 物種資料](https://github.com/ChunChunLo/Moth-data-of-Taiwan/wiki/MaxEnt-%E7%89%A9%E7%A8%AE%E8%B3%87%E6%96%99))

2. 適用的環境因子(請參閱 [MaxEnt 環境資料](https://github.com/ChunChunLo/Moth-data-of-Taiwan/wiki/MaxEnt-%E7%92%B0%E5%A2%83%E8%B3%87%E6%96%99)):
   * 氣候因子
   * 地形因子
   * 土地覆蓋因子
   * 其他人文地理因子

3. 生活史階段分成 All / Adult / Larva 分開建模， 以利比較差異
---

## SDM 流程

### 01_Species data preparation  
1. Divided into All / Adult / Larva  
2. Extract data after 2010  
3. Distributed in range of TWD97_121 (120~122)  

### 02_Construct MaxEnt model  
4. Remove species less than 30 grid  
    
|Stage |     N|  
|:-----|-----:|  
|All   |   586|  
|Adult |   544|  
|Larva |    94| 
 
5. Run SDM
```
    # MaxEnt arguments
    maxent_args <- c(
        "responsecurves=false",
        "outputfiletype=asc",
        "randomseed=true",
        "askoverwrite=false",
        "randomtestpoints=20",
        "replicates=100",
        "replicatetype=subsample",
        "writebackgroundpredictions=true",
        "outputgrids=false",
        "appendtoresultsfile=true"
        )
```
