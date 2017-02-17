| Network Name  | WiFi SSID   | Subnet           |  VLAN | Comment |
| ------------- | ----------- | ---------------- | ----- | ------- |
| 1710          | Kurtz Tech  | 192.168.1.1/24   | --    | Currently, the Tech network is transmitted wirelessly from the West Tower to Enrique's office, where it's a wireless uplink for the router of 1710.   |
| City School   | --          | *doesn't matter* | 90    |   |
| Mgmt          | --          | 192.168.0.1/22   | --    |   |
| Office        | Tenth Staff | 10.0.0.10/24     | 10    | VLAN assigned to wireless clients dynamically  |
| Residents     | Tenth Staff | 10.40.0.10/24    | 40    | VLAN assigned to wireless clients dynamically  |
| Phones        | --          | *doesn't matter* | 200   |   |
| Public        | Tenth       | 10.30.0.1/16     | 30    |   |
| Tech          | Kurtz Tech  | 10.20.0.100/22   | 20    | SSID to be merged into Tenth Staff with dynamic VLAN assignment  |
| Tech ACE Ex1  | --          | --               | 201   | Reserved for Sanctuary Sound System backhaul  |
| Tech ACE Ex2  | --          | --               | 202   | Reserved for Sanctuary Sound System backhaul  |
| Tech ACE Mix  | --          | --               | 203   | Reserved for Sanctuary Sound System backhaul  |
| Uplink Cmcsk  | --          | 10.254.1.1/24    | --    |   |
| Uplink Vz     | --          | 192.168.200.1/24 | --    |   |