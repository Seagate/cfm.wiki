# Overview
The Composer and Fabric Manager Web UI (CFM WebUI) is the interactive interface for the CFM service that runs in a web browser. It allows a user to graphically view memory appliance details, allocate memory and map that memory to a CXL host.

There are 4 pages in the web browser:
* [Dashboard Page](#dashboard-page)
* [Composable Memory Appliance (CMA) Page](#cma-page)
* [CXL Host Page](#cxl-host-page)
* [Help Page](#help-page)

These pages are accessible via the left side bar.

# Dashboard Page <a name="dashboard-page"></a>
The Dashboard page features a table that displays device status information. It consists of two rows, each representing a different device type: Appliance and CXL-Host. Each column corresponds to a specific device status, showing the number of devices currently in that state. Users can click on the device type within the table to navigate directly to the detailed Appliances or CXL-Hosts page. Additionally, device discovery can be performed from this page to search for devices within the network and add them to the system.

* [CFM Dashboard Overview](#cfm-dashboard-overview)
* [Discover New Devices](#discover-new-devices)

## CFM Dashboard Overview <a name="cfm-dashboard-overview"></a>
[[images/dashboard/cfm-dashboard-overview.png]]

## Discover New Devices <a name="discover-new-devices"></a>
1. Click the search icon in corresponding device column
[[images/dashboard/cfm-dashboard-search-icon.png]]
2. Select the to be added devices
[[images/dashboard/cfm-dashboard-discover-new-devices.png]]
3. Click the ```ADD``` button
[[images/dashboard/cfm-dashboard-add-selected-devices.png]]

# Composable Memory Appliance (CMA) Page  <a name="cma-page"></a>
The CMA page displays all appliances, running on the connected CFM service.

The user actions currently available on a CMA are:
* [Add Appliance](#add-appliance)
* [Rename Appliance](#rename-appliance)
* [Delete Appliance](#delete-appliance)
* [Resync Appliance](#resync-appliance)
* [Refresh Appliances Table](#refresh-appliances-table)

The Appliances page presents a table containing key information for all appliances in the system. Each row includes details such as the ID, memory usage percentage, IP address, port number, and status of the device. Users can click on an appliance's ID to navigate to its detailed page for deeper inspection and management. Additionally, by clicking the expand icon at the end of each row, users can view associated blade memory usage charts, providing a visual breakdown of memory consumption across blades.

[[images/appliance/cfm-appliance-overview.png]]

## Add Appliance  <a name="add-appliance"></a>
[[images/appliance/cfm-appliance-add-appliance.png]]
[[images/appliance/cfm-appliance-add-appliance-input.png]]
[[images/appliance/cfm-appliance-add-appliance-wait.png]]
[[images/appliance/cfm-appliance-add-appliance-success.png]]

## Rename Appliance  <a name="rename-appliance"></a>
[[images/appliance/cfm-appliance-rename-appliance.png]]
[[images/appliance/cfm-appliance-rename-appliance-input.png]]
[[images/appliance/cfm-appliance-rename-appliance-success.png]]

## Delete Appliance  <a name="delete-appliance"></a>
[[images/appliance/cfm-appliance-delete-appliance.png]]
[[images/appliance/cfm-appliance-delete-appliance-input.png]]
[[images/appliance/cfm-appliance-delete-appliance-success.png]]

## Resync Appliance  <a name="resync-appliance"></a>
[[images/appliance/cfm-appliance-add-appliance.png]]
[[images/appliance/cfm-appliance-add-appliance-input.png]]
[[images/appliance/cfm-appliance-add-appliance-wait.png]]
[[images/appliance/cfm-appliance-add-appliance-success.png]]

## Refresh Appliances Table <a name="refresh-appliances"></a>
[[images/appliance/cfm-appliance-refresh-appliances.png]]

# Composable Memory Appliance (CMA) details Page  <a name="cma-details-page"></a>
The CMA details page displays detail information(basic info, memory usage chart, blades table, fans table and power supplies table) for a specific appliance. The user can also navigate to a specific blade details page by clicking the blade ID.

## Navigate to the appliance details page  <a name="navigate-appliance-details"></a>
Navigate to the appliance details page by clicking the appliance ID.
[[images/appliance/details/cfm-appliance-details-navigation.png]]
## Overview of the appliance details page  <a name="overview-appliance-details"></a>
[[images/appliance/details/cfm-appliance-details-overview.png]]

# Blade details Page  <a name="blade-details-page"></a>
The Blade details page displays detail information(basic info, memory usage chart, memory chunks table and ports table) for a specific blade.

The user actions currently available on a blade are:
* [Compose Memory](#compose-memory)
* [Free Memory](#free-memory)
* [Assign/Unassign Memory](#assign-unassign-memory)

## Navigate to the blade details page  <a name="navigate-blade-details"></a>
Navigate to the blade details page by clicking the blade ID.
[[images/appliance/details/bladeDetails/cfm-blade-details-navigation.png]]

## Overview of the blade details page  <a name="overview-blade-details"></a>
[[images/appliance/details/bladeDetails/cfm-blade-details-overview.png]]

## Compose Memory  <a name="compose-memory"></a> 
[[images/appliance/details/bladeDetails/cfm-blade-details-compose-memory.png]]
[[images/appliance/details/bladeDetails/cfm-blade-details-compose-memory-wait.png]]
[[images/appliance/details/bladeDetails/cfm-blade-details-compose-memory-success.png]]

## Free Memory  <a name="free-memory"></a> 
[[images/appliance/details/bladeDetails/cfm-blade-details-free-memory.png]]
[[images/appliance/details/bladeDetails/cfm-blade-details-free-memory-success.png]]

## Assign/Unassign Memory  <a name="assign-unassign-memory"></a> 
[[images/appliance/details/bladeDetails/cfm-blade-details-assign-memory.png]]
[[images/appliance/details/bladeDetails/cfm-blade-details-assign-memory-success.png]]

# CXL Hosts Page  <a name="cxl-host-page"></a>
The CXL-Hosts page presents a table containing key information for all hosts in the system. Each row includes details such as the ID, memory usage percentage, IP address, port number, local memory size and status of the device. Users can click on an host's ID to navigate to its detailed page for deeper inspection and management.

[[images/host/cfm-host-overview.png]]

The user actions currently available on a CMA are:
* [Add CXL Host](#add-cxl-host)
* [Delete CXL Host](#delete-cxl-host)
* [Rename CXL Host](#rename-cxl-host)
* [Resync CXL Host](#resync-cxl-host)
* [Refresh CXL Hosts Table](#refresh-cxl-hosts)

## Add CXL Host  <a name="add-cxl-host"></a>
[[images/host/cfm-host-add-host.png]]
[[images/host/cfm-host-add-host-confirm.png]]
[[images/host/cfm-host-add-host-success.png]]

## Delete CXL Host  <a name="delete-cxl-host"></a>
[[images/host/cfm-host-delete-host.png]]
[[images/host/cfm-host-delete-host-success.png]]

## Rename CXL Host  <a name="rename-cxl-host"></a>
[[images/host/cfm-host-rename-host.png]]
[[images/host/cfm-host-rename-host-success.png]]

## Resynchronize CXL Host  <a name="resync-cxl-host"></a>
Currently, if a CXL-Host is power-cycled, the cfm-service has no way to automatically detect this action. A resync button has been provided to give the user manual control to force the service to update itself against the hardware (since it is assumed that the user is aware of the power cycle action).
[[images/host/cfm-host-resync-host.png]]
[[images/host/cfm-host-resync-host-success.png]]

# CXL Host Details Page <a name="cxl-host-details-page"></a>
The CXL Host details page displays detail information(basic info, memoryn table, ports table and memory devices table) for a specific host. The user can also navigate to a specific host details page by clicking the host ID.
In CXL Host details page, the user can navigate to the connected blade details page by clicking the linkedCMA in Ports table.

[[images/host/details/cfm-host-details-overview.png]]

# Help Page <a name="help-page"></a>
The Help page provides the user with useful information and assistance.

[[images/help-page.png]]