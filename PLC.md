## PLC Integration
The PLC hardware used for OpenFMS is from Automation Direct instead of the very expensive Allen-Bradley hardware the official FIRST Field uses. We use Automation Direct's BRX PLC and the BRX Ethernet IO modules.

## PLC Communication to OpenFMS
The PLC and the remote Ethernet IO modules communicate with OpenFMS by using a Mod-Bus server, which is OpenFMS, and the client, the PLC.