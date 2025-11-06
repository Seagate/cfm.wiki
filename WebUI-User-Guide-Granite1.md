# Overview
The Composer and Fabric Manager Web UI (CFM WebUI) is the interactive interface for the CFM service that runs in a web browser. It allows a user to graphically view memory appliance details, allocate memory and map that memory to a CXL host.

There are 4 pages in the web browser:
* [Dashboard Page](#dashboard-page)
* [Composable Memory Appliance (CMA) Page](#cma-page)
* [CXL Host Page](#cxl-host-page)
* [Help Page](#help-page)

These pages are accessible via the left side bar.

# Dashboard Page <a name="dashboard-page"></a>
The Dashboard page displays the relationships between different parts(cfm-service, appliances, blades, cxl-hosts) in the system. The user can switch between CFM Ethernet Connections and CFM CXL Connections in dashboard page. The user can also jump to the corresponding detail page (Appliance, Blade, or CXL Host) by clicking on the highlighted ID node.

* [CFM Ethernet Connections](#cfm-ethernet-connections)
* [CFM CXL Connections](#cfm-cxl-connections)
* [Discover New Devices](#discover-new-devices)

## CFM Ethernet Connections <a name="cfm-ethernet-connections"></a>
[[images/cfm-ethernet-connections-dashboard.png]]

## CFM CXL Connections <a name="cfm-cxl-connections"></a>
[[images/cfm-cxl-connections-dashboard.png]]

## Discover New Devices <a name="discover-new-devices"></a>
1. Click the ```CLICK TO DISCOVER NEW DEVICES``` button
2. Select the to be added devices

[[images/discover-new-devices.png]]

3. Click the ```ADD``` button

[[images/add-selected-devices.png]]

# Composable Memory Appliance (CMA) Page  <a name="cma-page"></a>
The CMA page displays all appliances, and their associated blades, running on the connected CFM service.

The user actions currently available on a CMA are:
* [Add Appliance](#add-appliance)
* [Delete Appliance](#delete-appliance)
* [Rename Appliance](#rename-appliance)
* [Add Blade](#add-blade)
* [Delete Blade](#delete-blade)
* [Rename Blade](#rename-blade)
* [Resync Blade](#resync-blade)
* [Compose Blade Memory](#compose-blade-memory)
* [(Un)Assign Blade Memory](#un-assign-blade-memory)
* [Free Blade Memory](#free-blade-memory)

In the following screen shot, there three memory appliances: 104, appliance1 and appliance2. And appliance2 is associated with two blades, blade2 and blade3. The contents of blade blade2 are displayed. 

[[images/first-look-cma-page.png]]

## Add Appliance  <a name="add-appliance"></a>
1. Click the (+ Appliance) icon button on the left of the appliance tabs in the Appliances page.

[[images/add-appliance-input.png]]

2. Click the Add button to add a new memory appliance. The user can name the new memory appliance, but it is not required. The new added memory appliance will be selected in tabs.

[[images/add-appliance-success.png]]

## Delete Appliance  <a name="delete-appliance"></a>
1. Click the appliance tab's vertical-dots icon button to display the actions to the CMA, select the Delete action.

[[images/display-appliance-actions-delete.png]]
[[images/delete-appliance-alert.png]]

2. Select the Delete action and click the DELETE button on the Alert popup box, the deleted memory appliance's tab will disappear. 

[[images/delete-appliance-success.png]]

## Rename Appliance  <a name="rename-appliance"></a>
1. Click the appliance tab's vertical-dots icon button to display the actions to the CMA, select the Rename action.

[[images/display-appliance-actions-rename.png]]
[[images/rename-appliance-alert.png]]

2. Select the Rename action and click the RENAME button on the Alert popup box. 

[[images/rename-appliance-success.png]]

## Add Blade  <a name="add-blade"></a>
1. Click the (+ Blade) icon button to the left of the associated blade tabs.

[[images/add-blade-input.png]]

2. Input the Blade's the IP Address, Port, Username and Password, then click the ADD button on the Add Blade popup box. The user can name the new blade, but it is not required. The new added blade will be selected in tabs.

[[images/add-blade-success.png]]

## Delete Blade  <a name="delete-blade"></a>
1. Click the blade tab's vertical-dots icon button to display the actions to the blade, select the Delete action.

[[images/display-blade-actions-delete.png]]
[[images/delete-blade-alert.png]]

2. Click the DELETE button on the Alert popup box, the deleted blade's tab will disappear.

[[images/delete-blade-success.png]]

## Rename Blade  <a name="rename-blade"></a>
1. Click the blade tab's vertical-dots icon button to display the actions to the blade, select the Rename action.

[[images/display-blade-actions-rename.png]]
[[images/rename-blade-alert.png]]

2. Select the Rename action and click the RENAME button on the Alert popup box. 

[[images/rename-blade-success.png]]

## Resynchronize Blade  <a name="resync-blade"></a>
1. Click the Refresh button in Basic Information section.

[[images/display-blade-actions-resync.png]]
[[images/resync-blade-alert.png]]

2. Click the RESYNC button on the Alert popup box.

[[images/resync-blade-success.png]]

## Compose Blade Memory  <a name="compose-blade-memory"></a>
1. Click the Compose Memory button in Memory Region and Management section.

[[images/compose-blade-memory-input.png]]

2. Assigning a port to the new memory region is optional.

[[images/compose-blade-memory-input-no-port.png]]

3. After inputting the necessary information, click the COMPOSE MEMORY button on Compose Memory popup box.

4. If a port was assigned, an alert message will appear requesting that the connected CXL-Host device be powered down. Power down the connected CXL-Host device and then click the CONTINUE button on the Alert popup box. 

[[images/compose-blade-memory-input-alert.png]]

[[images/compose-blade-memory-success.png]]

5. Check the Memory Chunks table in the Memory Region and Management section to make sure that compose memory succeeded.

[[images/compose-blade-memory-success-resultant-updates.png]]

## (Un)Assign Memory  <a name="un-assign-blade-memory"></a>
In the Memory Chunks table of the Memory Region and Management section, if the BladePort of a memory chunk is empty (memorychunk1 for example), it means that this memory chunk is unassigned.  To assign the memory chunk to a port, click the pencil icon in the Actions column to reach the Assign Memory popup box. If the BladePort of a memory chunk is not empty (memorychunk0 for example), it means that this memory chunk is already assigned.  To unassign the memory chunk, click the pencil icon in the Actions column to reach the Unassign Memory popup box.

[[images/overview-(un)assign-memory.png]]

### Assign Memory
1. Click the Pencil icon in the Actions column (as shown above) to get the Assign Memory popup box.

[[images/assign-memory-input-with-alert.png]]

2. Select the port and click the ASSIGN MEMORY button on the Assign Memory popup box.

[[images/assign-memory-success.png]]

3. Check the contents to confirm that memory assignment was succeeded.

[[images/assign-memory-success-resultant-updates.png]]

### Unassign Memory
1. Click the pencil icon in the Actions column to get the Unassign Memory popup box.

[[images/unassign-memory-input-alert.png]]

2. Click the UNASSIGN MEMORY button on the Unassign Memory popup box.

[[images/unassign-memory-success.png]]

3. Check the Memory Region and Management section to confirm that the port unassignment succeeded.

## Free Memory  <a name="free-blade-memory"></a>
1. Click the Delete icon in the Actions column.

[[images/free-memory-alert.png]]

2. After powering down the connected CXL-Host devices, click the DELETE button on the Alert popup box.

[[images/free-memory-success.png]]

3. Check the contents to confirm that memory has been free succeeded.

[[images/free-memory-success-resultant-updates.png]]

# CXL Host Page  <a name="cxl-host-page"></a>
The CXL-Host page displays the details of the CXL-Host devices running on the connected CFM service.

[[images/first-look-Cxl-host-page.png]]

The user actions currently available on a CMA are:
* [Add CXL Host](#add-cxl-host)
* [Delete CXL Host](#delete-cxl-host)
* [Rename CXL Host](#rename-cxl-host)
* [Resync CXL Host](#resync-cxl-host)

## Add CXL Host  <a name="add-cxl-host"></a>
1. Click the Plus (+) icon at the left side of host tabs.

[[images/add-cxl-host-input.png]]

2. After inputting the necessary information, click the ADD button on the Add New CXL-Host board. The user can name the new CXL-Host, but it is not required. The new added CXL-Host will be selected in tabs.

[[images/add-cxl-host-success.png]]

3. Click the Done button on the success popup box and switch to the CXL-Host added page to confirm everything is good.

## Delete CXL Host  <a name="delete-cxl-host"></a>
1.  Click the host tab's vertical-dots icon button to display the actions to the CXL Host, select the Delete action.

[[images/display-cxl-host-actions-delete.png]]
[[images/delete-cxl-host-alert.png]]

2. Click the DELETE button on the Alert popup box, the deleted host's tab will disappear.

[[images/delete-cxl-host-success.png]]

## Rename CXL Host  <a name="rename-cxl-host"></a>
1. Click the host tab's vertical-dots icon button to display the actions to the CXL Host, select the Rename action.

[[images/display-cxl-host-actions-rename.png]]
[[images/rename-cxl-host-alert.png]]

2. Select the Rename action and click the RENAME button on the Alert popup box. 

[[images/rename-cxl-host-success.png]]

## Resynchronize CXL Host  <a name="resync-cxl-host"></a>
Currently, if a CXL-Host is power-cycled, the cfm-service has no way to automatically detect this action. A resync button has been provided to give the user manual control to force the service to update itself against the hardware (since it is assumed that the user is aware of the power cycle action).

1. Click the Refresh button in Basic Information section.

[[images/display-cxl-host-actions-resync.png]]
[[images/resync-cxl-host-alert.png]]

2. Click the RESYNC button on the Alert popup box.

[[images/resync-cxl-host-success.png]]

# Help Page <a name="help-page"></a>
The Help page provides the user with useful information and assistance.

[[images/help-page.png]]
