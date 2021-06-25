# 地圖設計


### 環境  
  
<img src="https://github.com/r09521516/icg2021_final/blob/4eb2157f72c7256e5c78882b533f1c308cfe2808/gif/city.gif" width="600" height="280"/>     
 
> 透過Mapbox下載地圖，使用內建package的模擬真實城市景觀作為基本設定。  
> * 設置經緯度呈現位置於舊金山(37.784179,-122.401583)
> * 地表和建築物設置Mesh Collider以及NavMesh
> * 增加邊界，防止出界墜落
  
<img src="https://github.com/r09521516/icg2021_final/blob/4eb2157f72c7256e5c78882b533f1c308cfe2808/gif/citytop.png" width="400" height="400"/>  
<img src="https://github.com/r09521516/icg2021_final/blob/4eb2157f72c7256e5c78882b533f1c308cfe2808/gif/cityside.png" width="800" height="130"/>
<img src="https://github.com/r09521516/icg2021_final/blob/4eb2157f72c7256e5c78882b533f1c308cfe2808/gif/citycorner.png" width="800" height="120"/>
  
   
***

### 人物  

<img src="https://github.com/r09521516/icg2021_final/blob/e47ae85287b1ee02b6071d5545cdabbe49c6b064/gif/man.png" width="150" height="200"/> 
  
> Man
> * Box Collider
> * Rigidbody (use gravity)
> * Mesh Renderer
> * Nav Mesh Agent
> * 避開建築物範圍隨機產生
> * 隨機遊走，形成路上障礙物

<img src="https://github.com/r09521516/icg2021_final/blob/e47ae85287b1ee02b6071d5545cdabbe49c6b064/gif/man.gif" width="600" height="440"/>  
    
***
   
### 玩家模型 
 
<img src="https://github.com/r09521516/icg2021_final/blob/5050a3653e4832c0a1721284c81d1be844c61acf/gif/player.gif" width="210" height="200"/>    
  
> Player
> * [Player Control](https://github.com/assistantor/icg2020_final/wiki/Player-and-Camera-Control)
> * Box Collider
> * Rigidbody (use gravity)
> * Mesh Renderer
  
***
  
### 食物模型 
 
<img src="https://github.com/r09521516/icg2021_final/blob/5050a3653e4832c0a1721284c81d1be844c61acf/gif/carrot.gif" width="150" height="200"/>  
  
> Carrot
> * Entity  
> * Box Collider
> * Rigidbody (use gravity)
> * Mesh Renderer

***
  
>  [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Map-Design#地圖設計)
>  
>> 地圖來源：[Mapbox - Map for Unity](https://www.mapbox.com/unity)  
>> 地圖設置：許苡蕾  
>> 撰寫人：許苡蕾  