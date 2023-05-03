# Security Module
## Overview
    The security module handles two main features:
    * Securely accessing passwords for devices
    * API authentication

    All files in this module are in the 'security' folder.


## API Authentication
### Basic Authentication
    Currently, basic authentication is supported for API calls.
    A basic authentication token is passed to the API in the 'Authorization' header.

    The token looks like this:
```http
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

    To generate one of these tokens, concatenate the username and password with a colon character between. For example:
        username:password
    This is then Base64 encoded.

### Active Directory / LDAP
    The back end of the authentication is based on LDAP and Active Directory.
    The LdapUser class is instantiated with the 'with' statement. This includes server, port, and domain. These details can be collected from the config file.
    The authenticate() method then takes a username and password and tries to connect to the LDAP server. This will return True if authentication is successful, or False if it fails.

### Authenticating API Calls
    The main app will verify that the Authorization header is present when an API call comes in. If not, 401 (unauthorized) is returned.
    The api_auth() function (in basic_auth.py) is called to verify if the given token is valid.
    This function will decode the string to username and password, and verify that the username matches the one in the config file. If it does not, a 401 code is returned.
    If the username is ok, then the LdapUser class is instantiated to check that the password is valid. If not, a 401 error is returned.
    If everything passes, the API continues with its normal function.
    

## Device Usernames and Passwords
    Devices are defined in the devices database. Each device has either a token or a username/password/salt included.
    Tokens are used to connect to services, such as the Mist API. Usernames and passwords are used to connect to devices.

### Encryption
    The secrets (encrypted passwords), along with a salt, are AES256 encrypted. 
    When adding a device to the DB, the user will include the secret and salt (the API will not automatically encrypt passwords, so the user does not pass them to the API in plain text).
    The stand-alone script, encrypt_password.py, can be used to generate an encrypted secret and salt.
    There is also a stand-alone script, decrypt_password.py, that can be used to decrypt secrets.

### Decryption
    The CryptoSecret class in encryption.py is instantiated when a password for a device is needed.
    It can be passed a secret and a salt, and decrypt it. It returns a password that can access a device.

### Master Password
    A master password is required to encrypt and decrypt.
    This is stored in the 'api_master_pw' environment variable, secured by the operating system.
    The same master password must be used for encryption and decryption

