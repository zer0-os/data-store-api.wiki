#Major Changes
Projection has been deprecated, and enhanced pagination support has been included.

# General Concepts

## Sorting
Sorting allows for the ability to sort the results based on a given field, as well as determine the direction that these fields will be sorted. Multiple sort values are supported and sorting may be used on any field in the model.

Sorting can be controlled with the following query string parameters:
* **sort** - Comma separated values - This field controls which fields are used to sort the response, and in which order. If not included, the default option is "label". Values in this field are case insensitive.

* **sortDirection** - Comma separated values - This field controls which direction the fields are sorted by. A list of values is accepted, which corresponds to the list of sort values added. If no value is included, all parameters are given a value of "desc". 

Example of sorting in use:

**?sort=name,royaltyamount,owner&sortDirection=asc,desc,asc** - This selection will sort by name first in ascending order, royaltyAmount next in descending order and finally by owner in ascending order.

## Projection
Projection allows for the ability to control which fields are included or excluded in the object of the response

Projection can be controlled with the following query string parameters:
* **projection** - Boolean - This field controls whether to include or exclude fields from the response model. If projection is set to false, then projection will exclude fields defined in the **fields** parameter. If projection is set to true, then projection will only include **fields** set in the fields parameter. Accepts true/false, case insensitive. The default option is "true"
* **fields** - Comma separated values -Accepts a comma separated list of fields. The interpretation of this field changes based on the projection query string parameter. If not included, the default option is "domainid,owner,name". Values in this field are case insensitive.

Example of projection in use:

**?projection=true&fields=name,parent** - This selection will only return the fields name and parent in the response model.

## Pagination
Pagination can be modified or set using the following query string parameters:
* **limit** - Limits the number of objects returned to the value in this field
* **skip** - Offsets your results returned by a number of results equal to the value in this field

# APIs

## GET
### GET Domain by Id
**/v1/domains/get/{DomainId}**

Retrieves a single domain object for a given domain Id

**Supports:**
* Sorting
* Projection

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/v1/domains/get/0x196c0a1e30004b9998c97b363e44f1f4e97497e59d52ad151208e9393d70bb3b' \
--data-raw ''
```
***

### GET Subdomains by Id
**/v1/domains/subdomains/{DomainId}**

Retrieves a list of subdomains for a given domain Id. Subdomains are domains who have a parent domain. The top level domain is contained in the parent field of the response.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/v1/domains/subdomains/0x196c0a1e30004b9998c97b363e44f1f4e97497e59d52ad151208e9393d70bb3b' \
--data-raw ''
```
***

### GET Search Domains by Owner
**/v1/domains/search/owner/{OwnerAddress}**

Retrieves a list of domains based on a given owner address. Partial and case insensitive searching is not supported, each owner address must be a full length address with results being case sensitive.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/v1/domains/search/owner/0xbC401630C1523a27C725ad6582CEF2b28aD44525?sortDirection=desc,asc&sort=owner,label&fields=owner,label,registrar' \
--data-raw ''
```
***

### GET Search Domains by Name
**/v1/domains/search/name/{SearchTerm}**

Retrieves a list of domains based on the domain name. Partial searching **is** supported, however results are case sensitive.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/v1/domains/search/name/wheels' \
--data-raw ''
```
***

### GET List Domains
**/v1/domains/list**

Retrieves a list of domains. Default ordering is by label, but can be changed in the sorting options.

**Supports:**
* Sorting
* Projection
* Pagination

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/v1/domains/list?limit=100' \
--data-raw ''
```
***

### GET Health Check
**/health**

Retrieves the general health status of the application. Only possible result is "Status: Healthy".

**Supports:**
* None

**Postman Import:**
```
curl --location --request GET 'https://apim-data-store-api-rinkeby-dev.azure-api.net/health'
```

# Examples
