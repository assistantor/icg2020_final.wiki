# 介面

<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uiscene.png" width="500" height="280"/>  

## 計分板

位於左上角，計分機制詳見 [Event and Interaction](https://github.com/assistantor/icg2020_final/wiki/Event-and-Interaction)。


## 倒數器

位於中上，根據初始設置的遊戲時間開始倒數。


## 導航地圖

位於右上，範圍涵蓋整個城市的地圖，紅標為玩家，黃標為目標食物地。  
  
<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uieatfood.gif" width="500" height="270"/>  
<img src="https://github.com/r09521516/icg2021_final/blob/0fa35bcc98d544a45ff1014c03029ae266a5a7da/gif/uimappoint.gif" width="190" height="270"/>  
  
### * 標示  
> 設置於玩家/目標食物正上方高空處  
> Mesh Renderer  
> Remove collider  
> Turn off visibility in Scene (Optional)  
> Add new layer -> "MapPoint"  
> Turn off Culling Mask of "MapPoint" in "FreeCamera", "DrivingCamera", "TracingCamera"
> "MapPoint" only shows in "MapCamera"  
  
<img src="https://github.com/r09521516/icg2021_final/blob/384c738c1ba349691c126019616867939439af6b/gif/mappointlayer.png" width="330" height="300"/>  
<img src="https://github.com/r09521516/icg2021_final/blob/384c738c1ba349691c126019616867939439af6b/gif/mappointcull.png" width="330" height="300"/> 

## 文字導覽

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


## 訊息介面

位於下方，顯示特殊事件要求。  

***
  
>  [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Message-and-UI#介面)
>   
>> 撰寫人：許苡蕾、陳皇佐
 
