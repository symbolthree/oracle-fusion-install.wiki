After all the provisioning steps are done, you should find the summary file regarding your IDM instance: 
> /oracle/idm/Oracle_IDMLCM1/provisioning/bin/provision.summary

```
Summary
  Global Settings
    Name: Identity Management Provisioning Response File
    Version: Ver 1.0
    Created By: oracle
    Created Date: 2015-03-10 13:06:25 EDT
    Installation and configuration directories
      Installers Directory Location: /mnt/STAGE
      Application Base: /oracle/idm
      Applications Configuration: /oracle/idm/config
  Identity and Policy Management
    OIM
      OIM Admin Server Host: faidm-test.symbolthree.com
      OIM Admin Server Port: 7001
      OIM Managed Server Host: faidm-test.symbolthree.com
      OIM Managed Server Port: 14000
    OAM
      OAM Admin Server Port: 7001
      OAM AAA Server Host: faidm-test.symbolthree.com
      OAM AAA Server Port: 14100
    OHS Settings
      OHS Port: 7777
```

- However, this summary page is not really useful to know what are the URLs of each IDM component.

## ODSM (OID and OVD)

> http://faidm-test.symbolthree.com:7777/odsm/

- Select `connect to a directory` and then `create a new connection`.  Credentials are `cn=orcladmin / Welcome1`:

![image](https://github.com/user-attachments/assets/62c6d3db-f3ef-4a7b-b89b-ad175182b153)

### OID

![image](https://github.com/user-attachments/assets/c1b8895e-aac8-492a-b11a-1949a4884406)

![image](https://github.com/user-attachments/assets/4e3fee24-68cd-4c7b-aebc-27db56ce14f7)

### OVD

![image](https://github.com/user-attachments/assets/2727b8a4-010b-46a8-ab6e-982f64181f40)

![image](https://github.com/user-attachments/assets/21628494-2484-42d3-ae3b-53189a7db17a)

## OIM

> http://faidm-test.symbolthree.com:7777/oim/

- Credentials: `xelsysadm / Welcome1`

![image](https://github.com/user-attachments/assets/de75a8d3-a004-456a-8e7b-425859a4dc4a)

## SOA Infrastructure

> http://faidm-test.symbolthree.com:7777/soa-infra/ 

- Credentials: `weblogic_idm / Welcome1`

![image](https://github.com/user-attachments/assets/67b971f5-17a1-4817-b2e8-93f7b5c7bfed)

## OAM

> http://faidm-test.symbolthree.com:7777/oamconsole/

- Credentials: `oamadmin / Welcome1`

![image](https://github.com/user-attachments/assets/c06b1bef-4289-4548-acc5-7ac0612d804c)

## Weblogic Console

> http://faidm-test.symbolthree.com:7777/console/

- Credentials: `weblogic_idm / Welcome1`

![image](https://github.com/user-attachments/assets/dedfb9f9-537b-48d4-bab2-20a6af225f10)

## Post-Installation Configuration
### OAM
- System Configuration -> Access Manager Settings -> SSO Agent -> OAM Agent -> IAMSuiteAgent
> set Security to Simple

![image](https://github.com/user-attachments/assets/fae4162b-5c53-4b8a-9743-185a867d2a96)


- Select a WebGate agent. (Webgate_IDM and Webgate_IDM_11g)
- Set the AAA Timeout Threshold to 5
- In the User Defined Parameters box, set client_request_retry_attempts to 11.
-  If the following logout URLs are not listed, add them.
```
/oamsso/logout.html
/console/jsp/common/logout.jsp
/em/targetauth/emaslogout.jsp
```

![image](https://github.com/user-attachments/assets/b6274036-b9b6-47f4-b47d-240c381f0992)

- Policy Configuration -> Application Domain -> IAMSuite -> Resource -> Click New Resource
```
Type: HTTP
Description: OAM Credential Collector
Host Identifier: IAMSuiteAgent
Resource URL: /oam
Protection Level: Unprotected
Authentication Policy: Public Policy
```
