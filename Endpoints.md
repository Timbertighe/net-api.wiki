# Sites
## Endpoint
    GET         /sites
    POST        /sites
    PATCH       /sites
    DELETE      /sites


&nbsp;
## Site Object
    This object represents a list of sites in the environment. Sites can be listed, created, updated, or deleted.

```json
{
    "site_id": "acde070d-8c4c-4f0d-9d8a-162843c10333",
    "site_name": "Depot"
}
```

| Attribute     | Type	  | Description                                 |
| ------------- | --------| ------------------------------------------- |
| site_id	| String  | UUID representing the site (auto-generated) |
| site_name	| String  | The site’s friendly name                    |


&nbsp;
## Requesting a List of Sites
To request a list of sites, just send a GET to the endpoint. A list of site objects will be returned in the body.


&nbsp;
## Add a Site
To add a new site, POST to the endpoint. The site object should be in the body, minus the site ID, which is generated automatically.


&nbsp;
## Update a Site
A site can be updated by sending a PATCH to the /sites endpoint. This needs to contain the site object as the body. The ID is mandatory and can't be changed. The new site name is included as well.
The updated body is returned in the response.


&nbsp;
## Remove a Site
A site can be removed by sending a DELETE to the /sites endpoint. This needs to contain the site object as the body.


&nbsp;
## Return Code

| Code | Usage                                      |
| -----| ------------------------------------------ |
| 200  | GET or PATCH was successful                |
| 201  | Object created successfully                |
| 204  | Object was deleted                         |
| 400  | The client passed bad information          |
| 404  | No sites found                             |
| 409  | Site we're trying to create already exists |


&nbsp;
# Devices in a Site

## Endpoint
    GET         /sites/:site_id
    POST        /sites/:site_id
    PATCH       /sites/:site_id
    DELETE      /sites/:site_id


&nbsp;
## Device Object
This object represents a list of devices within a site. Devices can be listed, created, updated, or deleted.
This represents the device definition in the database, not the configuration or statistics for the real device.
Device definitions must be under the /sites/:side_id endpoint, so the device is associated with a site. Devices cannot be orphaned from a site.

```json
{
    "device_id": "acde070d-8c4c-4f0d-9d8a-162843c10444",
    "hostname": "adm-net-sw-1st01",
    "site": "9D930930-21E9-4429-AA30-D23DAB732EA7",
    "vendor": "juniper",
    "type": "switch",
    "auth_type": "secret",
    "username": "admin",
    "secret": "321ba321b3a1b31a3b1a3a21b31a2b",
    "salt": "jasdkjhsakjdnk",
    "token": ""
}
```

| Attribute  | Type    | Description                                         |
| ---------- | ------- | --------------------------------------------------- |
| device_id  | String  | UUID representing the device (auto-generated)       |
| hostname   | String  | The site’s friendly name                            |
| site       | String  | UUID representing the site                          |
| vendor     | String  | The vendor name (eg, Juniper, Dell, Cisco)          |
| type       | String  | The type of device (eg, switch)                     |
| auth_type  | String  | String	The type of authentication (secret or token) |
| username   | String  | String	The username                                 |
| secret     | String  | The secret (encrypted password)                     |
| salt       | String  | The salt                                            |
| token      | String  | The token                                           |


&nbsp;
## Requesting a List of Devices
    Send a GET to the endpoint to get a list of device objects. These represent all devices in the site.
    The response can be filtered by filtering on type and/or vendor. For example:
	GET		/sites/devices?type=switch&vendor=juniper

    This filter will return only Juniper switches.
    The vendor is not predefined. The type can be one of the following:
    * switch
    * router
    * firewall
    * access_point
    * server


&nbsp;
## Adding a Device
    To define a device, POST to the endpoint. Include the device object in the body, minus the device ID, which is generated automatically.
    The auth_type field can be 'secret' or 'token'. Usually, devices will have secrets (usernames and passwords), while cloud services (such as Mist) will have tokens.
    The client should pass the encrypted secret, not the plaintext password. The client can generate this by appending a client-generated salt to the password and encrypt it with HMAC-AES256 and the master password.
    If tokens are used, omit the 'username', 'secret', and 'salt' fields, and include a 'token' field instead.


&nbsp;
## Updating a Device
    A device can be updated by sending a PATCH to the /sites/:site_id endpoint. This needs to contain the device object as the body. 
    The 'device_id' is mandatory in the body and can't be updated. Other fields in the body can be omitted if they're not being updated.
    The fully updated device object is returned in the response body.


&nbsp;
## Deleting a Device
    A device can be removed by sending a DELETE to the /sites/:site_id endpoint. This needs to contain the device object as the body of the request. Only the 'device_id' is mandatory.


&nbsp;
## Return Code
| Code | Usage                                      |
| -----| ------------------------------------------ |
| 200  | GET or PATCH was successful                |
| 201  | Object created successfully                |
| 204  | Object was deleted                         |
| 400  | The client passed bad information          |

