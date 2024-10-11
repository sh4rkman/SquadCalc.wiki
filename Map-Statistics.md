<p align="center">
    ⬅️
     Previous: <a href="">TBA</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">TBA</a>
     ➡️
    <br>
</p>


## GET /api/stats/maps

Returns statistics on all weapons used across different maps.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/stats/maps`

### **Query Parameters Example:**
```bash
GET /api/maps
```

### **Response example:**

```json
{
  "totalItems": 10000,
  "mapStats": [
    {
      "map": "AlBasrah",
      "itemCount": 2500,
      "percentage": "25.00"
    },
    {
      "map": "Yehorivka",
      "itemCount": 2000,
      "percentage": "20.00"
    },
    {
      "map": "Mutaha",
      "itemCount": 1500,
      "percentage": "15.00"
    },
    // Other maps...
  ]
}
```
