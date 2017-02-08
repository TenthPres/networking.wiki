| Network Name  | WiFi SSID    | Subnet           |  VLAN | Comment |
| ------------- | ------------ | ---------------- | ----- | ------- |
| 1710          | Kurtz Tech^  | 192.168.1.1/24   | --    |   |
| City School   | --           | *doesn't matter* | 90    |   |
| Mgmt          | --           | 192.168.0.1/22   | --    |   |
| Office        | Tenth Staff* | 10.0.0.10/24     | 10    |   |
| Residents     | Tenth Staff* | 10.0.1.10/24     | 12    | Doesn't yet exist |
| Phones        | --           | *doesn't matter* | 200   |   |
| Public        | Tenth        | 10.30.0.1/16     | 30    |   |
| Tech          | Kurtz Tech   | 10.20.0.100/22   | 20    | SSID to be merged into Tenth Staff  |
| Tech ACE Ex1  | --           | --               | 201   |   |
| Tech ACE Ex2  | --           | --               | 202   |   |
| Tech ACE Mix  | --           | --               | 203   |   |
| Uplink Cmcsk  | --           | 10.254.1.1/24    | --    |   |
| Uplink Vz     | --           | 192.168.200.1/24 | --    |   |

^ Currently, the Tech network is transmitted wirelessly from the control room to Enrique's office, where it's a wireless uplink for the router of 1710. 

* These VLANs are assigned to wireless clients dynamically