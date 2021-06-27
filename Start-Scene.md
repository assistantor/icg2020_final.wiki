# 標題介面 (Title)

背景來自模型截圖。標題字樣來自字體Bauhaus 93與文字藝術師。

### Start menu
  
<img src="https://github.com/r09521516/icg2021_final/blob/70cca030a7bcb514cafaa54cecc865369f57102e/gif/newui.png" width="540" height="320"/> 
  
> * Start (button)
>> Start game scene
>>
>> 開始遊戲
> * Setting (button)
>> Go to setting menu  
>> 
>> 打開設定介面
> * Language (dropdown)    
>> Change English / Chinese-Td / Japanese
>>
>> 調整遊戲語言

<img src="https://github.com/r09521516/icg2021_final/blob/6082fbfe8cf62857bf80dae0362d31b3e9e8a500/gif/newuistart.gif" width="540" height="320"/> 

### Setting menu

* V_1
<img src="https://github.com/r09521516/icg2021_final/blob/70cca030a7bcb514cafaa54cecc865369f57102e/gif/newuisetting.gif" width="540" height="320"/>

* V_2
<img src="https://github.com/assistantor/icg2020_final/blob/master/screenshot/SettingMenu.png" width="540" height="320"/>

> * Game Time (Scrollbar)  
>> Set the game time length. 300s/ 600s/ 900s
>>
>> On Value Changed -> Set game time
>>
>> 三段式調整遊戲時間。
>
> * Request Time (Scrollbar)
>> Set the request time length. 90s/ 120s/ 150s
>> 
>> On Value Changed -> Set request time
>>
>> 三段式調整外送時限。

> * Generate Rate (Scrollbar)
>> Set the frequency of carrot generating. 12s/ 15s/ 20s/ 25s/ 30s
>>
>> On Value Changed -> Set speed of carrot production  
>>
>> 五段式調整蘿蔔生成速率

> * Special Carrot (Toggle)
>> Set whether to generate special carrots.
>>
>> On Value Changed -> Set game case  
>>
>> 勾選開啟黃金蘿蔔

> * Mini Map (Toggle)
>> Set whether to Open the Mini Map.
>>
>> On Value Changed -> Set game case  
>>
>> 勾選開啟小地圖。

> * Reset High Score (Button)
>> Reset highest score to 0 pt.
>>
>> On Click -> Reset highest score  
>>
>> 重設最高分。

> * Back (Button)
>> Back to title
>>   
>> On Click -> Back to start menu
>>
>> 回到標題。
  
<img src="https://github.com/r09521516/icg2021_final/blob/6082fbfe8cf62857bf80dae0362d31b3e9e8a500/gif/newuilang.gif" width="540" height="320"/>

* 設定透過PlayerPrefs之GetInt及Set進行跨場景之傳遞、記錄，遊戲結束返回主畫面後亦不需重新調整。

#### 畫面縮放調整
透過Canvas Scaler內之參數UI Scale Mode設定為Scale With Screen Size。

### * 遊戲介面 --> [Message and UI](https://github.com/assistantor/icg2020_final/wiki/Message-and-UI)

## 程式碼

