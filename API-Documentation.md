<p align="center">
 <img src="https://github.com/user-attachments/assets/2a1123c2-1469-4a4e-a003-261845d87ef4" alt="API">
</p>

* [Introduction](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#introduction)
* [Health](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#get-apihealth)
* [Weapons](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#get-apigetweapons)
* [Targets](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#get-apigettargets)

# Introduction

SquadCalc collects and aggregates data from players through the official website and by placing markers. This data is gathered anonymously to build a database of "common places" where players typically position their weapons and where they frequently shoot. This information enables the generation of usage statistics, such as which maps are played more often and which weapons are popular. Additionally, it allows for the creation of visually appealing heatmaps.

To get access to the API for your project, please contact me directly on [Github](https://github.com/sh4rkman), or [Discord](https://discord.gg/BNPAc5kEJP).

# Health

Retrieve if API in live or not.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/health`


### **Response:**

`200` : API is alive  
`4xx/5xx`: API is dead/forbidden


# Weapons

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/weapons`
* **Query Parameters**:
  * `map` (_required_): The name of the map (case-insensitive).
  * `weapon` (_optional_): The name of the weapon (case-insensitive). If omitted, data for all weapons is returned.

### **Query Parameters Example:**
```bash
GET https://squadcalc.app/api/get/weapons?map=AlBasrah&weapon=Mortar
GET https://squadcalc.app/api/get/weapons?map=Gorodok
```

### **Response:**

Return weapons lat;lng position on a -255:255 units square plan, with a standart weight. 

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

# Targets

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
