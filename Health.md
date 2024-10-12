<p align="center">
    ⬅️
     Previous: <a href="">TBA</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">TBA</a>
     ➡️
    <br>
</p>



## GET /api/health

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/health`


### **Response:**

`200 OK` : API is alive  
`4xx/5xx`: API is dead/forbidden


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

<p align="center">
    ⬅️
     Previous: <a href="">TBA</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">TBA</a>
     ➡️
    <br>
</p>


<p align="center">
 <img src="https://github.com/user-attachments/assets/2a1123c2-1469-4a4e-a003-261845d87ef4" alt="Licence">
</p>


## GET /api/get/targets

Retrieve target placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all targets on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/targets`
* **Query Parameters**:
  * `map` (_required_): The name of the map (case-insensitive).
  * `weapon` (_optional_): The name of the weapon used for placing the target (case-insensitive). If omitted, data for all weapons is returned.

### **Query Parameters Example:**
```bash
GET https://squadcalc.app/api/get/targets?map=AlBasrah&weapon=Mortar
GET https://squadcalc.app/api/get/targets?map=Gorodok
```


### **Response:**

Return targets lat;lng position on a -255:255 units square plan, with a standart weight. 

```js
[target.lat, target.lng, weight]
```

### **Response example:**

```json
[
    [-45.23, 120.98, 0.35],
    [-76.12, 89.45, 0.35],
    [-30.21, 220.10, 0.35]
]
```
