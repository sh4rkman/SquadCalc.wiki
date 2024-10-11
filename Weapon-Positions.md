<p align="center">
    ⬅️
     Previous: <a href="">TBA</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">TBA</a>
     ➡️
    <br>
</p>


<p align="center">
 <img src="https://github.com/user-attachments/assets/783364fc-f1da-4135-9c3b-e2524eeabc73" alt="Licence">
</p>



## GET /api/get/weapon

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/weapon`
* **Query Parameters**:
  * `map` (_required_): The name of the map (case-insensitive).
  * `weapon` (_optional_): The name of the weapon (case-insensitive). If omitted, data for all weapons is returned.

### **Query Parameters Example:**
```bash
GET https://squadcalc.app/api/get/weapon?map=AlBasrah&weapon=Mortar
GET https://squadcalc.app/api/get/weapon?map=Gorodok
```


### **Response:**

Return weapon lat;lng position on a -255:255 units square plan, with a standart weight. 

```js
[weapon.lat, weapon.lng, weight]
```

### **Response example:**

```json
[
    [-45.23, 120.98, 0.35],
    [-76.12, 89.45, 0.35],
    [-30.21, 220.10, 0.35]
]
```
