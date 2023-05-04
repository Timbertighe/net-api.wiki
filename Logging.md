# Logging
    Each request made to the API is logged to the SQL database.
    This is handled by the sql/logging.py module.

## LogEnties Class
    The logging module contains the LogEntries class.
    This class is instantiated whenever logging needs to be done, using the 'with' statement.
    During instantiation, the class connects to the SQL server, database, and table, as defined in the config file.

## Logged Information
    The following information is logged:
    * Date
    * Time
    * Source: IP address that the request came from
    * Endpoint: The API endpoint the query was made to
    * Method: The HTTP method
    * Headers: All HTTP headers, formatted as a string
    * Body: If one exists, the JSON body, formatted as a string
    * Code: The code returned to the user
    * Error: The error message, if one exists
