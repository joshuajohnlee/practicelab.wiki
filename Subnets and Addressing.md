  
## Subnets
| Description        | Subnet          | Default Gateway |
| ------------------ | --------------- | --------------- |
| Network Management | 192.168.99.0/24 | 192.168.99.1    |
| Marketing          | 192.168.2.0/24  | 192.168.2.1     |
| IT                 | 192.168.3.0/24  | 192.168.3.1     |
| Finance            | 192.168.4.0/24  | 192.168.4.1     |
| WAN Router Link    | 10.0.0.0/24     | 10.0.0.1        |
## Addressing

### Switch01
| Interface | IP              |
| --------- | --------------- |
| VLAN 99   | 192.168.99.2/24 |
### Switch02
| Interface | IP              |
| --------- | --------------- |
| VLAN 99   | 192.168.99.3/24 |
### Switch03

| Interface | IP              |
| --------- | --------------- |
| VLAN 99   | 192.168.99.4/24 |
### L3Switch01

| Name      | Address      |
| --------- | ------------ |
| VLAN 99   | 192.168.99.1 |
| VLAN 2    | 192.168.2.1  |
| VLAN 3    | 192.168.3.1  |
| VLAN 4    | 192.168.4.1  |
| Gig1/0/24 | 10.1.0.2/24  |
### EdgeRouter
| Name   | Address     |
| ------ | ----------- |
| Gig0/0 | 10.1.0.1/24 |
### Marketing PCs
|Name|Address|
|---|---|
|Marketing01|192.168.2.2|
|Marketing02|192.168.2.3|
|Marketing03|192.168.2.4|
### IT PCs
|Name|Address|
|---|---|
|IT01|192.168.3.2|
|IT02|192.168.3.3|
|IT03|192.168.3.4|
### Finance PCs
|Name|Address|
|---|---|
|Finance01|192.168.4.2|
|Finance02|192.168.4.3|
|Finance03|192.168.4.4|
