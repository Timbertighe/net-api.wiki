# Configuration
## Overview
    The config.yaml file is used for the configuration of the system.
    This utilizes these sections:
    * web_server
    * sql_server
    * ldap_server
    * API

## Web Server
    Used for general web server (Flask) settings
    * web_port: The TCP port the server runs on
    * flask_debug: Whether this instance will use Flask debug mode
    * host_ip: The local IP Flask listens on (set to 0.0.0.0 to listen on any local IP)

## SQL Server
    SQL server settings
    * db_server: The MSSQL server
    * db_name: The database name
    * log_table: The table name for logging

## LDAP Server
    LDAP servers
    * ldap_server: The LDAP server name or IP
    * ldap_port: The LDAP port (normally 389 or 636)
    * ldap_user: The LDAP username

## API
    API information
    * version: The version of the API. Currently 'beta'
    * status: The service status, 'up' or 'down'



