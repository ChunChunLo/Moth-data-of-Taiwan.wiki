# 資料來源  
**Moth data :** EnjoyMothforPBI20180809.xlsx  >>>190028筆紀錄  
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

