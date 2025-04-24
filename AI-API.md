# The AI API

Deze API zorgt ervoor dat het AI Team package data kan opvragen.

***

## The API Key & Authentication

### API Key
Je kan momenteel een API key opvragen op je account page als je de admin of api rol hebt. Dit is een zeer tijdelijke oplossing.
![image](https://github.com/user-attachments/assets/e0951b8d-753f-4748-a5c1-61d8672961e0)

### Authentication (routes)
Moest je een API route zouden willen toevoegen gebruik dan altijd de auth:sanctum middleware.
```php
Route::middleware("auth:sanctum")->group(function(){
    Route::get("/packages", [ApiController::class, "getPackages"]);
}
```

***

## API End Points
Een voledige request ziet er uit als volged: 
`curl -X GET "localhost/api/package?package=1" -H "Authorization: Bearer api_key_here" -H "Accept: application/json"`

### packages
De informatie en volgende stappen van alle pakketjes die door 1 courier meegenomen zijn.

**URL**: api/packages?courier={employee_id} <br>
**Parameters**: 
* {employee_id} (integer) De employee moet een courier zijn.

**Return**: (JSON)
```json
{
    "courier": {
        "employee_id": 2,
        "first_name": "Bob",
        "last_name": "Courier"
    },
    "packages": [
        {
            "package_id": 1,
            "reference": "REF125496",
            "next_node": {
                "id": "@AIR_LGAV",
                "description": "Athens International Airport",
                "type": "AIRPORT",
                "address": {
                    "id": 1,
                    "city": "Brussels",
                    "postcode": "1000",
                    "street": "Brussels Airport Street",
                    "house_number": "1",
                    "bus_number": null,
                    "country": "Belgium"
                }
            },
            "arrival_time": "2025-04-24 12:33:32"
        },
        {
            "package_id": 3,
            "reference": "REF44780363",
            "next_node": {
                "id": "@DC_BRUSSELS",
                "description": "EU Distribution Hub Brussels",
                "type": "DISTRIBUTION_CENTER",
                "address": {
                    "id": 1,
                    "city": "Brussels",
                    "postcode": "1000",
                    "street": "Brussels Airport Street",
                    "house_number": "1",
                    "bus_number": null,
                    "country": "Belgium"
                }
            },
            "arrival_time": "2025-04-24 12:33:33"
        }
    ]
}
```
### package
De informatie en volgende stap van een pakketje.

**URL**: api/package?package={package_id} <br>
**Parameters**: 
* {package_id} (integer) Moet een geldige package zijn.

**Return**: (JSON)
```json
{
    "reference": "REF125496",
    "next_node": {
        "id": "@AIR_LGAV",
        "description": "Athens International Airport",
        "type": "AIRPORT",
        "address": {
            "id": 1,
            "city": "Brussels",
            "postcode": "1000",
            "street": "Brussels Airport Street",
            "house_number": "1",
            "bus_number": null,
            "country": "Belgium"
        }
    }
}
```
### node
De informatie van een node (infrastructuur locatie of thuis adres)

**URL**: api/node?node={node_id} <br>
**Parameters**: 
* {node_id} (integer|string) Moet een geldige node id zijn.

**Return**: (JSON)
```json
{
    "id": "1",
    "description": "tmpdesc: 7019 Forbes Ave, Lake Balboa, CA 91406, USA",
    "type": "ADDRESS",
    "address": {
        "id": 1,
        "city": "Brussels",
        "postcode": "1000",
        "street": "Brussels Airport Street",
        "house_number": "1",
        "bus_number": null,
        "country": "Belgium"
    }
}
```

### adres
De informatie van een adres

**URL**: api/address?address={address_id} <br>
**Parameters**: 
* {address_id} (integer) Moet een geldig address id zijn.

**Return**: (JSON)
```json
{
    "street": "Brussels Airport Street",
    "house_number": "1",
    "bus_number": null,
    "city": "Brussels",
    "postcode": "1000",
    "country": "Belgium"
}
```