# 資料來源  
**Moth data :** EnjoyMothforPBI20180809.xlsx  
    >>>190028筆紀錄  
**Moth list :** Moth checklist.xlsx  
**Grid :** 台灣本島以及離島澎金馬(含東沙) 1 km^2^ 陸域網格 (g1km_epsg4326)  


# 資料庫現況  
* 資料清理  
    1. 對照物種資訊：  
            將蛾類資料庫對上蛾類名錄，僅保留已鑑定之紀錄(鑑定至種)  
                >>> 98918筆紀錄  
    2. 刪除跳海點位:  
            將紀錄套入台灣 1 km^2^ 陸域網格  
            >>> 無紀錄跳海  
    3. 匯入網格  
            spatial join 網格，將紀錄套入網格編號  


# 時空間尺度
## 時間尺度
**All stage 時間尺度變化**
生活史階段包含： 1-成蟲、2-幼蟲、4-蛹、3-卵、NA
![](https://i.imgur.com/77Dkpsn.png)


Adult 包含：1-成蟲
Larva 包含：2-幼蟲、4-蛹、3-卵
![](https://i.imgur.com/tjmZ0E8.png)

**各階段時間尺度變化**
![](https://i.imgur.com/hRpnXTO.png)

## 空間尺度
**All stage 空間尺度變化**
生活史階段包含： 1-成蟲、2-幼蟲、4-蛹、3-卵、NA
* 紀錄分布![](https://i.imgur.com/NlHQViQ.png)
* 物種分布![](https://i.imgur.com/xIdexte.png)

Adult 包含：1-成蟲
* Adult 紀錄分布![](https://i.imgur.com/fW6xvdI.png)
* Adult 物種分布![](https://i.imgur.com/wtRfBHX.png)
Larva 包含：2-幼蟲、4-蛹、3-卵
* Larva 紀錄分布![](https://i.imgur.com/JKXMJ9S.png)
* Larva 物種分布![](https://i.imgur.com/1dDvIaQ.png)


---

1. SDM 針對 2010-2019期間紀錄

2. 適用的環境因子：比照舊有SDM

3. 生活史階段分成 All / Adult / Larva 分開建模， 以利比較差異
---

## SDM 流程

### 01_Species data preparation  
1. Divided into All / Adult / Larva  
3. Extract data after 2010  
4. Distributed in range of TWD97_121 (120~122)  

### 02_Construct MaxEnt model  
5. Remove species less than 30 grid  
    |Stage |     N|  
    |:-----|-----:|  
    |All   |   586|  
    |Adult |   544|  
    |Larva |    94|  
6. Run SDM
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
