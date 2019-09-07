### When to use enum

They can be used to generate Custom Types to store States.

### Sample

```C#
using UnityEngine;
using System.Collections;

public class EnumScript : MonoBehaviour 
{
    enum Direction {North, East, South, West};

    void Start () 
    {
        Direction myDirection;
        
        myDirection = Direction.North;
    }
    
    Direction ReverseDirection (Direction dir)
    {
        if(dir == Direction.North)
            dir = Direction.South;
        else if(dir == Direction.South)
            dir = Direction.North;
        else if(dir == Direction.East)
            dir = Direction.West;
        else if(dir == Direction.West)
            dir = Direction.East;
        
        return dir;     
    }
}
```

Sources:

https://forum.unity.com/threads/enums-in-unity-c.49065/
https://www.studica.com/blog/unity-tutorial-how-to-use-enums
https://unity3d.com/es/learn/tutorials/topics/scripting/enumerations
https://learn.unity.com/tutorial/enumerations#5c8a6ee6edbc2a067d47537b