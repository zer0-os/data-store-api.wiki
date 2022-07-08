# General Concepts

## Sorting

## Projection

## Pagination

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