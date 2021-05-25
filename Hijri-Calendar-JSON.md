# Hijri Calendar API

The API is available at `wifaqululama.github.io/api/hijri/yearly.json`

This API will provide a JSON with a hijri calendar for the current gregorian year. 

## JSON schema

The JSON Schema for this API is as follows:

```json
{
  "type": "object",
  "required": [],
  "properties": {
    "year": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [],
        "properties": {
          "CE": {
            "type": "number"
          },
          "months": {
            "type": "array",
            "items": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          },
          "milestones": {
            "type": "object",
            "required": [],
            "properties": {
              "eid_adha": {
                "type": "string"
              },
              "ashura": {
                "type": "string"
              }
            }
          }
        }
      }
    }
  }
}
```

For Java, we recommend using Google GSON with the following class:

```java
-----------------------------------Milestones.java-----------------------------------

import javax.annotation.Generated;
import com.google.gson.annotations.Expose;
import com.google.gson.annotations.SerializedName;

@Generated("jsonschema2pojo")
public class Milestones {

@SerializedName("eid_adha")
@Expose
public String eidAdha;
@SerializedName("ashura")
@Expose
public String ashura;

}
-----------------------------------Year.java-----------------------------------

import java.util.List;
import javax.annotation.Generated;
import com.google.gson.annotations.Expose;
import com.google.gson.annotations.SerializedName;

@Generated("jsonschema2pojo")
public class Year {

@SerializedName("CE")
@Expose
public Double ce;
@SerializedName("months")
@Expose
public List<List<String>> months = null;
@SerializedName("milestones")
@Expose
public Milestones milestones;

}
-----------------------------------YearlyCalendarAPIResponse.java-----------------------------------


import java.util.List;
import javax.annotation.Generated;
import com.google.gson.annotations.Expose;
import com.google.gson.annotations.SerializedName;

@Generated("jsonschema2pojo")
public class YearlyCalendarAPIResponse {

@SerializedName("year")
@Expose
public List<Year> year = null;

}
```