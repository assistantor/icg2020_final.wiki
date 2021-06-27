# 事件與互動機制

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Structure.png)

***

## 開始介面

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/final_start_menu_event.png)

主要透過UI介面反饋。



## 遊戲介面

### Script之間

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/final_gaming_event.png)

* Game Event: 傳遞遊戲狀態。
* Message Event: 傳遞遊戲訊息。
* Score Event: 傳遞遊戲分數。

### Script與UI之間

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/final_gaming_event_2.png)

### Collision, Trigger判定

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/final_gaming_event_3.png)

## 互動及設定

#### 1. 物件
* 地圖

　　透過Mapbox生成，掛有Collider。並透過Unity內建Navigation作為行人移動區域。

* 蘿蔔

　　設定於PlayerControl內，透過InvokeRepeating在事件GameStart發生5秒後生成第一個蘿蔔，其後根據設定之遊戲間隔不斷生成直至遊戲結束。

　　生成範圍指定為以玩家為中心之200*200之矩形範圍，並不超出地圖邊界，最後判斷該生成點位是否會與地圖衝突，滿足所有條件後生成。

　　當玩家與蘿蔔距離超過175單位後，Destroy自身並以上述範圍重新生成一個新的蘿蔔。

　　每個蘿蔔給予20分。

※遊戲暫停時蘿蔔停止生成。
* 黃金蘿蔔

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Golden_Carrot.png)

　　若在選單中勾選黃金蘿蔔(Special Carrot)，則在生成蘿蔔時機率以(4%)生成，觸發黃金蘿蔔後給予額外遊戲時間30秒，並在15秒內將蘿蔔生成速率變為每秒生成1個。

　　每個黃金蘿蔔給予50分。

　　除上述及給予分數不同之外，其餘特性與蘿蔔相同。

* 行人

　　進入遊戲後即生成，在ManEntity掛有Agent使其在地圖上遊走，在InteractableEntity標記是否為互動對象。當其為互動對象時，與其距離4單位以內時自動互動，並定義其具有以下行為模式(避開人群及避開玩家成效不彰...)：

　　與行人碰撞扣5分。

a. 互動對象：
> 接單時出發點不會移動，送單時目的地不會移動

　　當該行人被RequestCenter指派為外送之出發點/目的地，同時為下一個互動對象時，會在原地停下等待玩家。

b. 避開玩家：
> 當與玩家(車輛)距離太近時，自動遠離車輛

　　定義理想位置為與玩家之反向走指定距離。先以自身為圓心，指定距離為半徑Random一點位，當該點位與理想位置相距在指定距離內並可行走，則往該點位移動。

※時常因Random不到符合要求之點位，導致行人維持朝向原目的地。

c. 避開人群：
> 當行人與另一位行人距離太近時，自動遠離行人

　　透過Physics之OverlapSphere尋找指定距離內是否存在其他行人，若存在其他行人，則定義理想位置為與距離自身最近之行人之反向走指定距離。以自身為圓心，指定距離為半徑Random一點位，當該點位與理想位置相距在指定距離內並可行走，則往該點位移動。

※時常因Random不到符合要求之點位，導致行人維持朝向原目的地。

d. 四處遊走：
> 當行人不符合上述三種情況時，在四處隨意遊走

#### 2. 外送

　　於RequestCenter內Random出每次外送之起訖目標行人及外送單號，委任RequestEntity判定外送進行。

　　當該行人為下一個互動對象時，生成圖樣輔助告知。

　　外送時間根據設定(90秒、120秒、150秒)，完成一單給予150分 + 3 * 該次外送剩餘秒數，失敗則扣除50分。

出發點圖樣：

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Hightlight_4.png)

目的地圖樣：

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Hightlight_2.png)

#### 3. 分數系統

* 以下行為給予加分：

a. 完成外送給予 (150 + 3 * 該次外送剩餘秒數) 分。

b. 每個蘿蔔給予 20 分。

c. 每個黃金蘿蔔給予 50 分。

* 以下行為進行扣分：

a. 未完成外送扣除 50 分。

b. 與行人碰撞扣除 5 分。

c. 意外翻車扣除 10 分。(翻車後3秒復位)

#### 4. 遊戲暫停

　　在相應之Script內以boolean值isGameStarted紀錄遊戲。

* 遊戲進行中按下Esc可暫停遊戲，暫停遊戲影響以下物件、事件：

a. 遊戲時間： 計時停止。遊戲繼續後重啟。

b. 外送時間： 計時停止。遊戲繼續後重啟。

c. 行人： 停在原地。遊戲繼續後重新設定目的地。

d. 蘿蔔： 暫停生成。遊戲繼續後重新按照生成速率生成(重新倒數)。

e. 玩家： 停止移動、僅接收Esc指令(遊戲繼續)。遊戲繼續後恢復。

#### 5. 遊戲結束

　　在相應之Script內以boolean值isGameOvered紀錄。

* 當遊戲時間歸零後遊戲結束，影響以下物件、事件。

a. 遊戲介面： 停止計分。

b. 行人： Destroy。

c. 蘿蔔： 停止生成。

d. 外送： 不再指派外送。

***
  
>  [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Event-and-Interaction#事件與互動機制)
>   
>> 撰寫人：許苡蕾、陳皇佐
