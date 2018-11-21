## Scoring Table Networking
The networking for the whole field is relayed back to the scoring table and constantly monitored by the FMS server. The main switch which is a Cisco layer 3 switch and is reconfigured at every match to allow only the six teams to compete without other teams interfering.

## Station Control Cabinets
The SCCs are under each driver station wall and house the PLC hardware for interfacing the team E-stops and the team signs. Each SCC has a managed switch to allow each driver station their own connection to the FMS without being slowed down by their other team next door. 

## VLANs
OpenFMS has the capability to use VLANing technology which allows each team their own local internet connection to FMS without interference. The VLANs get reset at every match by OpenFMS and the VLANs exist on a wired and wireless 2Gz side.