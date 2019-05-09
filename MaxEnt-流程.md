
1. SDM 針對 2010-2019期間紀錄

2. 適用的環境因子(比照SDM 2018):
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
