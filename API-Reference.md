~~Complete~~ API reference materials for the VoxelGlobe platform

---

# API Endpoints

Click the name to see full reference material for the API endpoint.

|API Endpoint|Description|
|---|---|
|[/user/](#user/)|User Information API|

# API Reference

## user/

|Type|URL|Description|Content-Type|Response|
|---|---|---|---|---|
|GET|/user/|Gets the entire user configuration||1|
|POST|/user/|Sets (and overrides) the entire user information|application/json<BR>multipart/form-data<BR>application/X-www-form-urlencoded|2|
|GET|/user/{key}|Gets the value of a single piece of user information||1|
|POST|/user/{key}|Sets the value of a single piece of user information|application/json|2|

### Response

#### 1

**Content:** JSON string representing value. null if not found. 

#### 2

Empty json object