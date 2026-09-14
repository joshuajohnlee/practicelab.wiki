  

## Subnets
|Description|Subnet|Default Gateway|
|---|---|---|
|Network Management|192.168.99.0/24||
|Marketing|192.168.2.0/24||
|IT|192.168.3.0/24||
|Finance|192.168.4.0/24||
|WAN Router Link|10.0.0.1/24||

# Addressing

## Switch01
|Interface|IP|
|---|---|
|VLAN 99|10.0.0.3/24|

## Switch02
|Interface|IP|
|---|---|
|VLAN 99|10.0.0.4/24|

  

## Router01
|Name|Address|
|---|---|
|Gig0/0.99|10.0.0.1|
|Gig0/0.2|192.168.2.1|
|Gig0/0.3|192.168.3.1|
|Gig0/0.4|192.168.4.1|
|Se0/3/0|10.1.0.2/24|

## EdgeRouter
|Name|Address|
|---|---|
|Se0/3/0|10.1.0.2/24|

## Marketing PCs
|Name|Address|
|---|---|
|Marketing01|192.168.2.2|
|Marketing02|192.168.2.3|
|Marketing03|192.168.2.4|

## IT PCs
|Name|Address|
|---|---|
|IT01|192.168.3.2|
|IT02|192.168.3.3|
|IT03|192.168.3.4|

## Finance PCs
|Name|Address|
|---|---|
|Finance01|192.168.4.2|
|Finance02|192.168.4.3|
|Finance03|192.168.4.4|