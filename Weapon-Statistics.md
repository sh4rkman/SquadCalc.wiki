<p align="center">
    ⬅️
     Previous: <a href="">TBA</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">TBA</a>
     ➡️
    <br>
</p>


## GET /api/stats/weapons

Returns statistics on all weapons used across different maps.

### **Request:**
* **Method**: `GET`
* **URL**: `https://squadcalc.app/api/stats/weapons`

### **Query Parameters Example:**
```bash
GET /api/weapons
```

### **Response example:**

```json
{
  "totalEntries": 5000,
  "weaponStats": [
    {
      "weapon": "mortar",
      "count": 1200,
      "percentage": "24.00"
    },
    {
      "weapon": "ub-32",
      "count": 900,
      "percentage": "18.00"
    },
    {
      "weapon": "bm-21grad",
      "count": 400,
      "percentage": "8.00"
    },
    // Other weapons...
  ]
}
```
