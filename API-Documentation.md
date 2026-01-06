<p align="center">
 <img src="https://github.com/user-attachments/assets/2a1123c2-1469-4a4e-a003-261845d87ef4" alt="API">
</p>

* [Introduction](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#introduction)
* [Getting Access](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#getting-access)
* [API for development](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#api-for-development)
* [Routes](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#routes)
  * [Health](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#health)
  * [Weapons](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapons-)
  * [Targets](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#targets-)
  * [Layers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#layers)
  * [Layer](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#layer)
  * [Layer Informations](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation/#layer-information)
  * [Servers](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#servers-%EF%B8%8F)

* [Query Parameters](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#query-parameters)

<br>  

# Introduction 👋🏼

SquadCalc collects and aggregates data from players through the official website and by placing markers. This data is gathered anonymously to build a database of "common places" where players typically position their weapons and where they frequently shoot. This information enables the generation of usage statistics or for the creation of heatmaps.

This API also expose some game Data extracted from the SDK as layers and factions.

<br>

# Getting Access

## API Key
To get access to the API for your project, please contact me directly on [Github](https://github.com/sh4rkman), or [Discord](https://discord.gg/BNPAc5kEJP).

## Usage

*⚠️This following examples are meant for calling the API from your own app or browser.  
If you are planning to rehost squadcalc see the [nginx reverse proxy configuration](https://github.com/sh4rkman/SquadCalc/wiki/Installation-&-Configuration#nginx-reverse-proxy-for-rehosting) instead.* 



1. URL Parameter (apiKey)

`https://beta.squadcalc.app/api/v2/get/layer?name=mutaha_raas_v1&apiKey=YOUR_API_KEY`

2. Header (X-API-Key)

`curl -X GET "https://beta.squadcalc.app/api/v2/get/layer?name=mutaha_raas_v1" \
  -H "X-API-Key: YOUR_API_KEY"`

Calls must be done over `https` protocol.

<br>

# API for development

A "beta" API is available for testing needs, without any access restriction at https://beta.squadcalc.app/api/v2/

The Beta API is not to be used for production because of it's restrictions : 
* Only a few maps have layers available
* Sessions are restricted to 2 maximum users
* Heatmaps are either incomplete or full of fake data

<br><br>
# Routes

<br>

## Health 🫀

Retrieve if API is live or not.

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/v2/health`


### **Response:**

`200` : API is alive  
`4xx/5xx`: API is dead/forbidden

<br>

## Weapons 🏹 

Retrieve weapon placement data for a specific map. If a weapon is provided, the data is filtered by weapon. If no weapon is specified, data for all weapons on the specified map is returned.  

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/v2/get/weapons`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/v2/get/weapons?map=AlBasrah&weapon=Mortar
GET https://beta.squadcalc.app/api/v2/get/weapons?map=Gorodok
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
* **URL**: `https://beta.squadcalc.app/api/v2/get/targets`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).
  * `weapon` (_optional_): The [name of the weapon](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#weapon-types) used for placing the target (case-insensitive). If omitted, data for all weapons is returned.

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/v2/get/targets?map=AlBasrah&weapon=Mortar
GET https://beta.squadcalc.app/api/v2/get/targets?map=Gorodok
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
* **URL**: `https://beta.squadcalc.app/api/v2/get/layers&map=MAP_NAME`
* **Query Parameters**:
  * `map` (_required_): The [name of the map](https://github.com/sh4rkman/SquadCalc/wiki/API-Documentation#map-names) (case-insensitive).

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/v2/get/layers?map=AlBasrah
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

## Layer Information

Retrieve a quick description of a layer (map, size, tickets and a thumbnail) for a given layer name.  
This is usefull for writting discord bot or website showing the current layer played on a sever.

Layer thumbnails example :
<div><img width="350px" src="https://beta.squadcalc.app/api/img/thumbnails/AlBasrah_RAAS_v1.webp" alt="thumbnail"></div>
<br>


![thumbnail example]()

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/v2/get/mapInfo?name=LAYER_NAME`
* **Query Parameters**:
  * `layer` (_required_): The name of a layer returned by `/api/v2/get/layers`

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/v2/get/mapInfo?name=albasrah_raas_v1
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
  "thumbnail": "https://beta.squadcalc.app/api/img/thumbnails/AlBasrah_RAAS_v1.webp",
  "squadCalcLink": "https://beta.squadcalc.app/?map=AlBasrah&layer=RAASv1"
}
```

<br>

## Servers 🖥️

Retrieve the current Squad server list from [Battlemetrics.com](https://www.battlemetrics.com/)  
⚠️The list only contains active servers with at least 1 player, and playing a layer known by squadcalc (aka no modded layers).

### **Request:**
* **Method**: `GET`
* **URL**: `https://beta.squadcalc.app/api/v2/get/servers`

Query Parameters Example:
```bash
GET https://beta.squadcalc.app/api/v2/get/servers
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