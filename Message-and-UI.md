# 介面總覽

### 當遊戲開始時 V_1：
<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uiscene.png" width="500" height="280"/>  

### 當遊戲開始時 V_2：
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Start.png" width="500" height="280"/>  

### 遊戲進行時：
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_ing.png" width="500" height="280"/>  

### 遊戲暫停時：
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Pause.png" width="500" height="280"/>  

### 遊戲結算時：

根據有無刷新紀錄分為兩種

##### 一般結算
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Ending_2.png" width="500" height="280"/>  

##### 刷新紀錄
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Ending_1.png" width="500" height="280"/>  

一共分為四層介面：

1. 開始介面，僅在遊戲開始時開啟，說明遊戲規則、操作方式等，關閉後不再開啟。
2. 遊戲介面，在遊戲結束時關閉，反饋即時遊戲訊息。
3. 暫停介面，暫停遊戲時開啟，遊戲再開時關閉，暫停遊戲，並提供重新開始，返回標題介面功能。
4. 結算介面，在遊戲結束時開啟，進行遊戲結算，並提供並提供重新開始，返回標題介面功能。

※　介面排序設定：4. > 1. > 3. > 2.

## 遊戲介面說明

<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Start%20_2.png" width="642" height="422"/>  

藍色標記為Event相關，主要負責遊戲訊息可視化。觸發機制詳見[Event and Interaction](https://github.com/assistantor/icg2020_final/wiki/Event-and-Interaction)

其中，除標記5為開始介面之外，其餘皆屬於遊戲介面。


### 1. 計分板 

位於左上角，呈現即時分數。

### 2. 外送倒數器

位於中上偏左，倒數器左側，根據設置的外送時限進行倒數。

### 3. 倒數器

位於中上，倒數器左側，根據設置的遊戲時長進行倒數。
觸發黃金蘿蔔將延長遊戲30秒。

### 4. 小地圖

位於右上，從俯視視角提供玩家周遭環境情況，紅標為玩家，黃標為目標食物地等，外送起點、目的地亦會呈現於此。
若是於設定中關閉則不會顯示。

### 5. 遊戲說明

僅在遊戲開始時啟動，拖曳進行瀏覽。按下關閉後遊戲即開始。

說明遊戲規側和操控方式。

<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uiscroll.gif" width="500" height="280"/>  
  
> Info Canvas
> * Panel
>> Scroll View
>>> Viewpoint  
>>> Scrollbar Vertical  
> * Close Bottom  
>> On Click -> Close Info Canvas

<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uiinfo.png" width="290" height="200"/>


### 6. 訊息欄

位於下方，即時呈現訊息的地方。

### 7. 即時訊息

宣告特殊事件，如外送相關，特定剩餘時間，觸發黃金蘿蔔及意外翻車。

### 8. 即時距離

即時呈現玩家至外送起點或目的地之距離。


### 大地圖

按下M進行展開/關閉。顯示整個城市的地圖，地圖上紅標為玩家，黃標為目標食物地等，外送起點、目的地亦會呈現於此。

* 地圖戳記 (MapPoint)
  
<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uieatfood.gif" width="500" height="270"/>  
<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uimappoint.gif" width="190" height="270"/>  
  
設置於 玩家/目標食物/外送起點或目的地 之正上方高空處。

其中 目標食物/外送起點或目的地 ，分為兩層進行設置。將一層設於MapPoint，僅呈現在大地圖上。另一層不做特殊設定，使其在小地圖也能呈現。

如此調整讓兩個比例不同的地圖上能以相應的大小呈現。

> Mesh Renderer  
> Remove collider  
> Turn off visibility in Scene (Optional)  
> Add new layer -> "MapPoint"  
> Turn off Culling Mask of "MapPoint" in "FreeCamera", "DrivingCamera", "TracingCamera"
> "MapPoint" only shows in "MapCamera"  
  
<img src="https://github.com/r09521516/icg2021_final/blob/384c738c1ba349691c126019616867939439af6b/gif/mappointlayer.png" width="330" height="300"/>  
<img src="https://github.com/r09521516/icg2021_final/blob/384c738c1ba349691c126019616867939439af6b/gif/mappointcull.png" width="330" height="300"/> 

### 其他
暫停介面及結算介面之Button如字面所示。
* 暫停介面
> Resume　→　繼續遊戲
> 
> Restart　→　本局重新開始
> 
> Back to title　→　返回標題介面
* 結算介面
> Back to title　→　返回標題介面
> 
> Try again　→　再玩一次

***
  
>  [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Message-and-UI#介面總覽)
>   
>> 撰寫人：許苡蕾、陳皇佐
 
