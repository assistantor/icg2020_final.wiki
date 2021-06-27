# 語言設定

遊戲內設置了三種語言：

1. English
2. Chinese-Td
3. Japanese

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Start.png)

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Ending_1.png)

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Ending_Jp.png)

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Game_Ending_En.png)

其中，由於若未指定字型則無法正常顯示中、日文，故另使用GenYoGothic字型。

### 跨場景傳遞語言設定

透過PlayerPrefs之SetInt及GetInt完成。

* 固定訊息：
讀取新場景時，便透過Tag (En, Cn-Td, Jp)將對應語言設置為enabled。

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Language_Setting_1.png)


* [事件](https://github.com/assistantor/icg2020_final/wiki/Event-and-Interaction)訊息：
在Script內根據語言進行調整。


***
> [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Language-Setting#語言設定)
> 
> 撰寫人： 陳皇佐