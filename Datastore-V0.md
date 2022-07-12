### Datastore API V0 (Initial Release)
# General Concepts

## Payload Definition
The data store API V0 methods are POST requests that expect a request body, they all use the following body:
```
{
    "options": {
        "sort": {
            "field1": -1,      // A field on the domain model to sort on, zero to many
            ...
            "fieldN": -1
        },
        "projection": {
            "field1": -1,     // A field on the domain model to enforce projection, zero to many
            ...
            "fieldN": -1
        }
    },
    "skip": 0,                // Numeric value of results to skip
    "limit": 1000             // Maximum number of entries to return
}
```

## Sorting
Sorting allows for the ability to sort the results based on a given field, as well as determine the direction that these fields will be sorted. Multiple sort values are supported and sorting may be used on any field in the model.

Sorting can be controlled by including sort values in the options object within the body. A value of 1 indicates to sort descending, and -1 is to sort ascending.

Example:
```
"options": {
        "sort": {
            "owner": 1,
            "label": 1
        }
}
```

## Projection
Projection allows for the ability to control which fields are included or excluded in the object of the response

Projection can be controlled by including sort values in the options object within the request body. A value of 1 indicates it should be included, and 0 indicates it should be excluded from the response. These numbers cannot be mixed together.

Example:
```
"options": {
        "projection": {
            "owner": 1,
            "label": 1
        }
}
```

## Pagination
Pagination can be modified or set by setting the following values in the request body:
* **limit** - Limits the number of objects returned to the value in this field
* **skip** - Offsets your results returned by a number of results equal to the value in this field

# APIs

## GET
### GET Domain by Id
**/domains/get/{DomainId}**

Retrieves a single domain object for a given domain Id

**Supports:**
* Sorting
* Projection

**Postman Import:**
```
curl --location --request POST 'https://apim-data-store-api-rinkeby-dev.azure-api.net/domains/get/0x196c0a1e30004b9998c97b363e44f1f4e97497e59d52ad151208e9393d70bb3b' \
--header 'Content-Type: application/json' \
--data-raw '{
    "options": {
        "sort": {
            "owner": -1,
            "label": 1
        },
        "projection": {
            "domainId": 1,
            "owner": 1,
            "name": 1
        },
        "skip": 0,
        "limit": 0
    }
}'
```
***

### GET Subdomains by Id
**/domains/subdomains/{DomainId}**

Retrieves a list of subdomains for a given domain Id. Subdomains are domains who have a parent domain. The top level domain is contained in the parent field of the response.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request POST 'https://apim-data-store-api-rinkeby-dev.azure-api.net/domains/subdomains/0x617b3c878abfceb89eb62b7a24f393569c822946bbc9175c6c65a7d2647c5402' \
--header 'Content-Type: application/json' \
--data-raw '{
    "options": {
        "projection": {
            "domainId": 1,
            "owner": 1,
            "name": 1
        },
        "skip": 0,
        "limit": 0
    }
}'
```
***

### GET Search Domains by Owner
**/domains/search/owner/{OwnerAddress}**

Retrieves a list of domains based on a given owner address. Partial and case insensitive searching is not supported, each owner address must be a full length address with results being case sensitive.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request POST 'https://apim-data-store-api-rinkeby-dev.azure-api.net/domains/search/owner/0xbC401630C1523a27C725ad6582CEF2b28aD44525' \
--header 'Content-Type: application/json' \
--data-raw '{
    "options": {
        "sort": {
            "owner": 1,
            "label": 1
        },
        "projection": {
            "owner": 0,
            "label": 0,
            "registrar": 0
        }
    },
    "skip": 0,
    "limit": 0
}'
```
***

### GET Search Domains by Name
**/domains/search/name/{SearchTerm}**

Retrieves a list of domains based on the domain name. Partial searching **is** supported, however results are case sensitive.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request POST 'https://apim-data-store-api-rinkeby-dev.azure-api.net/domains/search/name/wheels' \
--header 'Content-Type: application/json' \
--data-raw '{
    "options": {
        "sort": {
            "owner": -1,
            "label": 1
        },
        "projection": {
            "domainId": 1,
            "owner": 1,
            "name": 1
        },
    "skip": 0,
    "limit": 10
    }
}'
```
***

### GET List Domains
**/domains/list**

Retrieves a list of domains. Default ordering is by label, but can be changed in the sorting options.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request POST 'https://apim-data-store-api-rinkeby-dev.azure-api.net/domains/list' \
--header 'Content-Type: application/json' \
--data-raw '{
    "options": {
        "sort": {
            "owner": -1,
            "label": 1
        },
        "projection": {
            "_id": 0
        }
    },
    "skip": 0,
    "limit": 1000
}'
```

# Examples