```
public class StartMenuUI : MonoBehaviour
{
    [SerializeField] GameObject startMenu;
    [SerializeField] GameObject settingMenu;

    int gameTime = 600;
    int requestTime = 600;
    int isCaseOn = 1;
    int language = 0; // 0: Eng, 1: Cn-Td, 2: Jp
    int carrotGenerateRate = 15;
    int isMiniMapOn = 1;
    int highScore;
    GameObject[] EnText;
    GameObject[] CnTdText;
    GameObject[] JpText;

    [SerializeField] Text m_TimeText;
    [SerializeField] Text m_RequestTimeText;
    [SerializeField] Text m_Rate;
    [SerializeField] Text m_HighScore;

    [SerializeField] Scrollbar m_GameTime;
    [SerializeField] Scrollbar m_GenerateRate;
    [SerializeField] Scrollbar m_RequestTime;
    [SerializeField] Toggle m_SpecialCase;
    [SerializeField] Toggle m_MiniMap;
    [SerializeField] Dropdown m_Language;

    private void Awake()
    {
        EnText = GameObject.FindGameObjectsWithTag("En");
        CnTdText = GameObject.FindGameObjectsWithTag("Cn-Td");
        JpText = GameObject.FindGameObjectsWithTag("Jp");
        gameTime = PlayerPrefs.GetInt("Game time", 600);
        requestTime = PlayerPrefs.GetInt("Request time", 90);
        isCaseOn = PlayerPrefs.GetInt("Special Case", 1);
        language = PlayerPrefs.GetInt("Language", 0);
        carrotGenerateRate = PlayerPrefs.GetInt("Carrot Generate Rate", 15);
        isMiniMapOn = PlayerPrefs.GetInt("Mini Map", 1);
        highScore = PlayerPrefs.GetInt("High Score", 0);
        ShowHighScore();
        PreSetting();
    }

    void PreSetting()
    {
        // Game Time
        if (gameTime == 300)
        {
            Debug.Log("preset time: 300s");
            m_GameTime.value = 0;
        }
        else if (gameTime == 600)
        {
            Debug.Log("preset time: 600s");
            m_GameTime.value = 0.5f;
        }
        else if (gameTime == 900)
        {
            Debug.Log("preset time: 900s");
            m_GameTime.value = 1;
        }
        m_TimeText.text = gameTime + " s";

        // Mini Map
        if (isMiniMapOn == 1)
        {
            Debug.Log("preset mini map: On");
            m_MiniMap.isOn = true;
        }
        else if (isMiniMapOn == 0)
        {
            Debug.Log("preset mini map: Off");
            m_MiniMap.isOn = false;
        }
        // Carrot Generate Rate
        if (carrotGenerateRate == 12)
        {
            Debug.Log("preset generate rate: 12");
            m_GenerateRate.value = 0;
        }
        else if (carrotGenerateRate == 15)
        {
            Debug.Log("preset generate rate: 15");
            m_GenerateRate.value = 0.25f;
        }
        else if (carrotGenerateRate == 20)
        {
            Debug.Log("preset generate rate: 20");
            m_GenerateRate.value = 0.5f;
        }
        else if (carrotGenerateRate == 25)
        {
            Debug.Log("preset generate rate: 25");
            m_GenerateRate.value = 0.75f;
        }
        else if (carrotGenerateRate == 30)
        {
            Debug.Log("preset generate rate: 30");
            m_GenerateRate.value = 1f;
        }
        m_Rate.text = carrotGenerateRate + " s";
        // Special Case 
        if (isCaseOn == 1)
        {
            Debug.Log("preset special case: On");
            m_SpecialCase.isOn = true;
        }
        else if (isCaseOn == 0)
        {
            Debug.Log("preset special case: Off");
            m_SpecialCase.isOn = false;
        }
        // Request Time
        if (requestTime == 90)
        {
            Debug.Log("preset request time: 90s");
            m_RequestTime.value = 0;
        }
        else if (requestTime == 120)
        {
            Debug.Log("preset request time: 120s");
            m_RequestTime.value = 0.5f;
        }
        else if (requestTime == 150)
        {
            Debug.Log("preset request time: 150s");
            m_RequestTime.value = 1f;
        }
        m_RequestTimeText.text = requestTime + " s";
        // Language
        if (language == 0)
        {
            m_Language.value = 0;
            Debug.Log("preset language: En");
        }else if (language == 1)
        {
            m_Language.value = 1;
            LanguageSetter(0, 1);
            Debug.Log("preset language: Cn-Td");
        }else if(language == 2)
        {
            m_Language.value = 2;
            LanguageSetter(0, 2);
            Debug.Log("preset language: Jp");
        }
    }

    public void GameStart()
    {
        PlayerPrefs.SetInt("Game time", gameTime);
        PlayerPrefs.SetInt("Special Case", isCaseOn);
        PlayerPrefs.SetInt("Language", language);
        PlayerPrefs.SetInt("Carrot Generate Rate", carrotGenerateRate);
        PlayerPrefs.SetInt("Mini Map", isMiniMapOn);
        PlayerPrefs.SetInt("Request time", requestTime);
        SceneManager.LoadScene(1);
    }

    public void GameSetting()
    {
        startMenu.GetComponent<Canvas>().enabled = false;
        settingMenu.GetComponent<Canvas>().enabled = true;
    }

    public void SetGameTime(System.Single time)
    {
        if(time == 0)
        {
            Debug.Log("time: 300s");
            gameTime = 300;
        }else if (time == 0.5)
        {
            Debug.Log("time: 600s");
            gameTime = 600;
        }else if (time == 1)
        {
            Debug.Log("time: 900s");
            gameTime = 900;
        }
        m_TimeText.text = gameTime + " s";
    }
    public void SetReuestTime(System.Single time)
    {
        if(time == 0)
        {
            Debug.Log("time: 90s");
            requestTime = 90;
        }else if (time == 0.5)
        {
            Debug.Log("time: 120s");
            requestTime = 120;
        }else if (time == 1)
        {
            Debug.Log("time: 150s");
            requestTime = 150;
        }
        m_RequestTimeText.text = requestTime + " s";
    }
    public void SetMiniMap(System.Boolean ico)
    {
        if (ico == true)
        {
            isMiniMapOn = 1;
            Debug.Log("mini map: " + ico);
        }
        else if (ico == false)
        {
            isMiniMapOn = 0;
            Debug.Log("mini map: " + ico);
        }
    }

    public void SetGameCarrotGenerateRate(System.Single time)
    {
        if (time == 0)
        {
            Debug.Log("12");
            carrotGenerateRate = 12;
        }
        else if (time == 0.25)
        {
            Debug.Log("15");
            carrotGenerateRate = 15;
        }
        else if (time == 0.5)
        {
            Debug.Log("20");
            carrotGenerateRate = 20;
        }
        else if (time == 0.75)
        {
            Debug.Log("25");
            carrotGenerateRate = 25;
        }
        else if (time == 1)
        {
            Debug.Log("30");
            carrotGenerateRate = 30;
        }
        m_Rate.text = carrotGenerateRate + " s";

    }

    public void SetGameCase(System.Boolean ico)
    {
        if(ico == true)
        {
            isCaseOn = 1;
            Debug.Log("special carrot: " + ico);
        }else if(ico == false)
        {
            isCaseOn = 0;
            Debug.Log("special carrot: " + ico);
        }
        
    }

    public void SetLanguage(int lanLabel)
    {
        if (language == lanLabel)
            return;
        LanguageSetter(language, lanLabel);
        language = lanLabel;
    }

    void LanguageSetter(int oldLabel, int newLabel)
    {
        switch (oldLabel)
        {
            case 0:
                foreach (var e in EnText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                break;
            case 1:
                foreach (var e in CnTdText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                break;
            case 2:
                foreach (var e in JpText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                break;
            default:
                break;
        }
        Debug.Log("check");
        switch (newLabel)
        {
            case 0:
                foreach (var e in EnText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                break;
            case 1:
                foreach (var e in CnTdText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                break;
            case 2:
                foreach (var e in JpText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                break;
            default:
                break;
        }
    }

    public void SetToStartMenu()
    {
        settingMenu.GetComponent<Canvas>().enabled = false;
        startMenu.GetComponent<Canvas>().enabled = true;
    }

    public void ResetHighScore()
    {
        PlayerPrefs.SetInt("High Score", 0);
        highScore = 0;
        ShowHighScore();
    }
    void ShowHighScore()
    {
        m_HighScore.text = highScore + " pts";
    }
}
```

***
  
>  [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Start-Scene#開始介面)
>   
>> 介面設計：陳皇佐  
>> 撰寫人：許苡蕾、陳皇佐