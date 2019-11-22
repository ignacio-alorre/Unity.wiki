**<u>Dependencies</u>**

We want that **```CubeEditor```** is dependent on **```Waypoint```** but not other way around, so removing **```CubeEditor```** from our scene, once we have built the map will not impact the scene when playing.

* **1.** In **```CubeEditor```** we will convert the **```gridSize```** into a constant, to avoid cubes of different sizes.
* **2.** Move the span logic from **```CubeEditor```** to **```WayPoint```**
* **3.** We want **```CubeEditor```** to depend on **```Waypoint```**, so we will add the tag ```[RequireComponent(typeof(Waypoint))]```
* **4.** **```CubeEditor```** will look for **```WayPoint```** at the very begining of its execution. That is in its ```Awake()``` method.

Final state of **```WayPoint```** script:

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Waypoint : MonoBehaviour
{
    Vector2Int gridPos;
    const int gridSize = 10;

    public int GetGridSize()
    {
        return gridSize;
    }

    public Vector2 GetGridPos()
    {
        return new Vector2Int(
         Mathf.RoundToInt(transform.position.x / gridSize) * gridSize,
         Mathf.RoundToInt(transform.position.z / gridSize) * gridSize
        );
    }
}
```

Final state of **```CubeEditor```** script:

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[ExecuteInEditMode]
[SelectionBase]
[RequireComponent(typeof(Waypoint))]
public class CubeEditor : MonoBehaviour
{
 
    Waypoint waypoint;

    private void Awake()
    {
        waypoint = GetComponent<Waypoint>();
    }

    void Update()
    {
        SnapToGrid();
        UpdateLabel();
     }

    private void SnapToGrid()
    {
        int gridSize = waypoint.GetGridSize();
        transform.position = new Vector3(
            waypoint.GetGridPos().x, 
            0f,
            waypoint.GetGridPos().y
            );
    
    }

    private void UpdateLabel()
    {
        TextMesh textMesh = GetComponentInChildren<TextMesh>();
        int gridSize = waypoint.GetGridSize();
        string labelText =
             waypoint.GetGridPos().x  / gridSize + 
            ", " +
            waypoint.GetGridPos().y / gridSize;
        textMesh.text = labelText;
        gameObject.name = labelText;
    }
}
```
