# Ex.No: 10  Implementation of 2D/3D game  Coin Collection
### DATE:12-12-26                                                                      
### REGISTER NUMBER :212225240053
### AIM: To develop a 3D Coin Collection Game using Unity, in which the player moves around the ground and collects coins using C# scripts.
### Algorithm:
```
1. Create a new 3D project in unity.
2. Create a ground using a Plane object.
3. Create a Player using a Capsule Object.
4. Add Rigidbody and playermovement script to the player.
S. Create coins using Cylinder objects.
Apply yellow material to the coins.
6.
7. Enable Is Trigger in the coin Collider.
8. Create a CoinC011ect script to detect coin collection.
9. Assign the Player tag and attach scripts to the respective objects.
18. Run the game and collect all the coins
```  
### Program:
```
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float speed = 5f;

    void Update()
    {
        float x = Input.GetAxis("Horizontal");
        float z = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(x, 0, z);

        transform.position += movement * speed * Time.deltaTime;
    }
}
using UnityEngine;

public class CoinCollect : MonoBehaviour
{
    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("player"))
        {
            Destroy(gameObject);
            Debug.Log("Coin Collected!");
        }
    }
}

```
### Output:
<img width="971" height="559" alt="image" src="https://github.com/user-attachments/assets/74738c71-c4c3-42f7-b1bf-bec239a564ae" />

### Result:
Thus the game was developed using Unity and adopted _-----------AI technology.
