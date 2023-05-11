# Plugins
## Overview
    Plugins support device-specific functions. For example, a Junos plugin needs to be loaded to collect information from Junos devices.
    These are separate apps that the main app accesses when needed.
    During startup, the main app loads the plugins

## Process
    Separate plugin apps are loaded and will start an RPC server. These could be on the same host (for example, as a container), or on an entirely different device.
    When the API needs specific information it will:
    1. Get the username and password for the requested device/service
    2. Connect to the app's RPC server
    3. Call an RPC function, passing authentication credentials

## RPC Structure
    All plugins need to support these functions, and expose them through RPC:
    * device_info
    * device_hardware
    * device_lldp
    * device_vlans
    * device_mac
    * device_routing
    * device_ospf

    These functions will return JSON encoded information to the main API

## Plugin Management
    The Plugin class in plugins/plugin.py represents plugins.
    When we need to access a plugin, instantiate this class, and make the calls there



