# Changelog

## May 2023
    Added the security module, including:
    * Encryption/decryption of secrets (used to access end devices)
    * Basic API authentication

    Added logging of requests to SQL

    Added the ApiCall class
        This is a template class, that represents the API call
        Includes error checking, authentication checking, and logging
        Endpoints create child classes inheriting this parent class
        Migrated all endpoints to this model

    Consolidated endpoint module files to simplify the project

    Moved configuration to a YAML file

    Added scheduled tasks
        Tasks can be run once at a particular date/time, or they can be scheduled to run at an interval of x minutes

    Added support for plugins
        These are separate apps, which are reached with RPC calls
        They are loaded on startup


## April 2023
    Created endpoints, which return dummy data
    Added an SQL module
    Added table creation scripts
    Added site create/read/update/delete functionality
    Added device create/read/update/delete functionality

