# 程式碼

* 本頁面僅貼上除Mapbox外各Script之程式碼。

![](https://github.com/assistantor/icg2020_final/blob/master/screenshot/Structure.png)

> ### Start Scene
>> * [StartGameUI](https://github.com/assistantor/icg2020_final/wiki/Code#StartGameUI)
>
> ### Game Scene
>> ##### System & UI
>>> * [CityGame](https://github.com/assistantor/icg2020_final/wiki/Code#CityGame)
>>> * [CityGameScene](https://github.com/assistantor/icg2020_final/wiki/Code#CityGameScene)
>>> * [GameUI](https://github.com/assistantor/icg2020_final/wiki/Code#GameUI)
>>> * [Timer](https://github.com/assistantor/icg2020_final/wiki/Code#Timer)
>> 
>> [PlayerControl](https://github.com/assistantor/icg2020_final/wiki/Code#PlayerControl)
>> ##### Entity
>>> * [PrimitivesGenerator](https://github.com/assistantor/icg2020_final/wiki/Code#PrimitivesGenerator)
>>> * [ManEntity](https://github.com/assistantor/icg2020_final/wiki/Code#ManEntity)
>>> * [InteractableEntity](https://github.com/assistantor/icg2020_final/wiki/Code#InteractableEntity)
>>> * [FoodEntity](https://github.com/assistantor/icg2020_final/wiki/Code#FoodEntity)
>> ##### Request
>>> * [RequestCenter](https://github.com/assistantor/icg2020_final/wiki/Code#RequestCenter)
>>> * [RequestEntity](https://github.com/assistantor/icg2020_final/wiki/Code#RequestEntity)
>> ##### Camera
>>> * [CameraEntity](https://github.com/assistantor/icg2020_final/wiki/Code#CameraEntity)
>>> * [TracingCameraEntity](https://github.com/assistantor/icg2020_final/wiki/Code#TracingCameraEntity)

***

## Start Scene

##### StartGameUI

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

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

## Game Scene

### System & UI

##### CityGame

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CityGame : MonoBehaviour
{
    [SerializeField] Camera[] m_Cameras = new Camera[3];

    CameraEntity m_ActiveCamera;
    public CameraEntity ActiveCamera { get { return m_ActiveCamera; } }

    public void SetActiveCamera(int index)
    {
        for(int i = 0; i < m_Cameras.Length; i++)
        {
            m_Cameras[i].enabled = i == index;
            m_Cameras[i].GetComponent<AudioListener>().enabled = i == index;
        }
        m_ActiveCamera = m_Cameras[index].GetComponent<CameraEntity>();
    }

    PrimitivesGenerator m_Generator;
    public PrimitivesGenerator Generator { get { return m_Generator; } }

    public void GenerateObject(int number)
    {
        m_Generator = new PrimitivesGenerator(number, number + 10, 100);
    }
}
```

##### CityGameScene

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CityGameScene : MonoBehaviour
{
    [SerializeField] CityGame m_Game;
    [SerializeField] Camera m_MiniMap;
    int cameraIndex = 0;
    int isMiniMapOn;
    public CityGame Game { get { return m_Game; } }

    void Awake()
    {
        m_Game.GenerateObject(30);
    }
    public void GameStart()
    {
        cameraIndex = 1;
        m_Game.SetActiveCamera(1);
        m_MiniMap.enabled = false;
        if (isMiniMapOn == 1)
        {
            Debug.Log("minimap on");
            m_MiniMap.enabled = true;
        }

    }
    private void Start()
    {
        m_Game.SetActiveCamera(0);
        isMiniMapOn = PlayerPrefs.GetInt("Mini Map", 1);
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            // Select camera 1
            cameraIndex = 0;
            m_Game.SetActiveCamera(cameraIndex);
        }
        else if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            // Select camera 2
            cameraIndex = 1;
            m_Game.SetActiveCamera(cameraIndex);
        }
        else if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            // Select camera 3
            cameraIndex = 2;
            m_Game.SetActiveCamera(cameraIndex);
        }
    }

    private void FixedUpdate()
    {
        // Control camera
        if (cameraIndex == 0)
        {
            // camera 1 (free camera)
            if (Input.GetKey(KeyCode.Q))
            {
                m_Game.ActiveCamera.CameraMove("upward");
            }
            else if (Input.GetKey(KeyCode.E))
            {
                m_Game.ActiveCamera.CameraMove("downward");
            }
            if (Input.GetKey(KeyCode.W))
            {
                m_Game.ActiveCamera.CameraMove("forward");
            }
            else if (Input.GetKey(KeyCode.S))
            {
                m_Game.ActiveCamera.CameraMove("backward");
            }
            if (Input.GetKey(KeyCode.A))
            {
                m_Game.ActiveCamera.CameraMove("leftward");
            }
            else if (Input.GetKey(KeyCode.D))
            {
                m_Game.ActiveCamera.CameraMove("rightward");
            }
            if (Input.GetKeyDown(KeyCode.Mouse0))
            {
                m_Game.ActiveCamera.CameraRotate("freeReset");
            }
            else if (Input.GetKey(KeyCode.Mouse0))
            {
                m_Game.ActiveCamera.CameraRotate("freeControl");
            }
        }
    }

}
```

##### GameUI

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class GameUI : MonoBehaviour
{
    [SerializeField] Timer m_Timer;
    [SerializeField] RequestCenter m_RequestCenter;
    [SerializeField] Text m_MainMessage;
    [SerializeField] Text m_Distance;
    [SerializeField] Text m_Scoreboard;

    [SerializeField] PlayerControl m_Player;

    [SerializeField] Canvas m_StartUI;
    [SerializeField] Canvas m_EndingUI;
    [SerializeField] Canvas m_GamingUI;
    [SerializeField] Canvas m_PauseUI;
    [SerializeField] Text m_EndingScore;
    [SerializeField] Text m_RecordingScore;
    [SerializeField] Image m_Medal;
    [SerializeField] Canvas m_Record;
    [SerializeField] Text[] m_EndingScoreDetail;

    [SerializeField] RawImage m_Map;
    [SerializeField] Camera m_MiniMap;

    GameObject[] EnText;
    GameObject[] CnTdText;
    GameObject[] JpText;

    [SerializeField] Font CnTd;
    [SerializeField] Font Jp;
    

    int lanLabel; // 0: Eng, 1: Cn-Td, 2: Jp
    int isMiniMapOn;

    public delegate void GameOverEvent();
    public event GameOverEvent OnGameOver = () => { };

    int score = 0;
    int takenCarrotCount = 0;
    int takenSpecialCarrotCount = 0;
    int bumpingCount = 0;
    int flipOverCount = 0;
    int requestFinishingCount = 0;
    int requestFailedCount = 0;
    int bounsScore = 0;
    bool isGameOver = false;
    bool isGameStarted = false;

    int highScore;

    private void Awake()
    {
        
        m_Timer.OnMessageAdded += HandleOnTimerMessageAdded;
        m_Timer.OnTimerOver += HandleOnTimerOver;
        
        m_RequestCenter.OnRequestMessageAdded += HandleOnRequestMessageAdded;
        m_RequestCenter.OnRequestDistanceShower += HandleOnRequestDistanceShower;

        m_RequestCenter.OnCarFlipOverMessageAdded += HandleOnCarMessageAdded;
        m_RequestCenter.OnCarTakenSpecialCarrotMessageAdded += HandleOnCarMessageAdded;


        m_RequestCenter.OnRequestScoreChanged += HandleOnRequestScoreEvent;

        m_Player.OnCarScoreTakenCarrot += HandleOnCarScoreTakenCarrotEvent;
        m_Player.OnCarScoreTakenSpecialCarrot += HandleOnCarScoreTakenSpecialCarrotEvent;
        m_Player.OnCarScoreCollidePeople += HandleOnCarScoreCollidePeopleEvent;
        m_Player.OnCarScoreFlipOver += HandleOnCarScoreFlipOverEvent;

        m_Player.OnCarGamePaused += OnGamePaused;
        m_Player.OnCarGameResumed += OnGameResumed;

    }
    // Start is called before the first frame update
    void Start()
    {
        UpdateScore();

        EnText = GameObject.FindGameObjectsWithTag("En");
        CnTdText = GameObject.FindGameObjectsWithTag("Cn-Td");
        JpText = GameObject.FindGameObjectsWithTag("Jp");
        lanLabel = PlayerPrefs.GetInt("Language");
        isMiniMapOn = PlayerPrefs.GetInt("Mini Map");
        highScore = PlayerPrefs.GetInt("High Score");
        LanguageSetter();
    }
    public void GameStart()
    {
        isGameStarted = true;
    }

    void OnGamePaused()
    {
        isGameStarted = false;
        m_PauseUI.enabled = true;
    }
    public void OnGameResumed()
    {
        isGameStarted = true;
        m_PauseUI.enabled = false;
    }

    void UpdateScore ()
    {
        m_Scoreboard.text = "" + score;
    }
    private void HandleOnRequestDistanceShower(string message)
    {
        m_Distance.text = message;
    }
    private void HandleOnTimerMessageAdded(string message)
    {
        // Show message on the text UI
        m_MainMessage.text = message;
    }
    private void HandleOnTimerOver()
    {
        // End Game
        OnGameOver();
        m_MiniMap.enabled = false;
        m_EndingUI.enabled = true;
        m_GamingUI.enabled = false;
        m_PauseUI.enabled = false;
        isGameOver = true;
        m_EndingScore.text = score + " pts";
        m_EndingScoreDetail[0].text = "" + requestFinishingCount;
        m_EndingScoreDetail[1].text = "" + requestFailedCount;
        m_EndingScoreDetail[2].text = "" + bounsScore;

        float requestScore = (150 * requestFinishingCount - 50 * requestFailedCount + bounsScore);
        if (requestScore < 0)
            m_EndingScoreDetail[3].color = m_EndingScoreDetail[1].color;

        m_EndingScoreDetail[3].text = "" + requestScore;  // Request score
        m_EndingScoreDetail[4].text = "" + bumpingCount;
        m_EndingScoreDetail[5].text = "" + flipOverCount;
        m_EndingScoreDetail[6].text = "" + (5 * bumpingCount + 10 * flipOverCount); // Bad behavior score
        m_EndingScoreDetail[7].text = "" + takenCarrotCount;
        m_EndingScoreDetail[8].text = "" + takenSpecialCarrotCount;
        m_EndingScoreDetail[9].text = "" + 30 * takenSpecialCarrotCount;
        m_EndingScoreDetail[10].text = "" + (20 * takenCarrotCount + 50 * takenSpecialCarrotCount); // Carrot score

        if (score > highScore)
        {
            PlayerPrefs.SetInt("High Score", score);
            highScore = score;
            m_Medal.enabled = true;
            m_Record.enabled = true;
        }
        switch (lanLabel)
        {
            case 0:
                m_RecordingScore.text = "Highest Score: " + highScore + " pts";
                break;
            case 1:
                m_RecordingScore.font = CnTd;
                m_RecordingScore.text = "最高得分： " + highScore + " pts";
                break;
            case 2:
                m_RecordingScore.font = Jp;
                m_RecordingScore.text = "最高点： " + highScore + " pts";
                break;
            default:
                break;
        }
    }
    private void HandleOnCarMessageAdded(string message)
    {
        m_MainMessage.text = message;
    }
    private void HandleOnRequestMessageAdded(string label, string message)
    {
        // Show message on the text UI
        m_MainMessage.text = message;
    }

    private void HandleOnCarScoreTakenCarrotEvent(int s)
    {
        // When player takes the carrot.
        if (!isGameOver)
        {
            takenCarrotCount += 1;
            score += s;
            m_Scoreboard.text = "" + score;
        }
    }
    private void HandleOnCarScoreTakenSpecialCarrotEvent(int s)
    {
        // When player takes the carrot.
        if (!isGameOver)
        {
            takenSpecialCarrotCount += 1;
            score += s;
            m_Scoreboard.text = "" + score;
        }
    }
    private void HandleOnCarScoreCollidePeopleEvent(int s)
    {
        // When player bumps into a pedestrian.
        if (!isGameOver)
        {
            bumpingCount += 1;
            score += s;
            m_Scoreboard.text = "" + score;
        }
    }
    private void HandleOnCarScoreFlipOverEvent(int s)
    {
        // When player's car flips over.
        if (!isGameOver)
        {
            flipOverCount += 1;
            score += s;
            m_Scoreboard.text = "" + score;
        }
    }
    private void HandleOnRequestScoreEvent(int s)
    {
        // When player completes a request.
        if (!isGameOver)
        {
            if (s > 0)
            {
                bounsScore += s - 150;
                requestFinishingCount += 1;
            }
            else
            {
                requestFailedCount += 1;
            }
            score += s;
            m_Scoreboard.text = "" + score;
        }
    }

    public void BackToTitle()
    {
        SceneManager.LoadScene(0);
    }
    public void TryAgain()
    {
        SceneManager.LoadScene(1);
    }
    private void Update()
    {
        if (isGameStarted)
        {
            if (Input.GetKeyDown(KeyCode.M))
            {
                MapShower();
            }
            if (Input.GetKeyDown(KeyCode.Alpha3))
            {
                m_MiniMap.enabled = false;
            }
            else if (Input.GetKeyDown(KeyCode.Alpha1) || Input.GetKeyDown(KeyCode.Alpha2))
            {
                m_MiniMap.enabled = false;
                if(isMiniMapOn == 1)
                    m_MiniMap.enabled = true;
            }
        }
    }
    void MapShower()
    {
        if (m_Map.enabled)
            m_Map.enabled = false;
        else
        {
               m_Map.enabled = true;
        }
    }
    void LanguageSetter()
    {
        switch (lanLabel)
        {
            case 0:
                foreach (var e in EnText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                foreach (var e in CnTdText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                foreach (var e in JpText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                break;
            case 1:
                m_MainMessage.font = CnTd;
                m_Distance.font = CnTd;
                foreach (var e in EnText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                foreach (var e in CnTdText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                foreach (var e in JpText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                break;
            case 2:
                m_MainMessage.font = Jp;
                m_Distance.font = Jp;
                foreach (var e in EnText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                foreach (var e in CnTdText)
                {
                    e.GetComponent<Text>().enabled = false;
                }
                foreach (var e in JpText)
                {
                    e.GetComponent<Text>().enabled = true;
                }
                break;
            default:
                break;
        }
    }
}
```

##### Timer

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class Timer : MonoBehaviour
{
    #region Events
    public delegate void TimerMessageEvent(string message);
    public delegate void TimerOverEvent();

    public event TimerMessageEvent OnMessageAdded = (m) => { };

    public event TimerOverEvent OnTimerOver = () => { };
    #endregion

    int gameTime;
    int lanLabel;
    [SerializeField] Text timeText;
    [SerializeField] PlayerControl m_Player;

    string deMessage_Eng = "Message: ";
    string deMessage_Cn = "即時訊息: ";
    string deMessage_Jp = "メッセージ: ";

    private void Awake()
    {
        m_Player = GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerControl>();
        m_Player.OnCarGamePaused += OnGamePaused;
        m_Player.OnCarGameResumed += OnGameResumed;
        m_Player.OnCarTimeTakenSpecialCarrot += HandleOnTimeExtendEvent;
    }

    void HandleOnTimeExtendEvent(int time)
    {
        gameTime += time;
    }

    public void GameStart()
    {
        gameTime = PlayerPrefs.GetInt("Game time");
        lanLabel = PlayerPrefs.GetInt("Language"); // 0: Eng, 1: Cn-Td, 2: Jp
        InvokeRepeating("TimeCounter", 1, 1);
    }

    void OnGamePaused()
    {
        CancelInvoke("TimeCounter");
    }

    public void OnGameResumed()
    {
        InvokeRepeating("TimeCounter", 1, 1);
    }

    // Update is called once per frame
    void TimeCounter()
    {
        gameTime -= 1;
        if (gameTime > 0)
        {
            timeText.text = (gameTime / 60) + " : " + (gameTime % 60);

            if(gameTime % 300 == 0)
            {
                switch (lanLabel)
                {
                    case 0:
                        // Eng
                        OnMessageAdded(deMessage_Eng + (gameTime / 60) + " minutes left!");
                        break;
                    case 1:
                        // Cn-Td
                        OnMessageAdded(deMessage_Cn + (gameTime / 60) + "分鐘後結算。");
                        break;
                    case 2:
                        // Jp
                        OnMessageAdded(deMessage_Jp + (gameTime / 60) + "分だけ残っています。");
                        break;
                    default:
                        break;
                }
            }
        }
        else
        {
            timeText.text = "0 : 0";
            CancelInvoke("TimeCounter");
            Invoke("TimeOver", 0);
        }
    }

    void TimeOver()
    {
        Debug.Log("time over");
        OnTimerOver();
    }
}
```

### PlayerControl

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;

public class PlayerControl : MonoBehaviour
{
    #region property

    Vector3 m_position;  // initial position
    public Vector3 carInitialPosition { get { return m_position; } }
    float m_Velocity = 0f;
    float m_DeltaMovement;
    public float acceleration = 3f;
    public float deceleration = 10f;
    public float maxVelocity = 60f;

    float m_FrontWheelAngle = 0f;
    float m_TurnAngle;
    const float WHEEL_ANGLE_LIMIT = 30f;
    public float turnAngularVelocity = 40f;
    public float m_CarLength = 1f;
    public float m_CarWidth = 0.75f;

    bool isGameStarted = false;
    bool isGameOvered = false;

    bool escapeCorrector = true;

    float carrotGenerateRate = 15f;

    public const int FLIP_OVER_SCORE = -10;
    public const int BUMP_INTO_PEDESTRIAN = -5; 
    public const int TAKE_CARROT_SCORE = 20;
    public const int TAKE_SPECIAL_CARROT_SCORE = 50;
    public const int TAKE_SPECIAL_CARROT_TIME = 30;

    const float CARROT_GENERATE_RANGE = 100f;

    //public NavMeshAgent agent;
    [SerializeField] GameObject m_FoodPrefab;

    [SerializeField] GameUI m_GameUI;

    #endregion

    #region event

    public delegate void CarBehaviorScoreEvent(int score);
    public delegate void CarBehaviorTimeEvent(int time);
    public delegate void CarBehaviorMessageEvent(int score);
    public delegate void CarBehaviorPauseEvent();

    public event CarBehaviorScoreEvent OnCarScoreFlipOver = (s) => { };
    public event CarBehaviorScoreEvent OnCarScoreCollidePeople = (s) => { };
    public event CarBehaviorScoreEvent OnCarScoreTakenCarrot = (s) => { };
    public event CarBehaviorScoreEvent OnCarScoreTakenSpecialCarrot = (s) => { };

    public event CarBehaviorTimeEvent OnCarTimeTakenSpecialCarrot = (t) => { };

    public event CarBehaviorMessageEvent OnCarMessageFlipOver = (s) => { };
    public event CarBehaviorMessageEvent OnCarMessageTakenSpecialCarrot = (s) => { };

    public event CarBehaviorPauseEvent OnCarGamePaused = () => { };
    public event CarBehaviorPauseEvent OnCarGameResumed = () => { };
    #endregion


    private void Awake()
    {
        m_GameUI.OnGameOver += OnGameOvered;
    }

    void Start()
    {
        carrotGenerateRate = PlayerPrefs.GetInt("Carrot Generate Rate");
        m_position = this.transform.position;
        Invoke("InitialCorrector", 0.5f);
    }
    public void GameStart()
    {
        isGameStarted = true;
        Invoke("InitialCorrector", 0.01f);
        InvokeRepeating("CarrotGenerator", 0.5f, carrotGenerateRate);
    }

    #region input

    void GamePause()
    {
        Invoke("EscapeCorrectorReset", 1f);
        if (isGameStarted)
        {
            isGameStarted = false;
            CancelInvoke("CarrotGenerator");
            OnCarGamePaused();
        }
        else
        {
            isGameStarted = true;
            InvokeRepeating("CarrotGenerator", carrotGenerateRate, carrotGenerateRate);
            OnCarGameResumed();
        }
        
    }
    void EscapeCorrectorReset()
    {
        escapeCorrector = true;
    }

    void OnGameOvered()
    {
        isGameOvered = false;
        CancelInvoke("CarrotGenerator");
    }

    public void OnGameResumed()
    {
        isGameStarted = true;
        InvokeRepeating("CarrotGenerator", carrotGenerateRate, carrotGenerateRate);
    }

    void FixedUpdate()
    {
        if (!isGameOvered)
        {

            if (escapeCorrector && Input.GetKey(KeyCode.Escape))
            {
                escapeCorrector = false;
                GamePause();
            }
            else if (isGameStarted)
            {
                if (Input.anyKey == false)
                {
                    if (m_Velocity > 0)
                    {
                        m_Velocity = Mathf.Max(0, m_Velocity - Time.deltaTime * (0.3f * deceleration));
                    }
                    if (m_Velocity < 0)
                    {
                        m_Velocity = Mathf.Min(0, m_Velocity + Time.deltaTime * (0.3f * deceleration));
                    }
                }

                if (Input.GetKey(KeyCode.UpArrow))
                {
                    m_Velocity = Mathf.Min(maxVelocity, m_Velocity + Time.fixedDeltaTime * acceleration);
                }
                else if (Input.GetKey(KeyCode.DownArrow))
                {
                    m_Velocity = Mathf.Max(-(0.05f * maxVelocity), m_Velocity - Time.fixedDeltaTime * deceleration);
                }

                m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;

                if (m_Velocity > 0.1 || m_Velocity < -0.1)
                {
                    if (Input.GetKey("right"))
                    {
                        Turn("right");
                    }
                    else if (Input.GetKey("left"))
                    {
                        Turn("left");
                    }
                    else
                    {
                        TurnReset();
                    }
                }

                // transform.Translate(-Vector3.right * m_DeltaMovement);
                UpdatePosition();


                if (Input.GetKeyDown(KeyCode.R) || transform.position.y < -5f)
                {
                    transform.localRotation = Quaternion.Euler(0.0f, 135.0f, 0.0f);
                    transform.localPosition = new Vector3(m_position.x, 0.1f, m_position.z);
                    m_Velocity = 0f;
                }
                FlipOverCorrector();
            }
        }
    }

    #endregion

    #region car control
    public void Turn(string direction)
    {
        switch (direction)
        {
            case "right":
                m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle + Time.fixedDeltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT,
                WHEEL_ANGLE_LIMIT);

                // UpdateWheels();
                break;
            case "left":
                m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle - Time.fixedDeltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT,
                WHEEL_ANGLE_LIMIT);

                // Clamp is a function that controls the maximum and minimum.

                // UpdateWheels();
                break;
            default:
                Debug.Log("direction error!");
                break;
        }
    }

    public void TurnReset()
    {
        if (m_FrontWheelAngle > 0f)
        {
            m_FrontWheelAngle = Mathf.Max(
                m_FrontWheelAngle - Time.fixedDeltaTime * turnAngularVelocity, 0f);
        }
        else
        {
            m_FrontWheelAngle = Mathf.Min(
                m_FrontWheelAngle + Time.fixedDeltaTime * turnAngularVelocity, 0f);
        }
        // UpdateWheels();
    }

    public void AutoTurnReset()
    {
        if (m_FrontWheelAngle > 0f)
        {
            m_FrontWheelAngle = Mathf.Max(
                m_FrontWheelAngle - Time.fixedDeltaTime * 0.3f * turnAngularVelocity, 0f);
        }
        else
        {
            m_FrontWheelAngle = Mathf.Min(
                m_FrontWheelAngle + Time.fixedDeltaTime * 0.3f * turnAngularVelocity, 0f);
        }
        
    }


    public void UpdatePosition()
    {
        m_TurnAngle = 1f / m_CarLength *
                Mathf.Tan(Mathf.Deg2Rad * m_FrontWheelAngle) *
                m_DeltaMovement *
                Mathf.Rad2Deg;

        this.transform.Rotate(0f, m_TurnAngle, 0f);

        this.transform.Translate(Vector3.left * m_DeltaMovement);
    }

    void InitialCorrector()
    {
        if (Mathf.Min(Mathf.Abs(this.transform.eulerAngles.x) % 360, Mathf.Abs(360 - this.transform.eulerAngles.x) % 360) > 60 ||
                Mathf.Min(Mathf.Abs(this.transform.eulerAngles.z) % 360, Mathf.Abs(360 - this.transform.eulerAngles.z) % 360) > 60)
        {
            Debug.Log("Initial flip over detector :" + this.transform.eulerAngles);
            transform.localRotation = Quaternion.Euler(0.0f, 135f , 0.0f);
            transform.localPosition = new Vector3(m_position.x, 1.0f, m_position.z);
            m_Velocity = 0f;
            m_FrontWheelAngle = 0f;
            CancelInvoke("Corrector");
        }

    }
    #endregion

    void CarrotGenerator()
    {
        while (true)
        {
            Vector2 posxz = new Vector2(
                        Random.Range(this.transform.position.x - CARROT_GENERATE_RANGE, this.transform.position.x + CARROT_GENERATE_RANGE),
                        Random.Range(this.transform.position.z - CARROT_GENERATE_RANGE, this.transform.position.z + CARROT_GENERATE_RANGE));

            // Map range (-150 ~ 150, -100 ~ 200)

            if (Mathf.Abs(posxz.x) > 135 || posxz.y > 185 || posxz.y < -85)
                continue;

            Ray ray = new Ray(new Vector3(posxz.x, 100, posxz.y), Vector3.down);
            RaycastHit hit; //Store the raycast result.
            if (Physics.Raycast(ray, out hit, 99))
            {
                if (hit.collider.gameObject != null)
                {
                    var people = hit.collider.gameObject.GetComponent<InteractableEntity>();
                    if(people != null)
                    {
                        continue;
                    }
                }
            }
            Vector3 position = new Vector3(posxz.x, 0.2f, posxz.y);
            GameObject food = GameObject.Instantiate(m_FoodPrefab);
            food.GetComponent<FoodEntity>().OnWrongGenerationEvent += HandleOnFoodWrongGenerated;
            food.GetComponent<FoodEntity>().OnRegeneratedEvent += HandleOnFoodRegenerated;
            food.transform.position = position;

            break;
        }
    }

    #region car behavior

    private void HandleOnFoodWrongGenerated()
    {
        CarrotGenerator();
    }

    private void HandleOnFoodRegenerated()
    {
        CarrotGenerator();
    }

    void OnCollisionEnter(Collision collision)
    {
        m_Velocity *= 0.5f;
        var person = collision.gameObject.GetComponent<InteractableEntity>();
        if (person != null)
            OnCarScoreCollidePeople(BUMP_INTO_PEDESTRIAN);
    }

    void OnTriggerEnter(Collider other)
    {
        var food = other.gameObject.GetComponent<FoodEntity>();

        if (food != null)
        {
            if (food.IsSpecial)
            {
                Destroy(food.gameObject);
                CancelInvoke("CarrotGenerator");
                InvokeRepeating("CarrotGenerator", 0.5f, 1f);
                Invoke("CarrorFeverEnd", 15f);
                OnCarTimeTakenSpecialCarrot(TAKE_SPECIAL_CARROT_TIME);
                OnCarScoreTakenSpecialCarrot(TAKE_SPECIAL_CARROT_SCORE);
                OnCarMessageTakenSpecialCarrot(TAKE_SPECIAL_CARROT_SCORE);
            }
            else
            {
                Destroy(food.gameObject);
                OnCarScoreTakenCarrot(TAKE_CARROT_SCORE);
            }
            // this.GetComponent <MeshRenderer> ().material.color = Color.yellow;
        }
    }
    void CarrorFeverEnd()
    {
        CancelInvoke("CarrotGenerator");
        InvokeRepeating("CarrotGenerator", 0.5f, carrotGenerateRate);
    }
    void Corrector()
    {
        if (Mathf.Min(Mathf.Abs(this.transform.eulerAngles.x) % 360, Mathf.Abs(360 - this.transform.eulerAngles.x) % 360) > 60 ||
                Mathf.Min(Mathf.Abs(this.transform.eulerAngles.z) % 360, Mathf.Abs(360 - this.transform.eulerAngles.z) % 360) > 60)
        {
            Debug.Log("Flip over detector :" + this.transform.eulerAngles);
            transform.localRotation = Quaternion.Euler(0.0f, this.transform.eulerAngles.y, 0.0f);
            transform.localPosition = new Vector3(transform.localPosition.x, 0.4f, transform.localPosition.z);
            m_Velocity = 0f;
            m_FrontWheelAngle = 0f;
            if (isGameStarted)
                OnCarScoreFlipOver(FLIP_OVER_SCORE);
                OnCarMessageFlipOver(FLIP_OVER_SCORE);
            CancelInvoke("Corrector");
        }

    }
    void FlipOverCorrector()
    {
        if (Mathf.Min(Mathf.Abs(this.transform.eulerAngles.x) % 360, Mathf.Abs(360 - this.transform.eulerAngles.x) % 360) > 60 ||
                Mathf.Min(Mathf.Abs(this.transform.eulerAngles.z) % 360, Mathf.Abs(360 - this.transform.eulerAngles.z) % 360) > 60)
        {
            Invoke("Corrector", 3f);
        }
    }
    #endregion
}
```

### Entity

##### PrimitivesGenerator

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PrimitivesGenerator
{
    GameObject m_ManPrefab = Resources.Load<GameObject>("Man");

    Vector2 m_Dimention;
    Vector2 m_Center = new Vector2(0, 50);

    List<ManEntity> m_ManEntities = new List<ManEntity>();
    public List<ManEntity> ManEntities { get { return m_ManEntities; } }

    Color manColor;
    public Color getManColor { get {return m_ManEntities[0].GetComponent<MeshRenderer>().material.color;} }

    // Start is called before the first frame update
    public PrimitivesGenerator(int min, int max, int baseLength)
    {
        m_Dimention = new Vector2(baseLength, baseLength);
        GeneratePrimitives(m_ManPrefab, Random.Range(min, max));
    }

    void GeneratePrimitives (GameObject primitives, int count)
    {
        Vector3 pos;
        for (int i = 0; i < count; i++)
        {
            Vector2 posxz = new Vector2(
                Random.Range(1f / 2f * -m_Dimention.x, 1f / 2f * m_Dimention.x) + m_Center.x,
                Random.Range(1f / 2f * -m_Dimention.y, 1f / 2f * m_Dimention.y) + m_Center.y);
            // Debug.Log(posxz.x + ", " + posxz.y);
            if ( (posxz.x < 5 && posxz.x > -5 ) || (posxz.y < 5 && posxz.y > -5)){
                i--;
                continue;
            }

            Ray ray = new Ray(new Vector3(posxz.x,100, posxz.y), Vector3.down);
            RaycastHit hit; //Store the raycast result.
            if (Physics.Raycast(ray, out hit, 98f))
            {
                if (hit.collider.gameObject != null)
                {
                    i--;
                    continue;
                }
            }
            pos = new Vector3(posxz.x,1f,posxz.y);
            var primitiveIns = GameObject.Instantiate(primitives);
            primitiveIns.transform.position = pos;
            primitiveIns.name = primitives.name + " " + (i + 1);

            // primitiveIns.GetComponent<MeshRenderer>().material.color = Random.Next();

            m_ManEntities.Add(primitiveIns.GetComponent<ManEntity>());
        }
    }
}
```

##### ManEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;

public class ManEntity : MonoBehaviour
{

    [SerializeField] NavMeshAgent m_Agent;
    GameObject m_Player;

    GameObject m_NearestPeoPleWithinDistance;

    const float WANDER_INTERVAL =10f;
    const float WANDER_DISTANCE = 50f;

    const float AVOIDPEOPLE_INTERVAL = 1f;
    const float AVOIDPEOPLE_DISTANCE = 5f;

    const float AVOIDCAR_INTERVAL = 1f;
    const float AVOIDCAR_DISTANCE = 5f;

    const float DETECTCAR_DISTANCE = 10f;
    const float DETECTPEOPLE_DISTANCE = 3f;

    float m_WanderTimer = -1;
    float m_AvoidCarTimer = -1;
    float m_AvoidPeopleTimer = -1;

    bool isArrived = false;

    bool isGameStarted = false;

    public void SetGameStarted() { isGameStarted = true; }
    public void SetGamePaused() { isGameStarted = false; }

    Vector3 nowDestination = new Vector3(0,0,0);

    void Start()
    {
        m_Player = GameObject.FindGameObjectWithTag("Player");
    }
    void Update()
    {
        //Debug.Log("agent: " + this.transform.position.x + ", " + this.transform.position.z);
        //Debug.Log(Vector3.Distance(nowDestination, this.transform.position));
        if (isGameStarted)
        {
            m_NearestPeoPleWithinDistance = IsNearestPeopleWithInRange();

            if (this.GetComponent<InteractableEntity>().IsInteractable)
            {
                // Debug.Log("Requester: " + name);
                Stop();
                m_AvoidCarTimer = -1;
                m_AvoidPeopleTimer = -1;
                m_WanderTimer = -1;
            }
            else if (Vector3.Distance(m_Player.transform.position, this.transform.position) < DETECTCAR_DISTANCE)
            {
                if (m_AvoidCarTimer == -1 || m_AvoidCarTimer > AVOIDCAR_INTERVAL)
                {
                    AvoidCar();
                }
                else
                {
                    m_AvoidCarTimer += Time.deltaTime;
                }
                m_AvoidPeopleTimer = -1;
                m_WanderTimer = -1;
            }
            else if (Vector3.Distance(nowDestination, this.transform.position) < 2f && !isArrived)
            {
                // Debug.Log(name + "find next");
                isArrived = true;
                m_AvoidCarTimer = -1;
                m_AvoidPeopleTimer = -1;
                m_WanderTimer = -1;
            }
            else if (m_NearestPeoPleWithinDistance != null)
            {
                if (m_AvoidPeopleTimer == -1 || m_AvoidPeopleTimer > AVOIDPEOPLE_INTERVAL)
                {
                    AvoidPeople();
                }
                else
                {
                    m_AvoidPeopleTimer += Time.deltaTime;
                }
                m_AvoidCarTimer = -1;
                m_WanderTimer = -1;
            }
            else
            {
                if (m_WanderTimer == -1 || m_WanderTimer > WANDER_INTERVAL)
                {
                    Wander();
                }
                else
                {
                    // Debug.Log(name + "distance: " + Vector3.Distance(nowDestination, this.transform.position));
                    m_WanderTimer += Time.deltaTime;
                }
                m_AvoidPeopleTimer = -1;
                m_AvoidCarTimer = -1;
            }
        }
        else
        {
            Stop();
            m_AvoidCarTimer = -1;
            m_AvoidPeopleTimer = -1;
            m_WanderTimer = -1;
        }
    }

    void Wander () {
        // Debug.Log(name + " Wander");
        NavMeshHit navHit;

        Vector3 randomPoint = this.transform.position + 
                        Random.insideUnitSphere * WANDER_DISTANCE;

        if (NavMesh.SamplePosition (randomPoint, out navHit, WANDER_DISTANCE, -1))
        {
            nowDestination = navHit.position;
            m_Agent.SetDestination(nowDestination);

            m_WanderTimer = 0;
        }
        else
        {
            m_WanderTimer = -1;
        }
    }

    void AvoidCar()
    {
        isArrived = false;
        NavMeshHit navHit;

        Vector3 idealPoint = this.transform.position + 
            (this.transform.position - m_Player.transform.position).normalized * AVOIDCAR_DISTANCE;
        int i = 0;
        while (i < 5)
        {
            i++;
            Vector3 randomPoint = this.transform.position + Random.insideUnitSphere * AVOIDCAR_DISTANCE;
            if(Vector3.Distance(idealPoint, randomPoint) < AVOIDCAR_DISTANCE)
            {
                if (NavMesh.SamplePosition(randomPoint, out navHit, AVOIDCAR_DISTANCE, -1))
                {
                    // Debug.Log(this.name + "  AvoidCar");
                    nowDestination = navHit.position;
                    m_Agent.SetDestination(nowDestination);

                    m_AvoidCarTimer = 0;
                    break;
                }
            }
        }
        m_AvoidCarTimer = -1f;
        
    }

    void AvoidPeople()
    {
        isArrived = false;
        NavMeshHit navHit;

        Vector3 idealPoint = this.transform.position +
            (this.transform.position - m_NearestPeoPleWithinDistance.transform.position).normalized * AVOIDPEOPLE_DISTANCE;
        int i = 0;
        while (i < 5)
        {
            i++;
            Vector3 randomPoint = this.transform.position + Random.insideUnitSphere * AVOIDPEOPLE_DISTANCE;
            if (Vector3.Distance(idealPoint, randomPoint) < AVOIDPEOPLE_DISTANCE)
            {
                if (NavMesh.SamplePosition(randomPoint, out navHit, AVOIDCAR_DISTANCE, -1))
                {
                    // Debug.Log(this.name + "  AvoidPeople");
                    nowDestination = navHit.position;
                    m_Agent.SetDestination(nowDestination);

                    m_AvoidPeopleTimer = 0;
                    break;
                }
            }
        }
        m_AvoidPeopleTimer = -1f;

    }
    void Stop()
    {
        isArrived = false;
        //Debug.Log(this.name + "  Stop");
        nowDestination = this.transform.position;
        m_Agent.SetDestination(nowDestination);
    }


    // from: https://www.itread01.com/content/1544703483.html
    public GameObject IsNearestPeopleWithInRange()
    {
        Collider[] cols = Physics.OverlapSphere(transform.position, DETECTPEOPLE_DISTANCE);
        if (cols.Length > 0)
        {
            for (int i = 0; i < cols.Length; i++)
            {
                if (cols[i].tag.Equals("Interactable Entity"))
                {
                    if(cols[i].name != this.name)
                    {
                    // Debug.Log(this.name + cols[i].name);
                    return cols[i].gameObject;
                    }
                }
                    
            }
        }
        return null;
    }
}
```

##### InteractableEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class InteractableEntity : MonoBehaviour
{
    GameObject m_Player;

    const float INTERACT_DISTANCE = 4f;
    // [SerializeField] string name;
    bool isGameStarted = false;

    bool isInteractable = false;
    bool isInteracted = false;
    bool isTakedFood = false;
    bool isGivedFood = false;

    public void SetGameStarted() { isGameStarted = true; }
    public void SetGamePaused() { isGameStarted = true; }
    public bool IsInteractable { get { return isInteractable; } }
    public bool IsInteracted { get { return isInteracted; } }
    public bool IsTakedFood { get { return isTakedFood; } }
    public bool IsGivedFood { get { return isGivedFood; } }
    public string Name { get { return name; } }

    public delegate void EntityEvent();
    public delegate void EntityDistanceEvent(float distance);

    public event EntityEvent OnEntityInteracted = () => { };
    public event EntityDistanceEvent OnEntityDistanceShower = (d) => { };

    // Start is called before the first frame update
    void Start()
    {
        m_Player = GameObject.FindGameObjectWithTag("Player");
    }

    // Update is called once per frame
    void Update()
    {
        if (isGameStarted && isInteractable)
        {
            float distance = Vector3.Distance(this.transform.position, m_Player.transform.position);
            OnEntityDistanceShower(distance);
            if (distance < INTERACT_DISTANCE)
            {
                SetIsInteracted(true);
                OnEntityInteracted();
            }
        }
    }

    public void SetIsInteractable(bool isItable)
    {
        isInteractable = isItable;
    }
    public void SetIsInteracted(bool isIted)
    {
        isInteracted = isIted;
    }public void SetIsTakedFood(bool isTkFood)
    {
        isTakedFood = isTkFood;
    }public void SetIsGivedFood(bool isGvFood)
    {
        isGivedFood = isGvFood;
    }
}
```

##### FoodEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FoodEntity : MonoBehaviour
{
    bool isSpecialOn;

    bool m_FoodTaken = false;
    bool m_IsCollision = false;
    bool m_IsSpecial = false;

    public bool IsSpecial {get {return m_IsSpecial; } }

    const float MAX_DISTANCE = 175f;

    GameObject m_Player;

    MeshRenderer[] m_MeshRenderers;

    public bool FoodTaken { get { return m_FoodTaken; } }

    public delegate void GenerateEvent();

    public event GenerateEvent OnWrongGenerationEvent = () => { };
    public event GenerateEvent OnRegeneratedEvent = () => { };


    // Start is called before the first frame update
    void Start()
    {
        isSpecialOn = PlayerPrefs.GetInt("Special Case") == 1;
        m_MeshRenderers = this.gameObject.GetComponentsInChildren<MeshRenderer>();
        m_Player = GameObject.FindGameObjectWithTag("Player");
        if (isSpecialOn && 25 * Random.value > 24)
        {
            m_IsSpecial = true;
            foreach(MeshRenderer e in m_MeshRenderers)
            {
                e.material.color = Color.yellow;
            }
        }
            
        InvokeRepeating("CheckLocation", 0.1f,0.02f);
        InvokeRepeating("RegeneratingDetector", 5f, 5f);
    }
    void OnTriggerStay(Collider other)
    {
        var people = other.GetComponent<InteractableEntity>();

        if(people == null)
        {
            Debug.Log("carrot in the building!?");
            m_IsCollision = true;
        }
    }
    void OnCollisionEnter(Collision collision)
    {
        var people = collision.gameObject.GetComponent<InteractableEntity>();

        if (people == null)
        {
            Debug.Log("carrot in the building!?");
            m_IsCollision = true;
        }
    }
    void OnCollisionStay(Collision collision)
    {
        var people = collision.gameObject.GetComponent<InteractableEntity>();

        if (people == null)
        {
            Debug.Log("carrot in the building!?");
            m_IsCollision = true;
        }
    }

    void CheckLocation()
    {
        // Debug.Log("check food generatation");
        if (m_IsCollision)
        {
            OnWrongGenerationEvent();
            Destroy(this.gameObject);
        }
        else
        {
            this.gameObject.GetComponent<BoxCollider>().isTrigger = true;
            CancelInvoke("CheckLocation");
        }
    }
    void RegeneratingDetector()
    {
        // Debug.Log("food regeneratation");
        float distance = Vector3.Distance(this.transform.position, m_Player.transform.position);
        if(distance > MAX_DISTANCE)
        {
            OnRegeneratedEvent();
            Destroy(this.gameObject);
        }
    }
}
```

### Request

##### RequestCenter

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RequestCenter : MonoBehaviour
{
    GameObject[] m_IEntities;

    [SerializeField] RequestEntity m_Request;
    [SerializeField] PlayerControl m_Player;
    [SerializeField] GameUI m_GameUI;

    int requestTimeLimit;
    int lanLabel; // 0: Eng, 1: Cn-Td, 2: Jp
    string deMessage_Eng = "Message: ";
    string deMessage_Cn = "即時訊息: ";
    string deMessage_Jp = "メッセージ: ";

    public delegate void RequestMessageEvent(string label, string message);
    public delegate void RequestScoreEvent(int score);
    public delegate void RequestDistanceMessageEvent(string message);

    public delegate void PlayerMessageEvent(string message);

    public event RequestMessageEvent OnRequestMessageAdded = (l, m) => { };
    public event RequestScoreEvent OnRequestScoreChanged = (s) => { };
    public event RequestDistanceMessageEvent OnRequestDistanceShower = (m) => { };

    public event PlayerMessageEvent OnCarFlipOverMessageAdded = (m) => { };
    public event PlayerMessageEvent OnCarTakenSpecialCarrotMessageAdded = (m) => { };

    private void Awake()
    {
        m_Request.OnRequestHappened += HandleOnRequestHappened;
        m_Request.OnRequestTakedFood += HandleOnRequestTakedFood;
        m_Request.OnRequestGivedFood += HandleOnRequestGivedFood;
        m_Request.OnRequestCompleted += HandleOnRequestCompleted;
        m_Request.OnRequestFailed += HandleOnRequestFailed;

        m_Request.OnRequestDistanceShower += HandleOnRequestDistanceShower;

        m_Player.OnCarMessageFlipOver += HandleOnMessageFlipOver;
        m_Player.OnCarMessageTakenSpecialCarrot += HandleOnMessageTakenSpecialCarrot;
        m_Player.OnCarGamePaused += OnGamePaused;
        m_Player.OnCarGameResumed += OnGameResumed;

        m_GameUI.OnGameOver += OnGameOvered;
    }

    private void Start()
    {
        requestTimeLimit = PlayerPrefs.GetInt("Request time", 90);
        lanLabel = PlayerPrefs.GetInt("Language");
        m_IEntities = GameObject.FindGameObjectsWithTag("Interactable Entity");
        RequestGenerator();
    }

    void OnGamePaused()
    {
        m_Request.SetGamePaused();
        for (int i = 0; i < m_IEntities.Length; i++)
        {
            m_IEntities[i].GetComponent<InteractableEntity>().SetGamePaused();
            m_IEntities[i].GetComponent<ManEntity>().SetGamePaused();
        }
    }
    void OnGameOvered()
    {
        CancelInvoke("RequestGenerator");
        m_Request.OnRequestHappened -= HandleOnRequestHappened;
        m_Request.OnRequestTakedFood -= HandleOnRequestTakedFood;
        m_Request.OnRequestGivedFood -= HandleOnRequestGivedFood;
        m_Request.OnRequestCompleted -= HandleOnRequestCompleted;
        m_Request.OnRequestFailed -= HandleOnRequestFailed;
        m_Request.OnRequestDistanceShower -= HandleOnRequestDistanceShower;

        m_Player.OnCarMessageFlipOver -= HandleOnMessageFlipOver;
        m_Player.OnCarMessageTakenSpecialCarrot -= HandleOnMessageTakenSpecialCarrot;
        m_Player.OnCarGamePaused -= OnGamePaused;
        m_Request.SetGameOvered();
        for (int i = 0; i < m_IEntities.Length; i++)
        {
            Destroy(m_IEntities[i].gameObject);
        }
    }

    public void GameStart()
    {
        m_Request.SetGameStarted();
        for(int i = 0 ; i < m_IEntities.Length; i++)
        {
            m_IEntities[i].GetComponent<InteractableEntity>().SetGameStarted();
            m_IEntities[i].GetComponent<ManEntity>().SetGameStarted();
        }
    }
    public void OnGameResumed()
    {
        m_Request.SetGameStarted();
        for (int i = 0; i < m_IEntities.Length; i++)
        {
            m_IEntities[i].GetComponent<InteractableEntity>().SetGameStarted();
            m_IEntities[i].GetComponent<ManEntity>().SetGameStarted();
        }
    }

    // Update is called once per frame
    void RequestGenerator()
    {
        int startIndex, endIndex;
        do
        {
            startIndex = Mathf.FloorToInt(Random.value * m_IEntities.Length);
            endIndex = Mathf.FloorToInt(Random.value * m_IEntities.Length);

        } while (startIndex == endIndex);

        // Debug.Log(startIndex + ", " + endIndex + ", " + m_IEntities.Length);
        // Debug.Log(m_IEntities[startIndex].name + ", " + m_IEntities[endIndex].name);

        m_Request.RequestInitialize(requestTimeLimit, m_IEntities[startIndex], m_IEntities[endIndex]);
    }
    private void HandleOnRequestDistanceShower(string message)
    {
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestDistanceShower("Distance to Client: " + message + " m");
                break;
            case 1:
                // Cn-Td
                OnRequestDistanceShower("距離客戶： " + message + " 公尺");
                break;
            case 2:
                // Jp
                OnRequestDistanceShower("お客様まで： " + message + "メートル");
                break;
            default:
                break;
        }
    }
    private void HandleOnRequestHappened(string label, int score)
    {
        Debug.Log("Center: Request Accepted!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestMessageAdded(label , deMessage_Eng + "You have accepted the case " + label + "!");
                break;
            case 1:
                // Cn-Td
                OnRequestMessageAdded(label, deMessage_Cn + "已接單 " + label + " !");
                break;
            case 2:
                // Jp
                OnRequestMessageAdded(label, deMessage_Jp + "注文 " + label + " を受け取りました!");
                break;
            default:
                break;
        }
    }
    private void HandleOnRequestTakedFood(string label, int score)
    {
        Debug.Log("Center: Food Taken!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestMessageAdded(label , deMessage_Eng + "You have taked the food at " + label + "!");
                break;
            case 1:
                // Cn-Td
                OnRequestMessageAdded(label, deMessage_Cn + "已在" + label + "領取食物!");
                break;
            case 2:
                // Jp
                OnRequestMessageAdded(label, deMessage_Jp + label + "にフードを取りました!");
                break;
            default:
                break;
        }
    }
    private void HandleOnRequestGivedFood(string label, int score)
    {
        Debug.Log("Center: Food Given!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestMessageAdded(label , deMessage_Eng + "You have gived the food to " + label + "!");
                break;
            case 1:
                // Cn-Td
                OnRequestMessageAdded(label, deMessage_Cn + "已將食物送至" + label + "!");
                break;
            case 2:
                // Jp
                OnRequestMessageAdded(label, deMessage_Jp + label + "にフードを配達しました!");
                break;
            default:
                break;
        }
    }
    private void HandleOnRequestCompleted(string label, int score)
    {
        Debug.Log("Center: Request Completed!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestMessageAdded(label , deMessage_Eng +  label + " is successfully finished! You get " + score + " scores!");
                break;
            case 1:
                // Cn-Td
                OnRequestMessageAdded(label, deMessage_Cn + label + " 已完成! 獲得 " + score + " 分！");
                break;
            case 2:
                // Jp
                OnRequestMessageAdded(label, deMessage_Jp + label + " が完成しました! " + score + " 点を取りました！");
                break;
            default:
                break;
        }
        OnRequestScoreChanged(score);
        Invoke("RequestGenerator", 3f);
    }

    private void HandleOnRequestFailed(string label, int score)
    {
        Debug.Log("Center: Request Failed!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnRequestMessageAdded(label, deMessage_Eng + label + " is failed! You lost " + Mathf.Abs(score) + " scores!");
                break;
            case 1:
                // Cn-Td
                OnRequestMessageAdded(label, deMessage_Cn + label + " 未完成! 損失 " + Mathf.Abs(score) + " 分！");
                break;
            case 2:
                // Jp
                OnRequestMessageAdded(label, deMessage_Jp + label + " が失敗しました! " + Mathf.Abs(score) + " 点がなくなりました！");
                break;
            default:
                break;
        }
        OnRequestScoreChanged(score);
        Invoke("RequestGenerator", 3f);
    }
    private void HandleOnMessageFlipOver(int score)
    {
        Debug.Log("Center: Flip Over!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnCarFlipOverMessageAdded(deMessage_Eng + "Oops! You just flipped over the car, and lost " + Mathf.Abs(score) + " scores!");
                break;
            case 1:
                // Cn-Td
                OnCarFlipOverMessageAdded(deMessage_Cn + "糟糕！ 好像翻車了，歷經救援讓你損失了 " + Mathf.Abs(score) + " 分！");
                break;
            case 2:
                // Jp
                OnCarFlipOverMessageAdded(deMessage_Jp + "ひっくり返るようになったようで、 " + Mathf.Abs(score) + " 点がなくなりました!");
                break;
            default:
                break;
        }
    }
    private void HandleOnMessageTakenSpecialCarrot(int score)
    {
        Debug.Log("Center: Taken Special Carrot!");
        switch (lanLabel)
        {
            case 0:
                // Eng
                OnCarTakenSpecialCarrotMessageAdded(deMessage_Eng + "~ Carrot Fever ~ 　You got " + score + " scores and extend the game time!");
                break;
            case 1:
                // Cn-Td
                OnCarTakenSpecialCarrotMessageAdded(deMessage_Cn + "~ 大量蘿蔔出現 ~ 　獲得 " + score + " 分，並延長遊戲時間！");
                break;
            case 2:
                // Jp
                OnCarTakenSpecialCarrotMessageAdded(deMessage_Jp + "~ 大根・大量発生 ~ 　" + score + " 点を取りまして、時間も延長します！");
                break;
            default:
                break;
        }
    }
}
```

##### RequestEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class RequestEntity : MonoBehaviour
{
    GameObject m_Player;

    [SerializeField] GameObject m_StartIconPrefab;
    [SerializeField] GameObject m_EndIconPrefab;

    SpriteRenderer m_StartIcon;
    SpriteRenderer[] m_StartMapIcon;
    SpriteRenderer m_EndIcon;
    SpriteRenderer[] m_EndMapIcon;
    

    const int REQUEST_BASE_SCORE = 150;
    const int REQUEST_FAIL_SCORE = -50;
    const int REQUEST_BOUNS_FACTOR = 3;
    string requestLabel;
    int timeCounter;

    [SerializeField] Text requestTimeText;

    bool isGameStarted = false;
    bool isGameOvered = false;

    public void SetGameStarted() { isGameStarted = true; }
    public void SetGamePaused() { isGameStarted = false; }
    public void SetGameOvered() { isGameOvered = true; }

    #region Events
    public delegate void RequestEvent(string label, int score);
    public delegate void RequestMessageEvent(string message);

    public event RequestEvent OnRequestHappened = (l, s) => { };
    public event RequestEvent OnRequestTakedFood = (l, s) => { };
    public event RequestEvent OnRequestGivedFood = (l, s) => { };
    public event RequestEvent OnRequestCompleted = (l, s) => { };
    public event RequestEvent OnRequestFailed = (l, s) => { };

    public event RequestMessageEvent OnRequestDistanceShower = (m) => { };
    #endregion

    InteractableEntity m_Start;
    InteractableEntity m_End;

    void Start()
    {
        m_Player = GameObject.FindGameObjectWithTag("Player");
    }

    public void RequestInitialize(int timeLimit, GameObject start, GameObject end)
    {
        requestLabel = "No.ICG" + (Mathf.FloorToInt(Random.value * 99999));

        OnRequestHappened(requestLabel, REQUEST_BASE_SCORE);
        m_Start = start.GetComponent<InteractableEntity>();
        m_End = end.GetComponent<InteractableEntity>();

        var startIcon = Instantiate(m_StartIconPrefab, m_Start.transform);
        startIcon.transform.position = new Vector3(-0.431f + m_Start.transform.position.x, 3f, 0f + m_Start.transform.position.z);
        startIcon.transform.localScale = new Vector3(30f, 30f, 30f);
        m_StartIcon = startIcon.GetComponent<SpriteRenderer>();
        m_StartMapIcon = m_StartIcon.gameObject.GetComponentsInChildren<SpriteRenderer>();

        var endIcon = Instantiate(m_EndIconPrefab, m_End.transform);
        endIcon.transform.position = new Vector3(-0.4f + m_End.transform.position.x, 2.8f, 0f + m_End.transform.position.z);
        endIcon.transform.localScale = new Vector3(10f, 10f, 10f);
        m_EndIcon = endIcon.GetComponent<SpriteRenderer>();
        m_EndMapIcon = m_EndIcon.gameObject.GetComponentsInChildren<SpriteRenderer>();
        m_EndIcon.enabled = false;
        m_EndMapIcon[0].enabled = false;
        m_EndMapIcon[1].enabled = false;
        m_EndMapIcon[2].enabled = false;

        timeCounter = timeLimit;

        m_Start.OnEntityInteracted += HandleOnTakedFood;
        m_Start.OnEntityDistanceShower += HandleOnDistanceShower;
        m_End.OnEntityInteracted += HandleOnGivedFood;
        m_End.OnEntityDistanceShower += HandleOnDistanceShower;

        m_Start.SetIsInteractable(true);
        Debug.Log(m_Start.IsInteractable);

        InvokeRepeating("RequestTimer", 1, 1);
        Debug.Log("initialize finish.");
    }

    private void HandleOnDistanceShower(float distance)
    {
        OnRequestDistanceShower(string.Format("{0:0.000}", distance));
    }

    private void HandleOnTakedFood()
    {
        Destroy(m_StartIcon.gameObject);
        m_EndIcon.enabled = true;
        m_EndMapIcon[0].enabled = true;
        m_EndMapIcon[1].enabled = true;
        m_EndMapIcon[2].enabled = true;
        m_Start.SetIsInteracted(true);
        m_Start.SetIsTakedFood(true);
        m_Start.SetIsInteractable(false);
        m_End.SetIsInteractable(true);
        OnRequestTakedFood(requestLabel, REQUEST_BASE_SCORE);
    }
    private void HandleOnGivedFood()
    {
        if (m_Start.IsTakedFood)
        {
            Destroy(m_EndIcon.gameObject);
            m_End.SetIsInteracted(true);
            m_End.SetIsGivedFood(true);
            OnRequestGivedFood(requestLabel, REQUEST_BASE_SCORE);
        }
        else
            m_End.SetIsInteracted(false);
    }

    // Start is called before the first frame update
    void RequestTimer()
    {
        if (isGameStarted)
        {
            timeCounter -= 1;
            if (timeCounter > 0)
            {
                requestTimeText.text = (timeCounter / 60) + " : " + (timeCounter % 60);
            }
            else
            {
                requestTimeText.text = "0 : 0";
                CancelInvoke("RequestTimer");
                Invoke("RequestTimeOver", 0);
            }
        }
    }

    void RequestTimeOver()
    {   
        if(m_StartIcon != null)
            Destroy(m_StartIcon.gameObject);
        
        Destroy(m_EndIcon.gameObject);
        m_Start.SetIsInteractable(false);
        m_Start.SetIsInteracted(false);
        m_Start.SetIsTakedFood(false);
        m_Start.SetIsGivedFood(false);
        m_End.SetIsInteractable(false);
        m_End.SetIsInteracted(false);
        m_End.SetIsTakedFood(false);
        m_End.SetIsGivedFood(false);
        OnRequestFailed(requestLabel, REQUEST_FAIL_SCORE);
        m_Start.OnEntityInteracted -= HandleOnTakedFood;
        m_Start.OnEntityDistanceShower -= HandleOnDistanceShower;
        m_End.OnEntityInteracted -= HandleOnGivedFood;
        m_End.OnEntityDistanceShower -= HandleOnDistanceShower;
    }

    // Update is called once per frame
    void Update()
    {
        if (!isGameOvered)
        {
            if (isGameStarted)
            {
                if (m_Start.IsTakedFood && m_End.IsGivedFood)
                {
                    Debug.Log("Well done");
                    m_Start.SetIsInteractable(false);
                    m_Start.SetIsInteracted(false);
                    m_Start.SetIsTakedFood(false);
                    m_Start.SetIsGivedFood(false);
                    m_End.SetIsInteractable(false);
                    m_End.SetIsInteracted(false);
                    m_End.SetIsTakedFood(false);
                    m_End.SetIsGivedFood(false);
                    CancelInvoke("RequestTimer");
                    Invoke("Completed", 2);
                }
            }
        }else
            CancelInvoke("RequestTimer");
    }
    void Completed()
    {
        OnRequestCompleted(requestLabel, REQUEST_BASE_SCORE + timeCounter * REQUEST_BOUNS_FACTOR);
        m_Start.OnEntityInteracted -= HandleOnTakedFood;
        m_Start.OnEntityDistanceShower -= HandleOnDistanceShower;
        m_End.OnEntityInteracted -= HandleOnGivedFood;
        m_End.OnEntityDistanceShower -= HandleOnDistanceShower;
    }
}
```

### Camera

##### CameraEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CameraEntity : MonoBehaviour {

    const float MOVE_SPEED = 5f;
    const float ROTATE_SPEED = 30f;
    const float ANGLE_LIMIT = 45f;
    float verticalAngle = 0f;
    float horizontalAngle = 0f;

    bool isGameStarted = false;

    public void GameStart() { isGameStarted = true; }

    Vector3 m_MousePosition;

    public void CameraRotate(string dir)
    {
        if (isGameStarted)
        {
            switch (dir)
            {
                case "counterclockwise":
                    // Rotate counter clockwise.
                    horizontalAngle = Mathf.Max(horizontalAngle - ROTATE_SPEED * Time.deltaTime, -ANGLE_LIMIT);
                    break;
                case "clockwise":
                    // Rotate clockwise.
                    horizontalAngle = Mathf.Min(horizontalAngle + ROTATE_SPEED * Time.deltaTime, ANGLE_LIMIT);
                    break;
                case "upward":
                    // Rotate upward.
                    verticalAngle = Mathf.Max(verticalAngle - ROTATE_SPEED * Time.deltaTime, -ANGLE_LIMIT + 25f);
                    break;
                case "downward":
                    // Rotate downward.
                    verticalAngle = Mathf.Min(verticalAngle + ROTATE_SPEED * Time.deltaTime, ANGLE_LIMIT + 25f);
                    break;
                case "freeReset":
                    // Rotate free reset.
                    m_MousePosition = Input.mousePosition;
                    break;
                case "freeControl":
                    // Rotate free.
                    Vector3 mouseDeltaPosition = m_MousePosition - Input.mousePosition;
                    horizontalAngle -= mouseDeltaPosition.x * 0.5f;
                    verticalAngle = Mathf.Clamp(verticalAngle - mouseDeltaPosition.y, -89f, 89f);
                    m_MousePosition = Input.mousePosition;
                    break;
                default:
                    break;
            }
            this.transform.localEulerAngles = new Vector3(verticalAngle, horizontalAngle, 0f);
        }
    }

    public void CameraMove(string dir)
    {
        switch (dir)
        {
            case "forward":
                // Move forward.
                this.transform.Translate(Vector3.forward * MOVE_SPEED * Time.deltaTime);
                break;
            case "backward":
                // Move backward.
                this.transform.Translate(Vector3.back * MOVE_SPEED * Time.deltaTime);
                break;
            case "upward":
                // Move upward.
                this.transform.Translate(Vector3.up * MOVE_SPEED * Time.deltaTime);
                break;
            case "downward":
                // Move downward.
                this.transform.Translate(Vector3.down * MOVE_SPEED * Time.deltaTime);
                break;
            case "leftward":
                // Move leftward.
                this.transform.Translate(Vector3.left * MOVE_SPEED * Time.deltaTime);
                break;
            case "rightward":
                // Move rightward.
                this.transform.Translate(Vector3.right * MOVE_SPEED * Time.deltaTime);
                break;
            default:
                break;
        }
    }
}
```

##### TracingCameraEntity

[Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class TracingCameraEntity : CameraEntity
{
    public GameObject targetObject;

    Camera m_Camera;
    float m_OrthographicSize;
    float m_Height;
    float m_Deformation;
    float m_DeformationA;

    public float MOVING_THRESHOLD = 10f;

    void Start()
    {
        m_Height = this.transform.position.y;
        m_Camera = this.GetComponent<Camera>();
        m_OrthographicSize = m_Camera.orthographicSize;
    }

    // Update is called once per frame
    void Update()
    {
        Vector3 deltaPos = targetObject.transform.position - this.transform.position;
        Vector3 position = deltaPos * 1f * Time.deltaTime;

        this.transform.position = new Vector3(this.transform.position.x + position.x, m_Height, this.transform.position.z + position.z);
    }

    private void LateUpdate()
    {   
        Vector3 deltaPos = new Vector3(this.transform.position.x, targetObject.transform.position.y, this.transform.position.z) - targetObject.transform.position;
        // Calculate the distance reversely.
        if(deltaPos.magnitude > MOVING_THRESHOLD)
        {
            Vector2 direct = new Vector2(-1 * deltaPos.x / deltaPos.magnitude, -1 * deltaPos.z / deltaPos.magnitude);

            Vector2 newPosition = new Vector2(this.transform.position.x, this.transform.position.z)
                + direct * MOVING_THRESHOLD * 0.02f;

            this.transform.position = new Vector3(newPosition.x, m_Height, newPosition.y);
        }

        m_Deformation = m_Camera.orthographicSize / m_OrthographicSize;
        m_DeformationA = Mathf.Max(0, m_Deformation-1);
    }
}
```

***

> [Back to Top](https://github.com/assistantor/icg2020_final/wiki/Code#程式碼)
