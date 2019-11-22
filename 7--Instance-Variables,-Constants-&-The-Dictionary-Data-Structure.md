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

**<u>Dictionary Data Structure</u>**

**What are dictionaries**

* Think of them like the index of a book
* Keys (words) link to value (pages)
* The keys must be unique, and are usually simple
* The values can be more complex types
* The lookup is very fast from key to value
* The lookup is much slower from value to key

**Use dictionaries when...**

* You have simple values that have meaning in their value, such as the position of a waypoint
* This meaningful value must be unique, for example one waypoint per grid position
* You want to associate this unique value with some other value, such as the block at that position

We are going to use a Dictionary to store all existing **```Waypoints```** in the scene:

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PathFinder : MonoBehaviour
{
    Dictionary<Vector2Int, Waypoint> grid = new Dictionary<Vector2Int, Waypoint>();

    // Start is called before the first frame update
    void Start()
    {
        LoadBlocks();    
    }

    private void LoadBlocks()
    {
        // Look for all the Waypoints in the scene
        var waypoints = FindObjectsOfType<Waypoint>();
        foreach(Waypoint waypoint in waypoints)
        {
            //Avoid duplicates in the dictionary
            var gridPos = waypoint.GetGridPos();
            // Add each waypoint to the grid
            if(!grid.ContainsKey(gridPos))
                grid.Add(gridPos, waypoint);
        }
    }
}
```

