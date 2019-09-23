1. Creating a Canvas to wrap the Splash Image

```
RightClick in Hierarchy -> UI -> Canvas
```

2. Select the Canvas in Hierachy -> RightClick -> UI -> Image

3. Drag and Drop Image from ```Assets``` to ```Image (Script).Source Image``` in the ```Inspector```

<img src="/ignacio-alorre/Unity/blob/master/_Images/Tutorials/gg1.png" alt="gg1" width="300"/>

4. To Make the Image fit the whole Canvas:

In the Inspector of the Image -> Image (Script) select:

* Preserve Aspect
* Click Set Native Size

5. Add Some text

5.1 Select the Canvas in Hierachy -> RightClick -> UI -> Text
5.2 Dowload a font [dafont], add it to assets and finally drag an drop the font file from ```Assets``` into ```Text (Script).Font```

6. Add an Audio Sound

Create an Empty Object named Loud Sound
Reset it´s position
Add Component-> Audio Source
Download an Audio clip, Drag and Drop that Audio source from Assets into Audio Clip.

Creating a Start Scene

1. Duplicating the existing SplashScene and modifying the background image and the text

**Note: ** With Control+D you can duplicate a selected asset 

2. Adding a play button. 

Select the Text element in the Canvas -> Add Component -> Button

Set the text with the text "Start Game", with the correct font and size

**Prestep required**
File -> Build Settings... -> Add Open Scenes ->Drag and Drop scenes from Assets Scenes into Scenes In Build

Initial Scene will be always that with index 0

3. Load Start Scene from 

3.1 Create an Empty Object named LevelLoader
Reset position of the Emtpy Object, add component Script and add the following code:

Add the Level Loader Object into Prefabs folder since it will be reused.

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class LevelLoader : MonoBehaviour
{
    [SerializeField] int timeToWait = 4;
    int currentSceneIndex;

    // Start is called before the first frame update
    void Start()
    {
        // Extract the index of the current scene (as they appear in "Scenes In Build")
        currentSceneIndex = SceneManager.GetActiveScene().buildIndex;
        if(currentSceneIndex == 0)
        {
            StartCoroutine(WaitForTime());
        }
    }
       
    IEnumerator WaitForTime()
    {
        // It is going to wait for timeToWait seconds and later it will exectute the next line
        yield return new WaitForSeconds(timeToWait);
        LoadNextScene();
    }

    // Function to load the next scene
    public void LoadNextScene()
    {
        SceneManager.LoadScene(currentSceneIndex + 1);
    }

}
```

