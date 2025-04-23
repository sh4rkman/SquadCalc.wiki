<p align="center">
 <img src="https://github.com/user-attachments/assets/2a1123c2-1469-4a4e-a003-261845d87ef4" alt="API">
</p>

* [Introduction](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#introduction)
* [Getting Access](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#getting-access)
* [API for development](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#api-for-development)
* [Routes](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#routes)
  * [Health](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#health)
  * [Markers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#markers-)
    * [Weapons](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapons-)
    * [Targets](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#targets-)
  * [Layers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#layers-)
    * [List of layers for a given map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#list-of-layers-for-a-given-map)
    * [Layer data](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#list-of-layers-for-a-given-map)
  * [Faction](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#faction-data--wip)
* [Query Parameters](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#query-parameters)

# Introduction 👋🏼

SquadCalc collects and aggregates data from players through the official website and by placing markers. This data is gathered anonymously to build a database of "common places" where players typically position their weapons and where they frequently shoot. This information enables the generation of usage statistics or for the creation of heatmaps.

This API also expose some game Data extracted from the SDK as layers and factions.

# Getting Access

To get access to the API for your project, please contact me directly on [Github](https://github.com/sh4rkman), or [Discord](https://discord.gg/BNPAc5kEJP).

# API for development

A "beta" API is available for testing needs, without any access restriction at https://beta.squadcalc.app/api

The Beta API is not to be used for production because of it's restriction : 
* Only a few maps have layers available
* Sessions are restricted to 2 maximum users
* Heatmaps are either incomplete or full of fake data

# Routes

## Health 🫀

Retrieve if API is live or not.

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/health`


### **Response:**

`200` : API is alive  
`4xx/5xx`: API is dead/forbidden


## Markers 📍 

### Weapons 🏹 

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/get/weapons`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/get/weapons?map=AlBasrah&weapon=Mortar
GET https://beta.squadcalc.app/api/get/weapons?map=Gorodok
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

### Targets 🎯
 
Retrieve target placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all targets on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/get/targets`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) used for placing the target (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/get/targets?map=AlBasrah&weapon=Mortar
GET https://beta.squadcalc.app/api/get/targets?map=Gorodok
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

## Layers 🚩

### List of layers for a given map

Retrieve a list of available RAAS/AAS/Invasion/Destruction layers for a given map.

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/get/layers&map=MAP_NAME`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/get/layers?map=AlBasrah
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

***

### Layer Data

Retrieve a layer assets, capture points, boundaries and other data for a given layer name.

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/get/layer&name=LAYER_NAME`
* **Query Parameters**:
  * `layer` (_required_): The name of a layer returned by `/api/get/layers`

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/get/layer?name=AlBasrah_RAAS_v1
```

### **Response:**

```json
{
  "assets": [
    "deployables": [],
    "helipads": [],
  ],
  "capturePoints": [
    "clusters": [],  
    "destructionObject": [], // Destruction
    "hexs": [], // Territory Control
    "lanes": [], // RAAS
    "points": [], // AAS
    "type": "RAASLane Graph",
  ],
  "gamemode": "RAAS",
  "layerVersion": "v1",
  "mapAssets" : [
    "protectionZones": [],
  ],
  "mapId": "Gorodok",
  "mapName": "Gorodok",
  "mapTextureCorners": [],
  "objectives": [],
  "rawName": "Gorodok_AAS_v1"
}
```

## Faction Data 🚙 (WIP)

### Data of a specific Faction

Retrieve the list of available vehicles, their respawn time, delay and more for a given faction.

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/get/faction&name=FACTION_NAME`
* **Query Parameters**:
  * `name` (_required_): The Faction complete name (case-insensitive), e.g. INS_LO_Motorized

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/get/faction?name=INS_LO_Motorized
```
### **Response:**

```json
[
]
```

# Query Parameters

When calling the API, the following names are to be used to fill queries:

#### Map Names:

`AlBasrah`, `Anvil`, `Belaya`, `BlackCoast`, `Chora`, `Fallujah`, `FoolsRoad`,  
`GooseBay`, `Gorodok`, `Jensen`, `Harju`, `Kamdesh`, `Kohat`, `Kokan`,  
`Lashkar`, `Logar`, `Manicouagan`, `Mestia`, `Mutaha`, `Narva`, `Narva_f`,  
`Pacific`, `Sanxian`, `Skorpo`, `Sumari`, `Tallil`, `Yehorivka`


#### Weapon Types:

`Mortar`, `UB-32`, `HellCannon`, `Tech.Mortar`, `Tech.UB-32`,  
`BM-21Grad`, `M1064M121`, `Mk19`