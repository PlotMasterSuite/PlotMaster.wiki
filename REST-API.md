
# PlotMaster REST API

## Regions

|Method|Path|  
|---|---|  
|**GET** | `/regions` |   
|**GET** | `/regions?start=<#>,amount=<#>`|  

Gets a list of regions
``` json
[
  {
    "href": "http://localhost:4567/region/1",
    "id": 1,
    "plots": [
      {
        "href": "http://localhost:4567/plot/1",
        "id": 1
      }
    ]
  },
  {
    "href": "http://localhost:4567/region/2",
    "id": 2,
    "plots": [
      {
        "href": "http://localhost:4567/plot/2",
        "id": 2
      }
    ]
  }
]
```

***

|Method|Path|   
|---|---|    
| **GET** |`/region/<id>`|  
|**GET** |`/region/<x,z>`|
Returns a region

``` json
{
  "id": 1,
  "x": -749,
  "z": -119,
  "h": 112,
  "w": 112,
  "createdAt": 1426536349062,
  "changed": false,
  "world": "world",
  "name": "",
  "plots": {
    "1": {
      "id": 1,
      "plotName": "",
      "ownerName": "Double0negative",
      "ownerUUID": "b9172d6b-64b8-4f58-bf13-128eba8e603c",
      "world": "world",
      "x": -748,
      "z": -118,
      "h": 112,
      "w": 112,
      "createdAt": 1426536349101,
      "type": {
        "name": "donator",
        "schematic": "plottest",
        "border": "small",
        "h": 112,
        "w": 112
      }
    }
  }
}
```
***

## Plots


|Method|Path|  
|---|---|  
| **GET** |`/plots`| 
| **GET** | `/plots?start=<#>,amount=<#>`| 
Gets a list of plots

``` json
[
  {
    "_href": "http://localhost:4567/plot/1",
    "id": 1,
    "region": {
      "_href": "http://localhost:4567/region/1",
      "id": 1
    }
  },
  {
    "_href": "http://localhost:4567/plot/2",
    "id": 2,
    "region": {
      "_href": "http://localhost:4567/region/2",
      "id": 2
    }
  }
]
```

***

|Method|Path|  
|---|---|  
|**GET** |`/plot/<id>`|  
|**GET** |`/plot/<uuid>`|  
|**GET** |`/plot/<name>`|  
|**GET** |`/plot/<x,z>`|

Gets a plot

``` json
{
  "id": 1,
  "plotName": "",
  "ownerName": "Double0negative",
  "ownerUUID": "b9172d6b-64b8-4f58-bf13-128eba8e603c",
  "world": "world",
  "x": -748,
  "z": -118,
  "h": 112,
  "w": 112,
  "createdAt": 1426536349101,
  "type": {
    "name": "donator",
    "schematic": "plottest",
    "border": "small",
    "h": 112,
    "w": 112
  }
}
```
