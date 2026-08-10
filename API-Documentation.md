<p align="center">
 <img src="https://github.com/user-attachments/assets/2a1123c2-1469-4a4e-a003-261845d87ef4" alt="API">
</p>

* [Introduction](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#introduction)
* [Routes](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#routes)
  * [Health](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#health-)
  * [Weapons](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapons-)
  * [Targets](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#targets-)
  * [Layers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#layers)
  * [Layer Informations](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation/#layer-information)
  * [Servers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#servers-%EF%B8%8F)

* [Query Parameters](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#query-parameters)

<br>  

# Introduction 👋🏼

SquadCalc collects and aggregates data from players through the official website and by placing markers. This data is gathered anonymously to build a database of "common places" where players typically position their weapons and where they frequently shoot. This information enables the generation of usage statistics or for the creation of heatmaps.

This API also exposes some game Data extracted from the SDK as layers and factions.

<br>


# Routes

<br>

## Health 🫀

Retrieve if API is live or not.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/health`


### **Response:**

`200` : API is alive  
`4xx/5xx`: API is dead/forbidden

If 200, the response also return the API version (which is also the game version) :

```json
{ 
  "status": "OK",
  "version": "10.4"
}
```

<br>

## Weapons 🏹 

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/weapons`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/weapons?map=AlBasrah&weapon=Mortar
GET https://squadcalc.app/api/get/weapons?map=Gorodok
```

### **Response:**

Return weapons lat;lng position on a -255:255 units square plan, with a standard weight. 

```js
[weapon.lat, weapon.lng, weight]
```

Response example:

```json
[
    [-45.23, 120.98, 0.35],
    [-76.12, 89.45, 0.35],
    [-30.21, 220.10, 0.35]
]
```

<br>

## Targets 🎯
 
Retrieve target placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all targets on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/targets`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) used for placing the target (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/targets?map=AlBasrah&weapon=Mortar
GET https://squadcalc.app/api/get/targets?map=Gorodok
```


### **Response:**

Return targets lat;lng position on a -255:255 units square plan, with a standart weight. 

```js
[target.lat, target.lng, weight]
```

Response example:

```json
[
    [-45.23, 120.98, 0.35],
    [-76.12, 89.45, 0.35],
    [-30.21, 220.10, 0.35]
]
```
<br>

## Layers

Retrieve a list of available RAAS/AAS/Invasion/Destruction layers for a given map.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/layers&map=MAP_NAME`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/layers?map=AlBasrah
```
### **Response:**

```json
[
  {
    "rawName": "AlBasrah_RAAS_v1",
    "shortName": "RAAS v1"
  },
  {
    "rawName": "AlBasrah_Invasion_v1",
    "shortName": "Invasion v1"
  },
  {
    "rawName": "AlBasrah_Invasion_v2",
    "shortName": "Invasion v2"
  },
  {
    "rawName": "AlBasrah_AAS_v1",
    "shortName": "AAS v1"
  }
]
```
<br>

## Layer

Retrieve all the information about a layer : 
- list of the mains, flags, capzones, protection zones, ...
- list of every assets (repairs stations, helipads, ammoboxes)
- list of default & available factions
- list of vehicles for each factions
- ...

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/layers&map=MAP_NAME`
* **Query Parameters**:
  * `name` (_required_): The name of the layer returned by `/api/get/layers` (case-insensitive).

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/layer?name=albasrah_raas_v1
```
### **Response:**

```json
{
  "assets": {
    "deployables": [],
    "helipads": [],
    "vehicleSpawners": []
  },
  "boatsAvailable": "RAAS v1",
  "border": [],
  "capturePoints": [],
  "commanderDisabled": false,
  "gamemode": "RAAS",
  "helicoptersAvailable": true,
  "layerVersion": "v1",
  "mapAssets": {
    "protectionZones": [],
    "spawnGroups": [],
    "spawnPoints": []
  }
  "mapCameraActor": {},
  "mapId": "AlBasrah",
  "mapName": "Al Basrah",
  "mapSize": "3.8x3.7 km",
  "mapTextureCorners": [],
  "Name": "Al Basrah RAAS v1",
  "objectives": {},
  "rawName": "AlBasrah_RAAS_v1",
  "seaLevel": 0,
  "tanksAvailable": true,
  "team1boats": true,
  "team1heli": true,
  "team2boats": true,
  "team2heli": true,
  "teamConfigs": [],
  "units": [],
}
```

<br>

## Layer Information

Retrieve a quick description of a layer (map, size, tickets and a thumbnail) for a given layer name.  
This is usefull for writting discord bot or website showing the current layer played on a sever.

Layer thumbnails example :
<div><img width="350px" src="https://squadcalc.app/api/img/thumbnails/AlBasrah_RAAS_v1.webp" alt="thumbnail"></div>
<br>


![thumbnail example]()

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/mapInfo?name=LAYER_NAME`
* **Query Parameters**:
  * `layer` (_required_): The name of a layer returned by `/api/get/layers`

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/mapInfo?name=albasrah_raas_v1
```

### **Response:**

```json
{
  "name": "Al Basrah RAAS v1",
  "map": "Al Basrah",
  "gameMode": "RAAS",
  "layerVersion": "v1",
  "layerSize": "3.8x3.7 km",
  "team1Tickets": 250,
  "team2Tickets": 250,
  "thumbnail": "https://squadcalc.app/api/img/thumbnails/AlBasrah_RAAS_v1.webp",
  "squadCalcLink": "https://squadcalc.app/?map=AlBasrah&layer=RAASv1"
}
```

<br>

## Servers 🖥️

Retrieve the current Squad server list from [Battlemetrics.com](https://www.battlemetrics.com/)  

> ⚠️ Data freshness can vary from one server to another. Servers with map voting enabled tends to be updated every few seconds while servers with a fixed map rotation are refreshed every 4-8minutes. The list only contains active servers with at least 1 player.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/get/servers`

Query Parameters Example:
```bash
GET https://squadcalc.app/api/get/servers
```

### **Response:**

```json
{
  "succes": true
  "servers": [], // servers data
  "total": 149
}
```



<br><br>
# Query Parameters

When calling the API, the following names are to be used to fill queries:

#### Map Names:

`AlBasrah`, `Anvil`, `Belaya`, `BlackCoast`, `Chora`, `Fallujah`, `FoolsRoad`,  
`GooseBay`, `Gorodok`, `Jensen`, `Harju`, `Kamdesh`, `Kohat`, `Kokan`,  
`Lashkar`, `Logar`, `Manicouagan`, `Mestia`, `Mutaha`, `Narva`, `Narva_f`,  
`Pacific`, `Sanxian`, `Skorpo`, `Sumari`, `Tallil`, `Yehorivka`


#### Weapon Types:

`Mortar`, `UB-32`, `HellCannon`, `Tech.Mortar`, `Tech.UB-32`,  
`BM-21Grad`, `M1064M121`, `Mk19`, `T62.DUMP.TRUCK`, `MTLB_FAB500`,  
`HIMARS`, `TOS-1A`, `M109`, `BTR4-AGS`, `M777`, `MO120RTF1`, `Ural-HellCannon`