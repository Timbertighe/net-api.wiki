# Sites
## Endpoint
    GET		/sites
    POST	/sites
    PATCH	/sites
    DELETE	/sites


## Site Object
    This object represents a list of sites in the environment. Sites can be listed, created, updated, or deleted.

```json
{
    "site_id": "acde070d-8c4c-4f0d-9d8a-162843c10333",
    "site_name": "Depot"
}
```

| Attribute     | Type	  | Description                                   |
| ------------- | --------| --------------------------------------------- |
| site_id	| String  | UUID representing the device (auto-generated) |
| site_name	| String  | The site’s friendly name                      |


## Requesting a List of Sites
To request a list of sites, just send a GET to the endpoint. A list of site objects will be returned in the body.


## Add a Site
To add a new site, POST to the endpoint. The site object should be in the body, minus the site ID, which is generated automatically.


## Update a Site
A site can be updated by sending a PATCH to the /sites endpoint. This needs to contain the site object as the body. The ID is mandatory and can't be changed. The new site name is included as well.
The updated body is returned in the response.


## Remove a Site
A site can be removed by sending a DELETE to the /sites endpoint. This needs to contain the site object as the body.


## Return Code

| Code | Usage                                      |
| -----| ------------------------------------------ |
| 200  | GET or PATCH was successful                |
| 201  | Object created successfully                |
| 204  | Object was deleted                         |
| 400  | The client passed bad information          |
| 404  | No sites found                             |
| 409  | Site we're trying to create already exists |



