## 防火墙创建安全域：

### Vsys Internet

> Zone

1. Untrust GE0/0/0

policy:
    1. 

2. Trust Eth-Trunk 41 10GE 0/0/2 & 0/0/3


### Vsys EastWest

firewall zone name untrust_prd
set priority 62
add interface Eth-Trunk0.3170

1. vpn-instance EastWest untrust_mgmt
 priority is 75
 interface of the zone is (1):
    Eth-Trunk0.3161
1. vpn-instance EastWest untrust_office
 priority is 70
 interface of the zone is (1):
    Eth-Trunk0.3162
1. vpn-instance EastWest untrust_printer&voip
 priority is 69
 interface of the zone is (1):
    Eth-Trunk0.3163
1. vpn-instance EastWest untrust_prd&store
 priority is 68
 interface of the zone is (1):
    Eth-Trunk0.3164
1. vpn-instance EastWest untrust_office
 priority is 67
 interface of the zone is (1):
    Eth-Trunk0.3165
1. vpn-instance EastWest untrust_mobile&guest
 priority is 66
 interface of the zone is (1):
    Eth-Trunk0.3166
1. vpn-instance EastWest untrust_ocv
 priority is 65
 interface of the zone is (1):
    Eth-Trunk0.3167
1. vpn-instance EastWest untrust_c6
 priority is 64
 interface of the zone is (1):
    Eth-Trunk0.3168
1. vpn-instance EastWest untrust_external
 priority is 63
 interface of the zone is (1):
    Eth-Trunk0.3169
1.  vpn-instance EastWest untrust_prd
 priority is 62
 interface of the zone is (1):
    Eth-Trunk0.3170


我现在核心交换机上有vlan161和vlan3161
vlan161是业务网段，有vlanif网关10.106.97.1/24
vlan3161是与防火墙互联的网段，有vlanif接口，地址为10.106.96.4/29，

防火墙有两个虚墙vsys internet和vsys eastwest，分别负责内网去互联网的路由和去总部地址的广域网路由

现在业务vlan161需要访问外网，请规划一下访问路由？


虚墙Internet有安全域：
1. Untrust -> 公网，NAT已配置，测试后能够访问外网
2. Trust -> 内网，核心交换机Eth-Trunk41
虚墙EastWest有安全域:
1. vpn-instance EastWest untrust_office
 priority is 70
 interface of the zone is (1):
    Eth-Trunk0.3162
如何实现EastWest的untrust_office访问Internet的Untrust?

## 配置安全策略

1. 访问互联网
### EastWest墙

security-policy
rule name Office_TO_Internet
source-zone untrust_office
source-address 10.106.98.0 mask 255.255.255.0
description Office_TO_Internet
destination-zone trust
destination-address any
action permit

security-policy
rule name -Office_TO_Internet
source-zone untrust_office
source-address 10.106.101.0 mask 255.255.255.0
description -Office_TO_Internet
destination-zone trust
destination-address any
action permit

security-policy
rule name -Mobile&Guest_TO_Internet
source-zone untrust_mobile&guest
source-address 10.106.102.0 mask 255.255.255.0
description -Mobile&Guest_TO_Internet
destination-zone trust
destination-address any
action permit

rule name -External_TO_Internet
source-zone untrust_external
source-address 10.106.105.0 mask 255.255.255.0
description -External_TO_Internet
destination-zone trust
destination-address any
action permit

rule name OCV_TO_Internet
source-zone untrust_ocv
source-address 10.106.103.0 mask 255.255.255.0
description OCV_TO_Internet
destination-zone trust
destination-address any
action permit

rule name C6_TO_Internet
source-zone untrust_c6
source-address 10.106.104.0 mask 255.255.255.0
description C6_TO_Internet
destination-zone trust
destination-address any
action permit

dis security-policy rule all

### 互联网墙

security-policy
rule name Office_TO_Internet
source-zone trust
source-address 10.106.98.0 mask 255.255.255.0
description Office_TO_Internet
destination-zone untrust
destination-address any
action permit

security-policy
rule name -Office_TO_Internet
source-zone trust
source-address 10.106.101.0 mask 255.255.255.0
description -Office_TO_Internet
destination-zone untrust
destination-address any
action permit

security-policy
rule name -Mobile&Guest_TO_Internet
source-zone trust
source-address 10.106.102.0 mask 255.255.255.0
description -Mobile&Guest_TO_Internet
destination-zone untrust
destination-address any
action permit

rule name -External_TO_Internet
source-zone trust
source-address 10.106.105.0 mask 255.255.255.0
description -External_TO_Internet
destination-zone untrust
destination-address any
action permit

rule name OCV_TO_Internet
source-zone trust
source-address 10.106.103.0 mask 255.255.255.0
description OCV_TO_Internet
destination-zone untrust
destination-address any
action permit

rule name C6_TO_Internet
source-zone trust
source-address 10.106.104.0 mask 255.255.255.0
description C6_TO_Internet
destination-zone untrust
destination-address any
action permit

2. 访问广域网
### EastWest墙

security-policy
rule name Base1_TO_Base2_Mgmt_In
source-zone untrust_mgmt
source-address 192.168.18.0 mask 255.255.255.0
description Base1_TO_Base2_Mgmt
destination-zone trust
destination-address any
action permit

security-policy
rule name Base1_TO_Base2_Mgmt_Out
source-zone trust
source-address 192.168.18.0 mask 255.255.255.0
description Base1_TO_Base2_Mgmt
destination-zone untrust_mgmt
destination-address any
action permit