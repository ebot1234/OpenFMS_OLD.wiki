## PLC Integration
The PLC hardware used for OpenFMS is from Automation Direct instead of the very expensive Allen-Bradley hardware the official FIRST Field uses. We use Automation Direct's BRX PLC and the BRX Ethernet IO modules.

## PLC Communications
The PLC communicates to the OpenFMS server via ModBus protocol. OpenFMS has many fail-safes installed for the estops and other safety related features controlled via the PLC. The PLC also communicates with the year-specific hardware and station control cabinets (SCC) via Ethernet IO slaves. 