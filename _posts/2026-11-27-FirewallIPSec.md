### PA防火墙配置IPSec隧道

需求
站点A
1. 公网IP: 84.14.196.19
2. 内网地址：172.20.234.0/28
3. IKEv2:
   1. phase1: 
      1. 加密方式：aes-256-gcm 
      2. 认证方式：non-auth 
      3. DH group: group20 
      4. Key Lifetime: 1440mins
   2. phase2: 
      1. 加密方式：aes-256-cbc  
      2. 认证方式：sha384
      3. DH group: group14
      4. Key Lifetime: 480mins

站点B
1. 公网IP：158.47.3.74
2. 内网地址：10.0.0.0/8
3. IKEv2:
   1. phase1: 
      1. 加密方式：aes-256-gcm 
      2. 认证方式：non-auth 
      3. DH group: group20 
      4. Key Lifetime: 1440mins
   2. phase2: 
      1. 加密方式：aes-256-cbc  
      2. 认证方式：sha384
      3. DH group: group14
      4. Key Lifetime: 480mins